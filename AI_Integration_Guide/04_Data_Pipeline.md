# Data Pipeline & Feature Engineering

## 🌊 Data Pipeline Overview

A robust data pipeline is **critical** for ML systems. Poor data = poor model, regardless of algorithm sophistication.

```
┌─────────────────────────────────────────────────────────────────┐
│                       DATA PIPELINE                              │
└─────────────────────────────────────────────────────────────────┘

RAW DATA → INGESTION → CLEANING → VALIDATION → FEATURE ENGINEERING 
   ↓           ↓          ↓           ↓              ↓
Storage    Logging   Transform    Quality        Training
                                   Checks        /Inference
```

---

## 📥 Data Ingestion

### Sources

1. **Historical Email Data** (for training)
   - Export from email server
   - Format: CSV, JSON, or database dump
   - Includes: subject, body, sender, timestamp, manual labels

2. **Real-time Production Data** (for inference)
   - Live emails from IMAP/SMTP
   - API webhooks from email providers
   - Message queue stream

3. **Human Labels** (for continuous learning)
   - Support agents correct misclassifications
   - Feedback loop from routing system
   - A/B test results

---

### Data Ingestion Code

```python
# data_ingestion.py
import pandas as pd
import imaplib
import email
from typing import List, Dict
from datetime import datetime

class EmailDataIngestion:
    def __init__(self, imap_server: str, username: str, password: str):
        self.imap_server = imap_server
        self.username = username
        self.password = password
    
    def fetch_emails(self, folder: str = "INBOX", limit: int = 100) -> List[Dict]:
        """Fetch emails from IMAP server"""
        
        # Connect to IMAP
        mail = imaplib.IMAP4_SSL(self.imap_server)
        mail.login(self.username, self.password)
        mail.select(folder)
        
        # Search for emails
        _, message_ids = mail.search(None, 'ALL')
        email_ids = message_ids[0].split()[-limit:]  # Last N emails
        
        emails = []
        for email_id in email_ids:
            _, msg_data = mail.fetch(email_id, '(RFC822)')
            email_body = msg_data[0][1]
            email_message = email.message_from_bytes(email_body)
            
            # Extract fields
            emails.append({
                'id': email_id.decode(),
                'subject': email_message['Subject'],
                'from': email_message['From'],
                'date': email_message['Date'],
                'body': self._get_email_body(email_message),
                'has_attachments': len(email_message.get_payload()) > 1,
            })
        
        mail.close()
        mail.logout()
        
        return emails
    
    def _get_email_body(self, email_message) -> str:
        """Extract plain text body from email"""
        if email_message.is_multipart():
            for part in email_message.walk():
                if part.get_content_type() == "text/plain":
                    return part.get_payload(decode=True).decode()
        else:
            return email_message.get_payload(decode=True).decode()
        return ""
    
    def load_historical_data(self, filepath: str) -> pd.DataFrame:
        """Load pre-labeled historical data"""
        df = pd.read_csv(filepath)
        
        # Validate required columns
        required_cols = ['subject', 'body', 'category', 'timestamp']
        if not all(col in df.columns for col in required_cols):
            raise ValueError(f"Missing required columns: {required_cols}")
        
        return df

# Usage
ingestion = EmailDataIngestion('imap.gmail.com', 'user@example.com', 'password')
emails = ingestion.fetch_emails(limit=1000)
df = pd.DataFrame(emails)
df.to_csv('raw_emails.csv', index=False)
```

---

## 🧹 Data Cleaning

### Common Issues in Email Data

1. **Encoding problems** - Special characters, emojis
2. **HTML tags** - Emails often contain HTML
3. **Quoted replies** - Previous conversation threads
4. **Signatures** - Auto-appended company signatures
5. **Boilerplate text** - Legal disclaimers
6. **Empty/spam emails** - Invalid data

---

### Data Cleaning Pipeline

