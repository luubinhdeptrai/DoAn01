# API Integration & Sample Code

## 🚀 Building the ML-Powered API

Now let's integrate everything into a production-ready REST API using **FastAPI**.

---

## 📁 Project Structure

```
email-classifier/
├── app/
│   ├── __init__.py
│   ├── main.py                 # FastAPI app entry point
│   ├── api/
│   │   ├── __init__.py
│   │   ├── routes.py           # API endpoints
│   │   └── schemas.py          # Pydantic models
│   ├── services/
│   │   ├── __init__.py
│   │   ├── classifier.py       # ML model service
│   │   ├── preprocessor.py     # Text preprocessing
│   │   └── router.py           # Email routing logic
│   ├── models/
│   │   ├── __init__.py
│   │   └── ml_model.py         # Model loading/inference
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py           # Configuration
│   │   └── logging.py          # Logging setup
│   └── utils/
│       ├── __init__.py
│       └── cache.py            # Redis caching
├── models/                      # Trained model artifacts
│   ├── model_v1.0.0.pkl
│   ├── vectorizer.pkl
│   └── preprocessor.pkl
├── tests/
│   ├── test_api.py
│   └── test_classifier.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
└── README.md
```

---

## ⚙️ Configuration

```python
# app/core/config.py
from pydantic_settings import BaseSettings
from functools import lru_cache

class Settings(BaseSettings):
    # App
    APP_NAME: str = "Email Classifier API"
    APP_VERSION: str = "1.0.0"
    DEBUG: bool = False
    
    # API
    API_PREFIX: str = "/api/v1"
    HOST: str = "0.0.0.0"
    PORT: int = 8000
    
    # Model
    MODEL_PATH: str = "./models/model_v1.0.0.pkl"
    VECTORIZER_PATH: str = "./models/vectorizer.pkl"
    PREPROCESSOR_PATH: str = "./models/preprocessor.pkl"
    CONFIDENCE_THRESHOLD: float = 0.85
    
    # Redis
    REDIS_HOST: str = "localhost"
    REDIS_PORT: int = 6379
    REDIS_DB: int = 0
    CACHE_TTL: int = 3600  # 1 hour
    
    # Database
    DATABASE_URL: str = "postgresql://user:pass@localhost/emaildb"
    
    # Monitoring
    ENABLE_METRICS: bool = True
    LOG_LEVEL: str = "INFO"
    
    class Config:
        env_file = ".env"

@lru_cache()
def get_settings():
    return Settings()
```

---

## 🧠 ML Model Service

```python
# app/models/ml_model.py
import joblib
import numpy as np
from typing import Tuple, List
from pathlib import Path

class EmailClassifierModel:
    def __init__(self, model_path: str, vectorizer_path: str, preprocessor_path: str):
        self.model = joblib.load(model_path)
        self.vectorizer = joblib.load(vectorizer_path)
        self.preprocessor = joblib.load(preprocessor_path)
        
        # Category mapping
        self.categories = [
            'technical_support',
            'billing',
            'feature_request',
            'sales',
            'complaint'
        ]
    
    def predict(self, text: str) -> Tuple[str, float, List[float]]:
        """
        Predict email category
        
        Returns:
            - category (str): Predicted category
            - confidence (float): Confidence score for predicted category
            - probabilities (list): Probabilities for all categories
        """
        
        # 1. Preprocess text
        cleaned_text = self.preprocessor.clean_text(text)
        
        # 2. Vectorize
        features = self.vectorizer.transform([cleaned_text])
        
        # 3. Predict
        prediction = self.model.predict(features)[0]
        probabilities = self.model.predict_proba(features)[0]
        
        # 4. Get category name and confidence
        category = self.categories[prediction]
        confidence = float(probabilities[prediction])
        
        return category, confidence, probabilities.tolist()
    
    def predict_batch(self, texts: List[str]) -> List[Tuple[str, float, List[float]]]:
        """Batch prediction for multiple emails"""
        
        # Preprocess all texts
        cleaned_texts = [self.preprocessor.clean_text(text) for text in texts]
        
        # Vectorize
        features = self.vectorizer.transform(cleaned_texts)
        
        # Predict
        predictions = self.model.predict(features)
        probabilities = self.model.predict_proba(features)
        
        # Format results
        results = []
        for pred, probs in zip(predictions, probabilities):
            category = self.categories[pred]
            confidence = float(probs[pred])
            results.append((category, confidence, probs.tolist()))
        
        return results
```

---

## 🔄 Classifier Service (Business Logic)

