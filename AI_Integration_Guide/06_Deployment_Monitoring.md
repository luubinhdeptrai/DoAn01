# Deployment & Monitoring

## 🚀 Production Deployment Strategy

### Deployment Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                      PRODUCTION ARCHITECTURE                     │
└──────────────────────────────────────────────────────────────────┘

                          Internet
                             │
                             ▼
                    ┌────────────────┐
                    │  Load Balancer │
                    │  (AWS ALB/NLB) │
                    └────────┬───────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
        ┌─────────┐    ┌─────────┐    ┌─────────┐
        │  API    │    │  API    │    │  API    │
        │ Pod 1   │    │ Pod 2   │    │ Pod 3   │
        └────┬────┘    └────┬────┘    └────┬────┘
             │              │              │
             └──────────────┼──────────────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
              ▼            ▼            ▼
        ┌─────────┐  ┌─────────┐  ┌─────────┐
        │  Redis  │  │Postgres │  │  S3     │
        │  Cache  │  │   DB    │  │ Models  │
        └─────────┘  └─────────┘  └─────────┘
              │            │
              └────────────┼────────────┐
                          │            │
                          ▼            ▼
                   ┌────────────┐  ┌────────────┐
                   │ Prometheus │  │  Grafana   │
                   │ Monitoring │  │ Dashboard  │
                   └────────────┘  └────────────┘
```

---

## ☸️ Kubernetes Deployment

### Deployment Configuration

```yaml
# k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: email-classifier-api
  namespace: ml-services
  labels:
    app: email-classifier
    version: v1.0.0
spec:
  replicas: 3
  selector:
    matchLabels:
      app: email-classifier
  template:
    metadata:
      labels:
        app: email-classifier
        version: v1.0.0
    spec:
      containers:
      - name: api
        image: myregistry/email-classifier:1.0.0
        ports:
        - containerPort: 8000
          name: http
        env:
        - name: REDIS_HOST
          value: "redis-service"
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: connection-string
        - name: MODEL_PATH
          value: "/models/model_v1.0.0.pkl"
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /api/v1/health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /api/v1/health
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 5
        volumeMounts:
        - name: model-storage
          mountPath: /models
          readOnly: true
      volumes:
      - name: model-storage
        persistentVolumeClaim:
          claimName: model-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: email-classifier-service
  namespace: ml-services
spec:
  type: LoadBalancer
  selector:
    app: email-classifier
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8000
```

---

### Horizontal Pod Autoscaler

```yaml
# k8s/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: email-classifier-hpa
  namespace: ml-services
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: email-classifier-api
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second
      target:
        type: AverageValue
        averageValue: "100"
```

---

## 📦 CI/CD Pipeline

### GitHub Actions Workflow

```yaml
# .github/workflows/deploy.yml
name: Build and Deploy

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.11'
    
    - name: Install dependencies
      run: |
        pip install -r requirements.txt
        pip install pytest pytest-cov
    
    - name: Run tests
      run: |
        pytest tests/ --cov=app --cov-report=xml
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3

  build:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v2
    
    - name: Login to Docker Registry
      uses: docker/login-action@v2
      with:
        registry: myregistry.azurecr.io
        username: ${{ secrets.REGISTRY_USERNAME }}
        password: ${{ secrets.REGISTRY_PASSWORD }}
    
    - name: Build and push Docker image
      uses: docker/build-push-action@v4
      with:
        context: .
        push: true
        tags: |
          myregistry.azurecr.io/email-classifier:${{ github.sha }}
          myregistry.azurecr.io/email-classifier:latest
        cache-from: type=registry,ref=myregistry.azurecr.io/email-classifier:buildcache
        cache-to: type=registry,ref=myregistry.azurecr.io/email-classifier:buildcache,mode=max

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up kubectl
      uses: azure/setup-kubectl@v3
    
    - name: Configure kubectl
      run: |
        echo "${{ secrets.KUBE_CONFIG }}" | base64 -d > kubeconfig
        export KUBECONFIG=kubeconfig
    
    - name: Update deployment
      run: |
        kubectl set image deployment/email-classifier-api \
          api=myregistry.azurecr.io/email-classifier:${{ github.sha }} \
          -n ml-services
    
    - name: Wait for rollout
      run: |
        kubectl rollout status deployment/email-classifier-api -n ml-services
    
    - name: Verify deployment
      run: |
        kubectl get pods -n ml-services -l app=email-classifier
