# System Architecture & Design

## 🏗️ High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                             │
├─────────────────────────────────────────────────────────────────┤
│  Email Client (Gmail/Outlook)  │  Web Dashboard  │  Mobile App  │
└────────────────┬────────────────────────┬───────────────────────┘
                 │                        │
                 ▼                        ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API GATEWAY (Kong/AWS)                      │
│                    Load Balancer + Auth + Rate Limiting          │
└────────────────┬────────────────────────┬───────────────────────┘
                 │                        │
        ┌────────▼────────┐      ┌───────▼────────┐
        │  REST API        │      │  WebSocket     │
        │  (FastAPI)       │      │  (Real-time)   │
        └────────┬─────────┘      └────────────────┘
                 │
┌────────────────┴──────────────────────────────────────────────┐
│                    APPLICATION SERVICES                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │   Email     │  │  Classifier  │  │   Routing            │  │
│  │   Ingestion │─▶│  Service     │─▶│   Service            │  │
│  │   Service   │  │  (ML Core)   │  │                      │  │
│  └─────────────┘  └──────────────┘  └──────────────────────┘  │
│         │                │                      │               │
│         ▼                ▼                      ▼               │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Message    │  │  Model       │  │   Notification       │  │
│  │  Queue      │  │  Registry    │  │   Service            │  │
│  │  (Redis)    │  │  (MLflow)    │  │                      │  │
│  └─────────────┘  └──────────────┘  └──────────────────────┘  │
│                                                                  │
└──────────────────────────────┬───────────────────────────────────┘
                               │
┌──────────────────────────────┴───────────────────────────────────┐
│                        DATA LAYER                                │
├──────────────────────────────────────────────────────────────────┤
│  ┌────────────┐  ┌────────────┐  ┌─────────────┐  ┌──────────┐ │
│  │ PostgreSQL │  │   Redis    │  │  S3/Blob    │  │  Vector  │ │
│  │  (Metadata)│  │  (Cache)   │  │  Storage    │  │  DB      │ │
│  └────────────┘  └────────────┘  └─────────────┘  └──────────┘ │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│                    ML TRAINING PIPELINE                          │
├──────────────────────────────────────────────────────────────────┤
│  Data Collection → Feature Engineering → Model Training →        │
│  Evaluation → Registration → Deployment                          │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│                  MONITORING & OBSERVABILITY                      │
├──────────────────────────────────────────────────────────────────┤
│  Prometheus | Grafana | ELK Stack | DataDog                     │
└──────────────────────────────────────────────────────────────────┘
```

---

## 🎯 Architecture Principles

### 1. **Separation of Concerns**
- **ML Service** - Isolated, can be updated independently
- **Application Logic** - Business rules separate from AI
- **Data Layer** - Abstracted storage

### 2. **Scalability**
- Horizontal scaling for API servers
- Async processing via message queues
- Model serving with multiple replicas

### 3. **Resilience**
- Fallback to rule-based classification if ML fails
- Circuit breakers for external services
- Graceful degradation

### 4. **Observability**
- Comprehensive logging at every layer
- Metrics for model performance
- Distributed tracing

---

## 🔧 Component Details

### 1. Email Ingestion Service

**Responsibilities:**
- Connect to email servers (IMAP/POP3/API)
- Parse email content (subject, body, attachments)
- Extract metadata (sender, timestamp, urgency)
- Validate and sanitize input
- Push to message queue

**Key Design Decisions:**
```
Why Message Queue?
✅ Decouples ingestion from classification
✅ Handles traffic spikes gracefully
✅ Enables retry logic
✅ Multiple workers can process in parallel
```

**Technology:**
- Python with `imapclient` library
- Celery for task management
- Redis as message broker

---

### 2. Classifier Service (ML Core)

**Responsibilities:**
- Load trained model from registry
- Preprocess input text (tokenization, cleaning)
- Run inference (predict category)
- Return confidence scores
- Log predictions for monitoring

**Architecture Pattern: Model-as-a-Service**

```python
# Conceptual structure
class ClassifierService:
    def __init__(self):
        self.model = load_model_from_registry()
        self.preprocessor = load_preprocessor()
        self.cache = RedisCache()
    
    async def predict(self, email_text: str) -> Prediction:
        # 1. Check cache
        if cached := self.cache.get(email_text):
            return cached
        
        # 2. Preprocess
        features = self.preprocessor.transform(email_text)
        
        # 3. Predict
        prediction = self.model.predict(features)
        
        # 4. Cache result
        self.cache.set(email_text, prediction)
        
        return prediction