```python
# data_cleaning.py
import re
from bs4 import BeautifulSoup
import html
from typing import Optional

class EmailDataCleaner:
    def __init__(self):
        # Common email signatures patterns
        self.signature_patterns = [
            r'Best regards,.*',
            r'Thanks,.*',
            r'Sent from my (iPhone|Android)',
            r'--\s*\n.*',  # Common signature delimiter
        ]
        
        # Quoted reply patterns
        self.quote_patterns = [
            r'On .* wrote:.*',
            r'>.*',  # Lines starting with >
            r'_{5,}',  # Horizontal lines
        ]
    
    def clean_text(self, text: Optional[str]) -> str:
        """Master cleaning function"""
        if not text or pd.isna(text):
            return ""
        
        text = self._decode_html(text)
        text = self._remove_html_tags(text)
        text = self._remove_urls(text)
        text = self._remove_emails(text)
        text = self._remove_phone_numbers(text)
        text = self._remove_signatures(text)
        text = self._remove_quoted_replies(text)
        text = self._normalize_whitespace(text)
        text = self._remove_special_chars(text)
        
        return text.strip()
    
    def _decode_html(self, text: str) -> str:
        """Decode HTML entities"""
        return html.unescape(text)
    
    def _remove_html_tags(self, text: str) -> str:
        """Remove HTML tags using BeautifulSoup"""
        soup = BeautifulSoup(text, 'html.parser')
        return soup.get_text()
    
    def _remove_urls(self, text: str) -> str:
        """Remove URLs"""
        return re.sub(r'http\S+|www\.\S+', '', text)
    
    def _remove_emails(self, text: str) -> str:
        """Remove email addresses"""
        return re.sub(r'\S+@\S+', '', text)
    
    def _remove_phone_numbers(self, text: str) -> str:
        """Remove phone numbers"""
        return re.sub(r'\+?\d[\d\s\-\(\)]{7,}\d', '', text)
    
    def _remove_signatures(self, text: str) -> str:
        """Remove email signatures"""
        for pattern in self.signature_patterns:
            text = re.sub(pattern, '', text, flags=re.DOTALL | re.IGNORECASE)
        return text
    
    def _remove_quoted_replies(self, text: str) -> str:
        """Remove quoted text from previous emails"""
        for pattern in self.quote_patterns:
            text = re.sub(pattern, '', text, flags=re.MULTILINE)
        return text
    
    def _normalize_whitespace(self, text: str) -> str:
        """Normalize whitespace"""
        text = re.sub(r'\s+', ' ', text)  # Multiple spaces → single space
        text = re.sub(r'\n+', '\n', text)  # Multiple newlines → single
        return text
    
    def _remove_special_chars(self, text: str) -> str:
        """Remove special characters but keep punctuation"""
        # Keep: letters, numbers, basic punctuation
        text = re.sub(r'[^\w\s.,!?;:\-\']', '', text)
        return text

# Usage
cleaner = EmailDataCleaner()
df['cleaned_subject'] = df['subject'].apply(cleaner.clean_text)
df['cleaned_body'] = df['body'].apply(cleaner.clean_text)

# Combine subject and body
df['text'] = df['cleaned_subject'] + ' ' + df['cleaned_body']
```

---

## ✅ Data Validation

### Validation Checks

```python
# data_validation.py
import pandas as pd
from typing import Tuple, List

class DataValidator:
    def __init__(self, min_text_length: int = 10, max_text_length: int = 10000):
        self.min_text_length = min_text_length
        self.max_text_length = max_text_length
    
    def validate_dataset(self, df: pd.DataFrame) -> Tuple[pd.DataFrame, List[str]]:
        """Validate and filter dataset"""
        issues = []
        original_count = len(df)
        
        # 1. Check for null values
        null_counts = df[['text', 'category']].isnull().sum()
        if null_counts.any():
            issues.append(f"Null values found: {null_counts.to_dict()}")
            df = df.dropna(subset=['text', 'category'])
        
        # 2. Check text length
        df['text_length'] = df['text'].str.len()
        invalid_length = df[
            (df['text_length'] < self.min_text_length) |
            (df['text_length'] > self.max_text_length)
        ]
        if len(invalid_length) > 0:
            issues.append(f"Invalid text length: {len(invalid_length)} samples")
            df = df[
                (df['text_length'] >= self.min_text_length) &
                (df['text_length'] <= self.max_text_length)
            ]
        
        # 3. Check for duplicates
        duplicates = df.duplicated(subset=['text'])
        if duplicates.any():
            issues.append(f"Duplicates found: {duplicates.sum()}")
            df = df.drop_duplicates(subset=['text'])
        
        # 4. Check category distribution
        category_counts = df['category'].value_counts()
        min_samples_per_class = 100
        rare_classes = category_counts[category_counts < min_samples_per_class]
        if len(rare_classes) > 0:
            issues.append(f"Rare classes: {rare_classes.to_dict()}")
        
        # 5. Check for encoding issues
        df = df[df['text'].str.contains('[^\x00-\x7F]', regex=True) == False]
        
        final_count = len(df)
        issues.append(f"Filtered {original_count - final_count} invalid samples")
        
        return df, issues

# Usage
validator = DataValidator()
df_clean, validation_issues = validator.validate_dataset(df)
print("Validation Issues:")
for issue in validation_issues:
    print(f"  - {issue}")
```

