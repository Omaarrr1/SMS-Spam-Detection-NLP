# 📩 SMS Spam Detection using Machine Learning & Deep Learning

This project is an end-to-end Natural Language Processing (NLP) system that classifies SMS messages as **Spam** or **Ham (Not Spam)** using both classical Machine Learning and Deep Learning approaches.

---

## 📊 Dataset

- Source: UCI / Kaggle SMS Spam Collection Dataset  
- ~5,500 labeled SMS messages  
- Classes:
  - Ham (legitimate messages)
  - Spam (unwanted messages)

---

## 🎯 Problem Statement

Build a binary classification model that can accurately detect spam messages from raw SMS text.

---

## 🧠 Approaches Used

### 1. Classical Machine Learning
- Naive Bayes (Baseline)
- Logistic Regression
- Linear SVM

**Feature Engineering:**
- TF-IDF Vectorization
- Text preprocessing (stopwords removal, lemmatization)

---

### 2. Deep Learning
- Embedding + Dense Neural Network
- LSTM (Sequence Model)

---

## ⚙️ Workflow

1. Data Cleaning & EDA
2. Text Preprocessing (spaCy)
3. Feature Extraction (TF-IDF / Tokenization)
4. Model Training
5. Model Evaluation
6. Comparison of all models

---

## 📈 Results Summary

| Model | Type | Performance |
|------|------|-------------|
| Naive Bayes | ML | Strong baseline |
| Logistic Regression | ML | High accuracy |
| SVM | ML | Best classical model |
| Dense NN | DL | Good |
| LSTM | DL | Sequence-aware |

---

## 📌 Key Insights

- Logistic Regression + SVM performed extremely well on TF-IDF features
- LSTM captures sequence patterns but does not drastically outperform classical models on this dataset
- Spam messages are generally longer and contain more urgency-related words

---

## 🛠️ Tech Stack

- Python
- Pandas, NumPy
- Scikit-learn
- spaCy
- TensorFlow / Keras
- Matplotlib, Seaborn

---

## 🚀 How to Run

```bash
git clone https://github.com/your-username/SMS-Spam-Detection-NLP.git
cd SMS-Spam-Detection-NLP
pip install -r requirements.txts