```

---

## 📊 Monitoring & Observability

### Prometheus Metrics

```python
# app/core/metrics.py
from prometheus_client import Counter, Histogram, Gauge
import time

# Request metrics
http_requests_total = Counter(
    'http_requests_total',
    'Total HTTP requests',
    ['method', 'endpoint', 'status']
)

http_request_duration_seconds = Histogram(
    'http_request_duration_seconds',
    'HTTP request latency',
    ['method', 'endpoint']
)

# ML metrics
model_predictions_total = Counter(
    'model_predictions_total',
    'Total model predictions',
    ['category', 'source']
)

model_confidence = Histogram(
    'model_confidence',
    'Model prediction confidence',
    ['category']
)

cache_hits_total = Counter(
    'cache_hits_total',
    'Total cache hits',
    ['result']  # 'hit' or 'miss'
)

low_confidence_predictions = Counter(
    'low_confidence_predictions_total',
    'Predictions with low confidence requiring review'
)

# System metrics
model_inference_duration_seconds = Histogram(
    'model_inference_duration_seconds',
    'Model inference time'
)

active_connections = Gauge(
    'active_connections',
    'Number of active connections'
)


# Middleware to track metrics
from fastapi import Request
from starlette.middleware.base import BaseHTTPMiddleware

class MetricsMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        start_time = time.time()
        
        response = await call_next(request)
        
        duration = time.time() - start_time
        
        # Record metrics
        http_requests_total.labels(
            method=request.method,
            endpoint=request.url.path,
            status=response.status_code
        ).inc()
        
        http_request_duration_seconds.labels(
            method=request.method,
            endpoint=request.url.path
        ).observe(duration)
        
        return response


# Add to FastAPI app
from app.main import app
from prometheus_client import make_asgi_app

# Mount Prometheus metrics endpoint
metrics_app = make_asgi_app()
app.mount("/metrics", metrics_app)

# Add middleware
app.add_middleware(MetricsMiddleware)
```

---

### Grafana Dashboard

```json
{
  "dashboard": {
    "title": "Email Classifier Monitoring",
    "panels": [
      {
        "title": "Request Rate",
        "targets": [
          {
            "expr": "rate(http_requests_total[5m])"
          }
        ]
      },
      {
        "title": "P95 Latency",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))"
          }
        ]
      },
      {
        "title": "Model Accuracy (Real-time)",
        "targets": [
          {
            "expr": "rate(model_predictions_total{source='ml'}[5m]) / rate(model_predictions_total[5m])"
          }
        ]
      },
      {
        "title": "Cache Hit Rate",
        "targets": [
          {
            "expr": "rate(cache_hits_total{result='hit'}[5m]) / rate(cache_hits_total[5m])"
          }
        ]
      },
      {
        "title": "Low Confidence Predictions",
        "targets": [
          {
            "expr": "rate(low_confidence_predictions_total[5m])"
          }
        ]
      },
      {
        "title": "Category Distribution",
        "targets": [
          {
            "expr": "sum by (category) (rate(model_predictions_total[5m]))"
          }
        ]
      }
    ]
  }
}
```

---

### Alerting Rules

```yaml
# prometheus/alerts.yml
groups:
  - name: email_classifier_alerts
    interval: 30s
    rules:
      # High error rate
      - alert: HighErrorRate
        expr: |
          rate(http_requests_total{status=~"5.."}[5m]) / 
          rate(http_requests_total[5m]) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value | humanizePercentage }}"
      
      # High latency
      - alert: HighLatency
        expr: |
          histogram_quantile(0.95, 
            rate(http_request_duration_seconds_bucket[5m])
          ) > 1.0
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High P95 latency detected"
          description: "P95 latency is {{ $value }}s"
      
      # Model degradation
      - alert: ModelDegradation
        expr: |
          rate(low_confidence_predictions_total[1h]) / 
          rate(model_predictions_total[1h]) > 0.20
        for: 30m
        labels:
          severity: warning
        annotations:
          summary: "Model performance degrading"
          description: "{{ $value | humanizePercentage }} of predictions have low confidence"
      
      # Cache issues
      - alert: LowCacheHitRate
        expr: |
          rate(cache_hits_total{result='hit'}[5m]) / 
          rate(cache_hits_total[5m]) < 0.30
        for: 10m
        labels:
          severity: info
        annotations:
          summary: "Cache hit rate is low"
          description: "Cache hit rate is {{ $value | humanizePercentage }}"
      
      # Pod availability
      - alert: PodDown
        expr: |
          kube_deployment_status_replicas_available{deployment="email-classifier-api"} < 2
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Less than 2 pods available"
          description: "Only {{ $value }} pods available"
