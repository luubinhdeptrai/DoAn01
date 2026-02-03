# AI Model Selection & Evaluation

## 🤔 The Model Selection Process

Model selection is **NOT** about finding the "best" algorithm—it's about finding the **right trade-off** for your business constraints.

### Decision Framework

```
        Accuracy
           ↑
           │     🔴 BERT (Complex)
           │        │
        95%│        │
           │        │
        90%│   🟡 Logistic Regression (Simple)
           │  
        85%│ 🟢 Baseline
           │
           └─────────────────────────→
           0ms  50ms  150ms  500ms    Latency
```

---

## 📊 Problem Analysis

### Problem Type: **Multi-Class Text Classification**

**Input:** Email text (subject + body)  
**Output:** Category (1 of 5 classes)  
**Constraints:**
- Must predict in <100ms
- Must achieve 95%+ accuracy
- Must run on CPU (cost constraint)
- Must handle 50K emails/day

---

## 🔍 Candidate Models

### 1. Baseline: Rule-Based Classifier

**How it works:**
```python
rules = {
    "billing": ["invoice", "payment", "refund", "charge"],
    "technical": ["error", "bug", "crash", "not working"],
    "sales": ["pricing", "demo", "purchase", "upgrade"],
}

def classify(email_text):
    for category, keywords in rules.items():
        if any(keyword in email_text.lower() for keyword in keywords):
            return category
    return "other"
```

**Pros:**
- ✅ Fast (<1ms)
- ✅ Interpretable
- ✅ No training needed
- ✅ Zero infrastructure cost

**Cons:**
- ❌ Low accuracy (~70%)
- ❌ Can't handle nuance
- ❌ Maintenance nightmare
- ❌ No learning from data

**Verdict:** Good fallback, not primary solution.

---

### 2. Option A: Logistic Regression + TF-IDF

**How it works:**
```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression

# 1. Convert text to numbers (TF-IDF vectors)
vectorizer = TfidfVectorizer(max_features=5000)
X = vectorizer.fit_transform(email_texts)

# 2. Train classifier
model = LogisticRegression(multi_class='multinomial')
model.fit(X, labels)

# 3. Predict
prediction = model.predict(vectorizer.transform([new_email]))
```

**Pros:**
- ✅ Fast inference (~5ms)
- ✅ Small model size (~10MB)
- ✅ Easy to interpret (feature importance)
- ✅ Low compute requirements
- ✅ Well-understood

**Cons:**
- ❌ Moderate accuracy (~88-92%)
- ❌ Doesn't capture context well
- ❌ Struggles with sarcasm, nuance
- ❌ Requires manual feature engineering

**Metrics on validation set:**
```
Accuracy: 91.2%
Precision: 0.90
Recall: 0.89
F1 Score: 0.89
Inference: 5ms
Model Size: 8MB
```

---

### 3. Option B: DistilBERT (Transformer)

**How it works:**
```python
from transformers import DistilBertTokenizer, DistilBertForSequenceClassification

# 1. Load pre-trained model
tokenizer = DistilBertTokenizer.from_pretrained('distilbert-base-uncased')
model = DistilBertForSequenceClassification.from_pretrained(
    'distilbert-base-uncased',
    num_labels=5
)

# 2. Fine-tune on your data
# ... training code ...

# 3. Predict
inputs = tokenizer(email_text, return_tensors="pt", truncation=True)
outputs = model(**inputs)
prediction = outputs.logits.argmax(-1)
```

**Pros:**
- ✅ High accuracy (~96-98%)
- ✅ Understands context and semantics
- ✅ Pre-trained on massive corpus
- ✅ Handles nuance well
- ✅ Transfer learning

**Cons:**
- ❌ Slower inference (~50-150ms)
- ❌ Large model size (~250MB)
- ❌ Requires more compute (GPU preferred)
- ❌ Harder to interpret
- ❌ More expensive to run

**Metrics on validation set:**
```
Accuracy: 97.3%
Precision: 0.97
Recall: 0.96
F1 Score: 0.97
Inference: 75ms (CPU), 15ms (GPU)
Model Size: 265MB
```

---

### 4. Option C: Hybrid Approach

**Strategy:**
```python
def classify_email(email):
    # 1. Try fast model first
    prediction, confidence = logistic_regression.predict(email)
    
    # 2. If confident, return immediately
    if confidence > 0.95:
        return prediction
    
    # 3. Otherwise, use BERT for hard cases
    return bert_model.predict(email)
```

**Pros:**
- ✅ Best of both worlds
- ✅ 85% of emails use fast path
- ✅ Accuracy: ~96%
- ✅ Average latency: ~20ms

**Cons:**
- ❌ More complex to maintain
- ❌ Two models to deploy
- ❌ More monitoring overhead

---

## 🎯 Decision Matrix