```

**Key Design Decisions:**
```
Why Separate Service?
✅ Independent scaling (CPU/GPU resources)
✅ A/B testing different models
✅ Easy model version rollback
✅ Specialized monitoring

Why Caching?
✅ Avoid re-predicting identical emails
✅ Reduce inference latency
✅ Lower computational costs
```

---

### 3. Routing Service

**Responsibilities:**
- Receive classification results
- Apply business rules (e.g., "urgent + billing → priority queue")
- Route to appropriate department/team
- Trigger notifications
- Update database

**Business Logic Layer:**
```python
class RoutingEngine:
    rules = {
        "technical_support": {
            "urgent": "team_a_priority",
            "normal": "team_a_queue"
        },
        "billing": {
            "urgent": "team_b_priority",
            "normal": "team_b_queue"
        }
    }
    
    def route(self, category: str, priority: str) -> str:
        return self.rules[category][priority]
```

---

### 4. Model Registry (MLflow)

**Purpose:**
- Version control for ML models
- Store model artifacts, metadata, metrics
- Enable model comparison
- Support rollback and A/B testing

**What gets stored:**
```
model_v1.2.3/
├── model.pkl              # Trained model
├── preprocessor.pkl       # Feature transformer
├── metadata.json          # Training config
├── metrics.json           # Accuracy, F1, etc.
├── requirements.txt       # Dependencies
└── training_data_hash     # Data version
```

---

## 📊 Data Flow: Email Processing

### Step-by-Step Flow

```
1. Email Arrives
   ↓
2. Ingestion Service fetches email
   ↓
3. Push to Redis Queue: {"id": 123, "text": "...", "metadata": {...}}
   ↓
4. Worker picks up message
   ↓
5. Classifier Service predicts: {"category": "billing", "confidence": 0.94}
   ↓
6. If confidence < 0.85 → Flag for human review
   ↓
7. Routing Service routes to team
   ↓
8. Notification sent to team
   ↓
9. Update database: status="routed", assigned_to="team_b"
   ↓
10. Return response to API caller
```

### Timing Breakdown

| Step | Time | Notes |
|------|------|-------|
| Email Fetch | 50-200ms | Network latency |
| Queue Push | 5ms | In-memory Redis |
| Classification | 50-150ms | Model inference |
| Routing Logic | 10ms | Simple rules |
| Database Update | 20ms | PostgreSQL write |
| **Total** | **~200-400ms** | Well under 1 second |

---

## 🔒 Security Considerations

### 1. Authentication & Authorization
```
- API Gateway: JWT tokens
- Service-to-Service: mTLS
- Database: Encrypted connections
```

### 2. Data Privacy
```
- PII Detection: Flag and mask sensitive data
- Encryption at Rest: Database-level
- Encryption in Transit: TLS 1.3
- Audit Logs: Track all data access
```

### 3. Model Security
```
- Input Validation: Prevent adversarial inputs
- Rate Limiting: Avoid DoS attacks
- Model Watermarking: Detect model theft
```

---

## 🚀 Scalability Strategy

### Horizontal Scaling

**What scales:**
- API servers (stateless)
- Classifier workers (parallel inference)
- Message queue consumers

**What doesn't scale (initially):**
- Database (use read replicas)
- Model registry (CDN for model artifacts)

### Auto-Scaling Triggers

```yaml
# Kubernetes HPA example
metrics:
  - type: Resource
    resource:
      name: cpu
      target: 70%
  - type: Custom
    custom:
      metric: queue_depth
      target: 100 messages