```python
# app/services/classifier.py
import logging
from typing import Dict, Optional
from app.models.ml_model import EmailClassifierModel
from app.core.config import get_settings
from app.utils.cache import RedisCache

logger = logging.getLogger(__name__)
settings = get_settings()

class ClassifierService:
    def __init__(self):
        # Load ML model
        self.model = EmailClassifierModel(
            model_path=settings.MODEL_PATH,
            vectorizer_path=settings.VECTORIZER_PATH,
            preprocessor_path=settings.PREPROCESSOR_PATH
        )
        
        # Initialize cache
        self.cache = RedisCache(
            host=settings.REDIS_HOST,
            port=settings.REDIS_PORT,
            db=settings.REDIS_DB
        )
        
        # Rule-based fallback
        self.rule_based_classifier = RuleBasedClassifier()
    
    async def classify_email(self, text: str, metadata: Optional[Dict] = None) -> Dict:
        """
        Classify email with caching and fallback
        
        Args:
            text: Email text (subject + body)
            metadata: Optional metadata (sender, timestamp, etc.)
        
        Returns:
            Classification result with category, confidence, routing info
        """
        
        # 1. Check cache
        cache_key = f"classification:{hash(text)}"
        cached_result = await self.cache.get(cache_key)
        if cached_result:
            logger.info("Cache hit for email classification")
            return cached_result
        
        try:
            # 2. ML prediction
            category, confidence, probabilities = self.model.predict(text)
            
            # 3. Low confidence handling
            if confidence < settings.CONFIDENCE_THRESHOLD:
                logger.warning(f"Low confidence: {confidence:.2f} for text: {text[:50]}...")
                
                # Try rule-based fallback
                fallback_category = self.rule_based_classifier.classify(text)
                if fallback_category:
                    result = {
                        'category': fallback_category,
                        'confidence': 0.7,  # Default confidence for rule-based
                        'source': 'rule_based',
                        'requires_human_review': True
                    }
                else:
                    result = {
                        'category': category,
                        'confidence': confidence,
                        'source': 'ml_low_confidence',
                        'requires_human_review': True
                    }
            else:
                # 4. High confidence ML result
                result = {
                    'category': category,
                    'confidence': confidence,
                    'source': 'ml',
                    'requires_human_review': False,
                    'all_probabilities': {
                        cat: prob for cat, prob in zip(self.model.categories, probabilities)
                    }
                }
            
            # 5. Add routing information
            result['routing'] = self._get_routing_info(result['category'], metadata)
            
            # 6. Cache result
            await self.cache.set(cache_key, result, ttl=settings.CACHE_TTL)
            
            return result
            
        except Exception as e:
            logger.error(f"Classification error: {e}")
            
            # Fallback to rule-based
            fallback_category = self.rule_based_classifier.classify(text)
            return {
                'category': fallback_category or 'unknown',
                'confidence': 0.5,
                'source': 'fallback',
                'requires_human_review': True,
                'error': str(e)
            }
    
    def _get_routing_info(self, category: str, metadata: Optional[Dict]) -> Dict:
        """Determine routing based on category and metadata"""
        
        routing_rules = {
            'technical_support': {
                'team': 'support_team_a',
                'queue': 'support_queue',
                'sla_hours': 24
            },
            'billing': {
                'team': 'billing_team',
                'queue': 'billing_queue',
                'sla_hours': 48
            },
            'feature_request': {
                'team': 'product_team',
                'queue': 'feature_requests',
                'sla_hours': 168  # 1 week
            },
            'sales': {
                'team': 'sales_team',
                'queue': 'sales_queue',
                'sla_hours': 4
            },
            'complaint': {
                'team': 'customer_success',
                'queue': 'urgent_queue',
                'sla_hours': 12
            }
        }
        
        routing = routing_rules.get(category, routing_rules['technical_support'])
        
        # Check for urgency markers in metadata
        if metadata and metadata.get('is_urgent'):
            routing['priority'] = 'high'
            routing['sla_hours'] = routing['sla_hours'] // 2
        else:
            routing['priority'] = 'normal'
        
        return routing


class RuleBasedClassifier:
    """Simple rule-based classifier as fallback"""
    
    def __init__(self):
        self.rules = {
            'billing': ['invoice', 'payment', 'refund', 'charge', 'bill', 'subscription'],
            'technical_support': ['error', 'bug', 'crash', 'not working', 'issue', 'broken'],
            'feature_request': ['feature', 'enhancement', 'suggestion', 'would like', 'wish'],
            'sales': ['pricing', 'demo', 'purchase', 'upgrade', 'quote', 'trial'],
            'complaint': ['disappointed', 'frustrated', 'unhappy', 'terrible', 'awful']
        }
    
    def classify(self, text: str) -> Optional[str]:
        text_lower = text.lower()
        
        # Count keyword matches per category
        scores = {}
        for category, keywords in self.rules.items():
            scores[category] = sum(1 for keyword in keywords if keyword in text_lower)
        
        # Return category with most matches (if any)
        if max(scores.values()) > 0:
            return max(scores, key=scores.get)
        
        return None
```