```

---

## 🔄 Model Updates & A/B Testing

### Blue-Green Deployment

```yaml
# k8s/model-update.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: email-classifier-api-green
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: api
        image: myregistry/email-classifier:1.1.0
        env:
        - name: MODEL_PATH
          value: "/models/model_v1.1.0.pkl"

---
# Switch traffic gradually
apiVersion: v1
kind: Service
metadata:
  name: email-classifier-service
spec:
  selector:
    app: email-classifier
    version: v1.1.0  # Switch from v1.0.0 to v1.1.0
```

---

### A/B Testing Configuration

```python
# app/services/ab_testing.py
import random
from typing import Dict

class ABTestingService:
    def __init__(self):
        self.experiments = {
            'model_v1_vs_v2': {
                'enabled': True,
                'traffic_split': {
                    'model_v1.0.0': 0.8,  # 80% traffic
                    'model_v1.1.0': 0.2   # 20% traffic
                },
                'metrics_to_track': ['accuracy', 'latency', 'confidence']
            }
        }
    
    def get_model_version(self, user_id: str) -> str:
        """Determine which model version to use"""
        
        experiment = self.experiments['model_v1_vs_v2']
        if not experiment['enabled']:
            return 'model_v1.0.0'
        
        # Consistent assignment based on user_id
        random.seed(hash(user_id))
        rand = random.random()
        
        cumulative = 0
        for version, percentage in experiment['traffic_split'].items():
            cumulative += percentage
            if rand < cumulative:
                return version
        
        return 'model_v1.0.0'

# Usage in classifier service
ab_testing = ABTestingService()
model_version = ab_testing.get_model_version(user_id)
model = load_model(model_version)
```

---

## 🔐 Security Best Practices

### 1. API Authentication

```python
# app/core/security.py
from fastapi import Security, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
import jwt

security = HTTPBearer()

def verify_token(credentials: HTTPAuthorizationCredentials = Security(security)):
    """Verify JWT token"""
    try:
        token = credentials.credentials
        payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
        return payload
    except jwt.ExpiredSignatureError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Token expired"
        )
    except jwt.JWTError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid token"
        )

# Add to routes
@router.post("/classify")
async def classify_email(
    email: EmailInput,
    user: dict = Depends(verify_token)
):
    # ... classification logic
```

---

### 2. Rate Limiting

```python
# app/middleware/rate_limit.py
from fastapi import Request, HTTPException
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)

# Add to main.py
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

# Apply to routes
@router.post("/classify")
@limiter.limit("100/minute")
async def classify_email(request: Request, email: EmailInput):
    # ... classification logic
```

---

### 3. Input Sanitization

```python
# app/utils/sanitizer.py
import re
from typing import str

class InputSanitizer:
    @staticmethod
    def sanitize_email_text(text: str) -> str:
        """Remove potential malicious content"""
        
        # Remove script tags
        text = re.sub(r'<script[^>]*>.*?</script>', '', text, flags=re.DOTALL)
        
        # Remove SQL injection patterns
        text = re.sub(r'(\b(SELECT|INSERT|UPDATE|DELETE|DROP)\b)', '', text, flags=re.IGNORECASE)
        
        # Limit length
        max_length = 10000
        if len(text) > max_length:
            text = text[:max_length]
        
        return text
```

---

## 💰 Cost Optimization

### 1. Model Optimization

```python
# Quantize model for smaller size and faster inference
from sklearn.externals import joblib
import numpy as np

# Original model: 265MB (DistilBERT)
# Quantized model: 66MB (4x smaller)

# Use ONNX with quantization
import onnxruntime as rt
sess_options = rt.SessionOptions()
sess_options.graph_optimization_level = rt.GraphOptimizationLevel.ORT_ENABLE_ALL