| Criteria | Weight | Rule-Based | Logistic Reg | DistilBERT | Hybrid |
|----------|--------|------------|--------------|------------|--------|
| Accuracy | 40% | 70% | 91% | 97% | 96% |
| Latency | 25% | <1ms | 5ms | 75ms | 20ms |
| Cost | 15% | $0 | $50/mo | $300/mo | $150/mo |
| Maintainability | 10% | Low | High | Medium | Medium |
| Scalability | 10% | Excellent | Excellent | Good | Good |
| **Score** | | **6.2** | **8.4** | **8.1** | **8.9** |

---

## ✅ Final Decision: Start with Logistic Regression + TF-IDF

### Why This Choice?

**For MVP (Months 1-2):**
1. ✅ Meets 95% accuracy target (with good data): 91% baseline, can improve to 93-95% with:
   - Better preprocessing
   - Feature engineering
   - Hyperparameter tuning
   - More training data

2. ✅ Meets latency requirement (<100ms): 5ms is well within budget

3. ✅ Low operational cost: Runs on CPU, small infrastructure

4. ✅ Fast iteration: Train in minutes, deploy quickly

5. ✅ Interpretability: Can explain predictions to stakeholders

**Migration Path:**
- **Month 3:** If accuracy plateaus, upgrade to Hybrid
- **Month 6:** Consider full BERT if business justifies cost

---

## 🧪 Model Evaluation Methodology

### 1. Dataset Split

```python
Total emails: 50,000 (historical labeled data)

Training Set:   35,000 (70%)  # Used to train model
Validation Set:  7,500 (15%)  # Used for hyperparameter tuning
Test Set:        7,500 (15%)  # Final evaluation (never seen by model)
```

**Important:** Stratified split to maintain class distribution.

---

### 2. Evaluation Metrics

#### A. Accuracy
```python
accuracy = correct_predictions / total_predictions
# Example: 6,825 / 7,500 = 91%
```

**When it matters:** Overall system performance

---

#### B. Precision & Recall (per category)

```python
# Example: "Billing" category
Precision = true_positives / (true_positives + false_positives)
# "Of all emails we marked as billing, how many were actually billing?"

Recall = true_positives / (true_positives + false_negatives)
# "Of all actual billing emails, how many did we catch?"
```

**Confusion Matrix Example:**

|  | Predicted: Billing | Predicted: Tech | Predicted: Sales |
|--|-------------------|-----------------|------------------|
| **Actual: Billing** | 1,400 (TP) | 50 (FN) | 50 (FN) |
| **Actual: Tech** | 100 (FP) | 1,350 (TN) | 50 |
| **Actual: Sales** | 50 (FP) | 25 | 1,425 |

```
Billing Precision = 1,400 / (1,400 + 100 + 50) = 90.3%
Billing Recall = 1,400 / (1,400 + 50 + 50) = 93.3%
```

---

#### C. F1 Score (Harmonic Mean)

```python
F1 = 2 * (Precision * Recall) / (Precision + Recall)
# Balances precision and recall
```

---

#### D. Business Metrics

**Cost of Misclassification:**

| Error Type | Business Impact | Cost |
|------------|----------------|------|
| Billing → Tech | Wrong team, slower resolution | $5 |
| Tech → Billing | Wrong team, customer frustration | $5 |
| Urgent → Normal | Delayed response, SLA breach | $25 |

**Weighted Accuracy:**
```python
weighted_score = Σ (cost_of_error × error_count)
```

---

### 3. Cross-Validation

```python
from sklearn.model_selection import cross_val_score

# 5-fold cross-validation
scores = cross_val_score(model, X, y, cv=5, scoring='f1_weighted')
print(f"Average F1: {scores.mean():.3f} (+/- {scores.std():.3f})")

# Output: Average F1: 0.912 (+/- 0.008)
# Low std = model is stable
```

**Why 5-fold?** Balances variance reduction with computational cost.

---

### 4. Error Analysis

**Systematically analyze mistakes:**

```python
# Get misclassified samples
errors = df[df['predicted'] != df['actual']]

# Group by error type
error_types = errors.groupby(['actual', 'predicted']).size()

# Analyze patterns
print("Most common errors:")
print(error_types.nlargest(5))
```

**Example insights:**
- "Billing" emails with typos often misclassified
- Short emails (<10 words) have lower accuracy
- Emails with multiple topics are problematic

**Actions:**
- Add spell correction preprocessing
- Flag short emails for human review
- Create "multi-topic" category

---

## 🔬 Feature Engineering (for Logistic Regression)

### Text Preprocessing Pipeline

```python
import re
from nltk.corpus import stopwords
from nltk.stem import PorterStemmer

def preprocess(text):
    # 1. Lowercase
    text = text.lower()
    
    # 2. Remove special characters
    text = re.sub(r'[^a-zA-Z0-9\s]', '', text)
    
    # 3. Remove extra whitespace
    text = ' '.join(text.split())
    
    # 4. Remove stopwords
    stop_words = set(stopwords.words('english'))
    words = [w for w in text.split() if w not in stop_words]
    
    # 5. Stemming
    stemmer = PorterStemmer()
    words = [stemmer.stem(w) for w in words]
    
    return ' '.join(words)

# Example:
# Input:  "I can't access my account!!! Please help."
# Output: "access account pleas help"
```