---

## 🛠️ Feature Engineering

### Text Preprocessing

```python
# feature_engineering.py
import re
import nltk
from nltk.corpus import stopwords
from nltk.stem import PorterStemmer, WordNetLemmatizer
from nltk.tokenize import word_tokenize

# Download required NLTK data
nltk.download('stopwords')
nltk.download('punkt')
nltk.download('wordnet')

class TextPreprocessor:
    def __init__(self, 
                 lowercase: bool = True,
                 remove_stopwords: bool = True,
                 stemming: bool = False,
                 lemmatization: bool = True):
        self.lowercase = lowercase
        self.remove_stopwords = remove_stopwords
        self.stemming = stemming
        self.lemmatization = lemmatization
        
        self.stop_words = set(stopwords.words('english'))
        self.stemmer = PorterStemmer()
        self.lemmatizer = WordNetLemmatizer()
    
    def preprocess(self, text: str) -> str:
        """Apply all preprocessing steps"""
        
        # Lowercase
        if self.lowercase:
            text = text.lower()
        
        # Tokenize
        tokens = word_tokenize(text)
        
        # Remove stopwords
        if self.remove_stopwords:
            tokens = [t for t in tokens if t not in self.stop_words]
        
        # Stemming
        if self.stemming:
            tokens = [self.stemmer.stem(t) for t in tokens]
        
        # Lemmatization
        if self.lemmatization:
            tokens = [self.lemmatizer.lemmatize(t) for t in tokens]
        
        return ' '.join(tokens)

# Usage
preprocessor = TextPreprocessor()
df['preprocessed_text'] = df['text'].apply(preprocessor.preprocess)
```

---

### Feature Extraction

```python
# feature_extraction.py
from sklearn.feature_extraction.text import TfidfVectorizer, CountVectorizer
import numpy as np
import pandas as pd

class FeatureExtractor:
    def __init__(self):
        self.tfidf_vectorizer = None
        self.fitted = False
    
    def fit_transform(self, texts: pd.Series) -> pd.DataFrame:
        """Fit vectorizer and transform texts"""
        
        # 1. TF-IDF features
        self.tfidf_vectorizer = TfidfVectorizer(
            max_features=5000,
            ngram_range=(1, 2),  # Unigrams and bigrams
            min_df=5,  # Ignore terms that appear in <5 documents
            max_df=0.8,  # Ignore terms that appear in >80% documents
        )
        tfidf_features = self.tfidf_vectorizer.fit_transform(texts)
        
        # 2. Statistical features
        stat_features = self._extract_statistical_features(texts)
        
        # 3. Domain-specific features
        domain_features = self._extract_domain_features(texts)
        
        # Combine all features
        self.fitted = True
        return self._combine_features(tfidf_features, stat_features, domain_features)
    
    def transform(self, texts: pd.Series) -> pd.DataFrame:
        """Transform new texts using fitted vectorizer"""
        if not self.fitted:
            raise ValueError("FeatureExtractor must be fitted first")
        
        tfidf_features = self.tfidf_vectorizer.transform(texts)
        stat_features = self._extract_statistical_features(texts)
        domain_features = self._extract_domain_features(texts)
        
        return self._combine_features(tfidf_features, stat_features, domain_features)
    
    def _extract_statistical_features(self, texts: pd.Series) -> pd.DataFrame:
        """Extract statistical text features"""
        features = pd.DataFrame()
        
        features['word_count'] = texts.str.split().str.len()
        features['char_count'] = texts.str.len()
        features['avg_word_length'] = features['char_count'] / features['word_count']
        features['sentence_count'] = texts.str.count(r'[.!?]') + 1
        features['unique_word_ratio'] = texts.apply(
            lambda x: len(set(x.split())) / len(x.split()) if len(x.split()) > 0 else 0
        )
        
        return features
    
    def _extract_domain_features(self, texts: pd.Series) -> pd.DataFrame:
        """Extract domain-specific features for email classification"""
        features = pd.DataFrame()
        
        # Question indicators
        features['question_marks'] = texts.str.count(r'\?')
        features['has_question'] = features['question_marks'] > 0
        
        # Urgency indicators
        urgency_words = ['urgent', 'asap', 'immediately', 'critical', 'emergency']
        features['urgency_score'] = texts.apply(
            lambda x: sum(word in x.lower() for word in urgency_words)
        )
        
        # Sentiment indicators
        features['exclamation_marks'] = texts.str.count(r'!')
        features['all_caps_words'] = texts.apply(
            lambda x: sum(1 for word in x.split() if word.isupper() and len(word) > 2)
        )
        
        # Category-specific keywords
        features['mentions_billing'] = texts.str.contains(
            r'invoice|payment|refund|charge|bill', case=False, regex=True
        ).astype(int)
        
        features['mentions_technical'] = texts.str.contains(
            r'error|bug|crash|not working|issue', case=False, regex=True
        ).astype(int)
        
        features['mentions_account'] = texts.str.contains(
            r'login|password|access|account', case=False, regex=True
        ).astype(int)
        
        return features
    
    def _combine_features(self, tfidf_features, stat_features, domain_features):
        """Combine all feature types"""
        from scipy.sparse import hstack
        
        # Convert DataFrames to sparse matrices
        stat_sparse = stat_features.to_numpy()
        domain_sparse = domain_features.to_numpy()
        
        # Combine
        combined = hstack([tfidf_features, stat_sparse, domain_sparse])
        
        return combined

# Usage
feature_extractor = FeatureExtractor()
X_train = feature_extractor.fit_transform(df_train['preprocessed_text'])
X_test = feature_extractor.transform(df_test['preprocessed_text'])
```