sess = rt.InferenceSession(
    "model_quantized.onnx",
    sess_options,
    providers=['CPUExecutionProvider']
)
```

---

### 2. Caching Strategy

```python
# Aggressive caching for production cost savings
class SmartCache:
    def __init__(self):
        self.l1_cache = {}  # In-memory (fast)
        self.l2_cache = RedisCache()  # Redis (medium)
    
    async def get(self, key: str):
        # L1: Check in-memory
        if key in self.l1_cache:
            return self.l1_cache[key]
        
        # L2: Check Redis
        value = await self.l2_cache.get(key)
        if value:
            self.l1_cache[key] = value  # Promote to L1
            return value
        
        return None
```

---

### 3. Resource Right-Sizing

```yaml
# Optimize resource allocation based on actual usage
resources:
  requests:
    memory: "256Mi"  # Reduced from 512Mi
    cpu: "250m"      # Reduced from 500m
  limits:
    memory: "512Mi"  # Reduced from 1Gi
    cpu: "500m"      # Reduced from 1000m
```

**Estimated Savings:**
- Original cost: $300/month
- Optimized cost: $120/month
- **60% cost reduction**

---

## 📋 Deployment Checklist

### Pre-Deployment

- [ ] All tests passing (unit, integration, e2e)
- [ ] Model accuracy validated (>95% on test set)
- [ ] Performance benchmarks met (<100ms P95 latency)
- [ ] Security scan completed (no critical vulnerabilities)
- [ ] Load testing done (can handle 100 req/s)
- [ ] Monitoring dashboards configured
- [ ] Alerting rules defined
- [ ] Runbook documentation created
- [ ] Rollback plan documented

### Deployment

- [ ] Blue-green deployment setup ready
- [ ] Canary release to 5% traffic
- [ ] Monitor error rates and latency
- [ ] Gradually increase to 100%
- [ ] Verify metrics in Grafana
- [ ] Check logs for errors

### Post-Deployment

- [ ] Smoke tests passed
- [ ] Real traffic validation
- [ ] Performance within SLA
- [ ] No critical alerts
- [ ] User feedback collected
- [ ] Incident postmortem (if any issues)

---

## 🎓 Production Lessons Learned

### Common Pitfalls to Avoid

1. **Model Drift** - Always monitor prediction distribution
2. **Data Leakage** - Never train on test data
3. **Overfitting to Historical Data** - Patterns change over time
4. **Ignoring Edge Cases** - Handle empty inputs, special characters
5. **No Fallback Strategy** - Always have a backup plan
6. **Insufficient Logging** - Log everything for debugging
7. **Poor Error Messages** - Help users understand failures
8. **Hardcoded Thresholds** - Make configs adjustable
9. **No Version Control** - Track model versions meticulously
10. **Neglecting Maintenance** - ML systems require ongoing care

---

## 🎉 Congratulations!

You've learned how to integrate AI into a software project from end to end:

✅ **Business Problem** - Defined clear objectives and ROI  
✅ **System Architecture** - Designed scalable microservices  
✅ **Model Selection** - Chose the right algorithm for constraints  
✅ **Data Pipeline** - Built robust ETL and feature engineering  
✅ **API Integration** - Created production-ready REST API  
✅ **Deployment** - Deployed to Kubernetes with CI/CD  
✅ **Monitoring** - Set up observability and alerting  

---

## 📚 Further Reading

- **Books:**
  - "Designing Machine Learning Systems" by Chip Huyen
  - "Building Machine Learning Powered Applications" by Emmanuel Ameisen
  - "Machine Learning Engineering" by Andriy Burkov

- **Resources:**
  - [Google ML Best Practices](https://developers.google.com/machine-learning/guides)
  - [AWS ML Best Practices](https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/machine-learning-lens.html)
  - [MLOps Community](https://mlops.community/)

---

## 🔗 Complete Guide Navigation

1. [Overview & Business Problem](01_Overview_Business_Problem.md)
2. [System Architecture Design](02_System_Architecture_Design.md)
3. [AI Model Selection](03_AI_Model_Selection.md)
4. [Data Pipeline](04_Data_Pipeline.md)
5. [API Integration & Code](05_API_Integration_Code.md)
6. [Deployment & Monitoring](06_Deployment_Monitoring.md) ⬅️ You are here

---

**🚀 Now go build amazing AI-powered applications!**