```

### Performance Targets

| Metric | Target | Current (Month 1) |
|--------|--------|-------------------|
| API P95 Latency | <500ms | 350ms |
| Throughput | 100 req/s | 80 req/s |
| Model Inference | <100ms | 75ms |
| Queue Processing | 50 emails/s | 40 emails/s |

---

## 🔍 Monitoring Strategy

### Key Metrics to Track

**Application Metrics:**
- Request rate, latency, error rate
- Queue depth and processing time

**ML Metrics:**
- Prediction accuracy (vs. human labels)
- Confidence score distribution
- Model drift detection
- Inference latency

**Business Metrics:**
- Emails processed per hour
- Auto-classification rate (% without human review)
- Time-to-route
- Cost per email

### Alerting Rules

```yaml
alerts:
  - name: HighErrorRate
    condition: error_rate > 5%
    duration: 5m
    severity: critical
  
  - name: ModelDrift
    condition: accuracy < 90%
    duration: 1h
    severity: warning
  
  - name: HighLatency
    condition: p95_latency > 1s
    duration: 10m
    severity: warning
```

---

## 🎨 Design Patterns Used

### 1. **Microservices Pattern**
Each service has single responsibility and can be deployed independently.

### 2. **Async Processing Pattern**
Message queues decouple producers from consumers.

### 3. **Circuit Breaker Pattern**
```python
if ml_service_failing():
    fall_back_to_rule_based_classifier()
```

### 4. **Caching Pattern**
Redis caches frequently predicted emails.

### 5. **Retry with Exponential Backoff**
```python
@retry(max_attempts=3, backoff=2)
def call_external_api():
    ...
```

---

## 📈 Evolution Path

### Phase 1 (MVP): Months 1-2
- Single model for classification
- Basic REST API
- Manual deployment
- Simple monitoring

### Phase 2 (Production): Months 3-4
- A/B testing infrastructure
- Auto-scaling
- CI/CD pipeline
- Advanced monitoring

### Phase 3 (Optimization): Months 5-6
- Multi-model ensemble
- Real-time training updates
- Advanced features (sentiment, urgency)
- Cost optimization

---

## 🔗 Technology Choices Rationale

| Component | Technology | Why? |
|-----------|-----------|------|
| API Framework | FastAPI | Modern, async, auto-docs, type hints |
| Database | PostgreSQL | ACID compliance, JSON support, mature |
| Message Queue | Redis | Fast, simple, pub/sub support |
| ML Framework | Scikit-learn + Transformers | Production-ready, wide adoption |
| Model Serving | ONNX Runtime | Cross-platform, optimized inference |
| Monitoring | Prometheus + Grafana | Open-source, ML-friendly |
| Container | Docker | Standard, portable |
| Orchestration | Kubernetes | Industry standard, auto-scaling |

---

## 💡 Key Architectural Decisions

### 1. Synchronous vs. Asynchronous Processing
**Decision:** Asynchronous (message queue)
**Reason:** Email classification isn't time-critical; decoupling improves reliability

### 2. Separate ML Service vs. Embedded
**Decision:** Separate microservice
**Reason:** Independent scaling, easier updates, specialized resources

### 3. Caching Strategy
**Decision:** Redis cache for predictions
**Reason:** Many duplicate/similar emails, reduces inference cost

### 4. Database Choice
**Decision:** PostgreSQL (not NoSQL)
**Reason:** Structured data, complex queries, transaction support

### 5. Deployment Strategy
**Decision:** Kubernetes on cloud
**Reason:** Auto-scaling, high availability, cloud-agnostic

---

## 🎓 Learning Checkpoint

Before moving to the next section, ensure you understand:

✅ Why we separate ML service from application logic  
✅ How message queues enable scalable async processing  
✅ The role of caching in ML systems  
✅ Key monitoring metrics for ML-powered systems  
✅ Trade-offs between complexity and maintainability  

---

**Next:** Let's dive into selecting the right AI model! → [AI Model Selection](03_AI_Model_Selection.md)