---

## 📊 Data Splitting Strategy

### Stratified Split

```python
# data_splitting.py
from sklearn.model_selection import train_test_split
import pandas as pd

def split_data(df: pd.DataFrame, test_size: float = 0.15, val_size: float = 0.15):
    """Split data into train/val/test with stratification"""
    
    # First split: train+val vs test
    train_val, test = train_test_split(
        df,
        test_size=test_size,
        stratify=df['category'],
        random_state=42
    )
    
    # Second split: train vs val
    val_size_adjusted = val_size / (1 - test_size)
    train, val = train_test_split(
        train_val,
        test_size=val_size_adjusted,
        stratify=train_val['category'],
        random_state=42
    )
    
    print(f"Train size: {len(train)} ({len(train)/len(df)*100:.1f}%)")
    print(f"Val size:   {len(val)} ({len(val)/len(df)*100:.1f}%)")
    print(f"Test size:  {len(test)} ({len(test)/len(df)*100:.1f}%)")
    
    # Verify class distribution
    print("\nClass distribution:")
    print("Train:", train['category'].value_counts(normalize=True).round(3).to_dict())
    print("Val:  ", val['category'].value_counts(normalize=True).round(3).to_dict())
    print("Test: ", test['category'].value_counts(normalize=True).round(3).to_dict())
    
    return train, val, test

# Usage
train_df, val_df, test_df = split_data(df_clean)
```

---

## 💾 Data Storage & Versioning

### Data Versioning with DVC

```bash
# Install DVC
pip install dvc

# Initialize DVC
dvc init

# Add data files to version control
dvc add data/raw_emails.csv
dvc add data/train.csv
dvc add data/val.csv
dvc add data/test.csv

# Commit to git
git add data/*.dvc .dvc/.gitignore
git commit -m "Version dataset v1.0"

# Push data to remote storage (S3, GCS, etc.)
dvc remote add -d storage s3://my-bucket/email-classifier-data
dvc push
```

---

### Data Storage Structure

```
data/
├── raw/
│   ├── emails_2024_01.csv
│   ├── emails_2024_02.csv
│   └── ...
├── processed/
│   ├── train.csv
│   ├── val.csv
│   └── test.csv
├── features/
│   ├── X_train.npz          # Sparse matrix
│   ├── X_val.npz
│   ├── X_test.npz
│   ├── y_train.npy
│   ├── y_val.npy
│   └── y_test.npy
└── metadata/
    ├── data_stats.json
    ├── class_distribution.json
    └── feature_names.json
```