---

## 🎯 API Endpoints

### Schema Definitions

```python
# app/api/schemas.py
from pydantic import BaseModel, Field, validator
from typing import Optional, List, Dict
from datetime import datetime

class EmailInput(BaseModel):
    subject: str = Field(..., min_length=1, max_length=500)
    body: str = Field(..., min_length=1, max_length=10000)
    sender: Optional[str] = None
    timestamp: Optional[datetime] = None
    is_urgent: bool = False
    
    @validator('subject', 'body')
    def text_not_empty(cls, v):
        if not v.strip():
            raise ValueError('Text cannot be empty')
        return v

class ClassificationResult(BaseModel):
    category: str
    confidence: float
    source: str  # 'ml', 'rule_based', 'fallback'
    requires_human_review: bool
    routing: Dict[str, any]
    all_probabilities: Optional[Dict[str, float]] = None
    processing_time_ms: float

class BatchEmailInput(BaseModel):
    emails: List[EmailInput]

class BatchClassificationResult(BaseModel):
    results: List[ClassificationResult]
    total_processed: int
    processing_time_ms: float

class HealthCheck(BaseModel):
    status: str
    version: str
    model_loaded: bool
    cache_available: bool
```

---

### API Routes

```python
# app/api/routes.py
from fastapi import APIRouter, HTTPException, status
from app.api.schemas import (
    EmailInput, ClassificationResult,
    BatchEmailInput, BatchClassificationResult,
    HealthCheck
)
from app.services.classifier import ClassifierService
from app.core.config import get_settings
import time
import logging

router = APIRouter()
logger = logging.getLogger(__name__)
settings = get_settings()

# Initialize classifier service (singleton)
classifier_service = ClassifierService()


@router.post("/classify", response_model=ClassificationResult, status_code=status.HTTP_200_OK)
async def classify_email(email: EmailInput):
    """
    Classify a single email
    
    - **subject**: Email subject line
    - **body**: Email body text
    - **sender**: Optional sender email address
    - **is_urgent**: Optional urgency flag
    """
    
    start_time = time.time()
    
    try:
        # Combine subject and body
        text = f"{email.subject} {email.body}"
        
        # Metadata
        metadata = {
            'sender': email.sender,
            'timestamp': email.timestamp,
            'is_urgent': email.is_urgent
        }
        
        # Classify
        result = await classifier_service.classify_email(text, metadata)
        
        # Add processing time
        result['processing_time_ms'] = (time.time() - start_time) * 1000
        
        return result
        
    except Exception as e:
        logger.error(f"Classification failed: {e}")
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail=f"Classification failed: {str(e)}"
        )


@router.post("/classify/batch", response_model=BatchClassificationResult)
async def classify_emails_batch(batch: BatchEmailInput):
    """Classify multiple emails in a single request"""
    
    start_time = time.time()
    
    if len(batch.emails) > 100:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Batch size limited to 100 emails"
        )
    
    try:
        results = []
        for email in batch.emails:
            text = f"{email.subject} {email.body}"
            metadata = {
                'sender': email.sender,
                'is_urgent': email.is_urgent
            }
            result = await classifier_service.classify_email(text, metadata)
            results.append(result)
        
        processing_time = (time.time() - start_time) * 1000
        
        return {
            'results': results,
            'total_processed': len(results),
            'processing_time_ms': processing_time
        }
        
    except Exception as e:
        logger.error(f"Batch classification failed: {e}")
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail=f"Batch classification failed: {str(e)}"
        )


@router.get("/health", response_model=HealthCheck)
async def health_check():
    """Health check endpoint"""
    
    try:
        # Check model
        model_loaded = classifier_service.model is not None
        
        # Check cache
        cache_available = await classifier_service.cache.ping()
        
        return {
            'status': 'healthy' if model_loaded and cache_available else 'degraded',
            'version': settings.APP_VERSION,
            'model_loaded': model_loaded,
            'cache_available': cache_available
        }
    except Exception as e:
        logger.error(f"Health check failed: {e}")
        return {
            'status': 'unhealthy',
            'version': settings.APP_VERSION,
            'model_loaded': False,
            'cache_available': False
        }


@router.get("/metrics")
async def get_metrics():
    """Get classification metrics (for monitoring)"""
    
    # In production, integrate with Prometheus
    return {
        'total_requests': 12345,
        'avg_latency_ms': 75.3,
        'cache_hit_rate': 0.42,
        'avg_confidence': 0.93
    }
```

---

## 🌐 Main Application