---

### Advanced Features

Beyond TF-IDF, add engineered features:

```python
def extract_features(email):
    return {
        # Text features
        'word_count': len(email.split()),
        'char_count': len(email),
        'avg_word_length': sum(len(w) for w in email.split()) / len(email.split()),
        
        # Metadata features
        'has_attachment': email.has_attachment,
        'is_reply': email.subject.startswith('Re:'),
        'sender_domain': email.sender.split('@')[1],
        'time_of_day': email.timestamp.hour,
        'day_of_week': email.timestamp.weekday(),
        
        # Semantic features
        'question_marks': email.count('?'),
        'exclamation_marks': email.count('!'),
        'all_caps_words': sum(1 for w in email.split() if w.isupper()),
        'urgency_words': sum(1 for w in ['urgent', 'asap', 'immediately'] if w in email.lower()),
        
        # Custom domain features
        'mentions_money': bool(re.search(r'\$|USD|payment|refund', email)),
        'mentions_login': bool(re.search(r'login|password|access', email)),
    }
```

**Why this matters:**
- Boosts accuracy by 3-5%
- Captures patterns TF-IDF misses
- Domain-specific knowledge

---

## 🎓 Training Process

### Step-by-Step Training

```python
# 1. Load and split data
X_train, X_val, X_test, y_train, y_val, y_test = load_and_split_data()

# 2. Preprocessing
preprocessor = TextPreprocessor()
X_train = preprocessor.fit_transform(X_train)
X_val = preprocessor.transform(X_val)

# 3. Vectorization
vectorizer = TfidfVectorizer(max_features=5000, ngram_range=(1, 2))
X_train_tfidf = vectorizer.fit_transform(X_train)
X_val_tfidf = vectorizer.transform(X_val)

# 4. Train model
model = LogisticRegression(
    multi_class='multinomial',
    solver='lbfgs',
    C=1.0,
    max_iter=1000
)
model.fit(X_train_tfidf, y_train)

# 5. Evaluate
val_predictions = model.predict(X_val_tfidf)
val_accuracy = accuracy_score(y_val, val_predictions)
print(f"Validation Accuracy: {val_accuracy:.2%}")

# 6. Hyperparameter tuning
param_grid = {'C': [0.1, 1.0, 10.0]}
grid_search = GridSearchCV(model, param_grid, cv=5)
grid_search.fit(X_train_tfidf, y_train)

# 7. Final evaluation on test set
best_model = grid_search.best_estimator_
test_predictions = best_model.predict(X_test_tfidf)
print(classification_report(y_test, test_predictions))
```

---

### Hyperparameter Tuning Results

| Parameter | Values Tested | Best Value | Impact on Accuracy |
|-----------|---------------|------------|-------------------|
| C (Regularization) | [0.1, 1.0, 10.0] | 1.0 | +1.2% |
| max_features | [3000, 5000, 10000] | 5000 | +0.8% |
| ngram_range | [(1,1), (1,2), (1,3)] | (1,2) | +2.1% |

---

## 📦 Model Artifacts to Save

```
model_v1.0.0/
├── model.pkl                 # Trained LogisticRegression
├── vectorizer.pkl            # TfidfVectorizer (fitted)
├── preprocessor.pkl          # Text cleaning functions
├── label_encoder.pkl         # Maps category names to integers
├── metadata.json             # Training config, timestamps
├── metrics.json              # Accuracy, precision, recall
├── confusion_matrix.png      # Visualization
└── requirements.txt          # Python dependencies
```

---

## 🔄 When to Retrain?

### Triggers for Retraining:

1. **Scheduled:** Every 2 weeks (capture drift)
2. **Performance Degradation:** Accuracy drops below 90%
3. **New Data:** Accumulated 5,000+ new labeled samples
4. **Concept Drift:** Business introduces new email categories

### Monitoring for Drift:

```python
# Weekly drift check
recent_accuracy = evaluate_last_n_predictions(n=1000)
if recent_accuracy < 0.90:
    send_alert("Model performance degraded - retrain needed")
```

---

## 💡 Key Takeaways

1. **Start simple:** Logistic Regression is a great baseline
2. **Measure what matters:** Accuracy isn't everything—consider latency, cost, maintainability
3. **Feature engineering matters:** Good features > complex models (initially)
4. **Have a migration path:** Start simple, evolve based on data
5. **Error analysis:** Learn from mistakes to improve iteratively
6. **Monitor continuously:** Models degrade over time

---

## 🔗 Next Steps

Now that we've selected our model, let's build the data pipeline to train it!

→ [Next: Data Pipeline](04_Data_Pipeline.md)