---

## 🔄 Data Pipeline Orchestration

### Complete Pipeline Script

```python
# pipeline.py
import pandas as pd
import joblib
from pathlib import Path

class EmailDataPipeline:
    def __init__(self, data_dir: Path):
        self.data_dir = data_dir
        self.ingestion = EmailDataIngestion(...)
        self.cleaner = EmailDataCleaner()
        self.validator = DataValidator()
        self.preprocessor = TextPreprocessor()
        self.feature_extractor = FeatureExtractor()
    
    def run_training_pipeline(self, raw_data_path: str):
        """Execute full training data pipeline"""
        
        print("1. Loading data...")
        df = pd.read_csv(raw_data_path)
        
        print("2. Cleaning data...")
        df['text'] = df.apply(
            lambda row: self.cleaner.clean_text(row['subject']) + ' ' + 
                       self.cleaner.clean_text(row['body']),
            axis=1
        )
        
        print("3. Validating data...")
        df, issues = self.validator.validate_dataset(df)
        for issue in issues:
            print(f"   - {issue}")
        
        print("4. Preprocessing text...")
        df['preprocessed_text'] = df['text'].apply(self.preprocessor.preprocess)
        
        print("5. Splitting data...")
        train_df, val_df, test_df = split_data(df)
        
        print("6. Extracting features...")
        X_train = self.feature_extractor.fit_transform(train_df['preprocessed_text'])
        X_val = self.feature_extractor.transform(val_df['preprocessed_text'])
        X_test = self.feature_extractor.transform(test_df['preprocessed_text'])
        
        print("7. Saving processed data...")
        self._save_features(X_train, train_df['category'], 'train')
        self._save_features(X_val, val_df['category'], 'val')
        self._save_features(X_test, test_df['category'], 'test')
        
        print("8. Saving pipeline artifacts...")
        joblib.dump(self.feature_extractor, self.data_dir / 'feature_extractor.pkl')
        joblib.dump(self.preprocessor, self.data_dir / 'preprocessor.pkl')
        
        print("✅ Pipeline complete!")
    
    def _save_features(self, X, y, split_name):
        from scipy.sparse import save_npz
        import numpy as np
        
        save_npz(self.data_dir / f'X_{split_name}.npz', X)
        np.save(self.data_dir / f'y_{split_name}.npy', y.values)

# Usage
pipeline = EmailDataPipeline(Path('data/'))
pipeline.run_training_pipeline('data/raw/emails.csv')
```

---

## 📈 Data Quality Monitoring

### Ongoing Data Quality Checks

```python
# data_monitoring.py
import pandas as pd
from scipy.stats import ks_2samp

class DataMonitor:
    def __init__(self, baseline_stats: dict):
        self.baseline_stats = baseline_stats
    
    def check_distribution_shift(self, new_data: pd.DataFrame) -> dict:
        """Detect distribution shift in production data"""
        
        alerts = []
        
        # 1. Check text length distribution
        baseline_lengths = self.baseline_stats['text_lengths']
        new_lengths = new_data['text'].str.len()
        stat, p_value = ks_2samp(baseline_lengths, new_lengths)
        
        if p_value < 0.05:
            alerts.append({
                'type': 'distribution_shift',
                'feature': 'text_length',
                'p_value': p_value
            })
        
        # 2. Check vocabulary drift
        baseline_vocab = set(self.baseline_stats['vocabulary'])
        new_vocab = set(' '.join(new_data['text']).split())
        overlap = len(baseline_vocab & new_vocab) / len(baseline_vocab)
        
        if overlap < 0.8:
            alerts.append({
                'type': 'vocabulary_drift',
                'overlap': overlap
            })
        
        return alerts

# Usage: Run daily to detect data issues early
```

---

## 💡 Key Takeaways

1. **Data quality > Data quantity** - Clean 1,000 samples > noisy 10,000
2. **Version everything** - Data, code, models, configs
3. **Monitor continuously** - Data drift happens in production
4. **Automate pipelines** - Reduce manual errors
5. **Feature engineering matters** - Domain knowledge improves models

---

**Next:** Let's integrate everything into an API! → [API Integration & Code](05_API_Integration_Code.md)