```python
# app/main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from app.api.routes import router
from app.core.config import get_settings
import logging

settings = get_settings()

# Configure logging
logging.basicConfig(
    level=settings.LOG_LEVEL,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

# Create FastAPI app
app = FastAPI(
    title=settings.APP_NAME,
    version=settings.APP_VERSION,
    description="AI-powered email classification API",
    docs_url="/docs",
    redoc_url="/redoc"
)

# CORS middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # In production, specify allowed origins
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Include routes
app.include_router(router, prefix=settings.API_PREFIX)


@app.on_event("startup")
async def startup_event():
    """Run on application startup"""
    logging.info(f"Starting {settings.APP_NAME} v{settings.APP_VERSION}")
    logging.info(f"Model path: {settings.MODEL_PATH}")


@app.on_event("shutdown")
async def shutdown_event():
    """Run on application shutdown"""
    logging.info("Shutting down application")


if __name__ == "__main__":
    import uvicorn
    uvicorn.run(
        "app.main:app",
        host=settings.HOST,
        port=settings.PORT,
        reload=settings.DEBUG
    )
```

---

## 🧪 Testing the API

### Using cURL

```bash
# Single email classification
curl -X POST "http://localhost:8000/api/v1/classify" \
  -H "Content-Type: application/json" \
  -d '{
    "subject": "Cannot access my account",
    "body": "I forgot my password and cannot reset it. The reset link is not working.",
    "sender": "user@example.com",
    "is_urgent": false
  }'

# Response:
# {
#   "category": "technical_support",
#   "confidence": 0.95,
#   "source": "ml",
#   "requires_human_review": false,
#   "routing": {
#     "team": "support_team_a",
#     "queue": "support_queue",
#     "sla_hours": 24,
#     "priority": "normal"
#   },
#   "processing_time_ms": 45.2
# }
```

---

### Using Python Requests

```python
# test_api_client.py
import requests

API_URL = "http://localhost:8000/api/v1"

def classify_email(subject: str, body: str):
    response = requests.post(
        f"{API_URL}/classify",
        json={
            "subject": subject,
            "body": body,
            "is_urgent": False
        }
    )
    return response.json()

# Test cases
test_emails = [
    ("Billing issue", "I was charged twice for my subscription this month."),
    ("Bug report", "The app crashes when I click the export button."),
    ("Feature request", "It would be great to have dark mode support."),
]

for subject, body in test_emails:
    result = classify_email(subject, body)
    print(f"Subject: {subject}")
    print(f"Category: {result['category']} (confidence: {result['confidence']:.2f})")
    print(f"Routing: {result['routing']['team']}")
    print("-" * 50)
```

---

## 🐳 Docker Deployment

### Dockerfile

```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Download NLTK data
RUN python -c "import nltk; nltk.download('stopwords'); nltk.download('punkt'); nltk.download('wordnet')"

# Copy application code
COPY app/ ./app/
COPY models/ ./models/

# Expose port
EXPOSE 8000

# Run application
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

### Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - REDIS_HOST=redis
      - DATABASE_URL=postgresql://user:pass@postgres:5432/emaildb
    depends_on:
      - redis
      - postgres
    volumes:
      - ./models:/app/models
  
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
  
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: emaildb
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

---

### Running with Docker

```bash
# Build and start services
docker-compose up --build

# API available at http://localhost:8000
# API docs at http://localhost:8000/docs
```

---

## 📊 Performance Optimization

### 1. Response Caching

Already implemented with Redis in `ClassifierService`.

### 2. Model Optimization

```python
# Convert model to ONNX for faster inference
import onnx
from skl2onnx import convert_sklearn
from skl2onnx.common.data_types import FloatTensorType

# Convert to ONNX
initial_type = [('float_input', FloatTensorType([None, 5000]))]
onnx_model = convert_sklearn(model, initial_types=initial_type)

# Save
with open("model.onnx", "wb") as f:
    f.write(onnx_model.SerializeToString())

# Use ONNX Runtime for inference (3-5x faster)
import onnxruntime as rt
sess = rt.InferenceSession("model.onnx")
```

### 3. Async Processing with Celery

```python
# For high-volume scenarios, process asynchronously
from celery import Celery

celery_app = Celery('tasks', broker='redis://localhost:6379/0')

@celery_app.task
def classify_email_async(email_id, text):
    result = classifier_service.classify_email(text)
    # Save to database
    db.save_classification(email_id, result)
    return result
```

---

## 💡 Key Takeaways

1. **Separation of concerns** - API layer separate from ML logic
2. **Error handling** - Fallback mechanisms for production resilience
3. **Caching** - Avoid redundant predictions
4. **Monitoring** - Log everything for debugging
5. **Scalability** - Stateless design enables horizontal scaling

---

**Next:** Let's deploy to production! → [Deployment & Monitoring](06_Deployment_Monitoring.md)
