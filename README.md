# 🚀 NLP Text Classification System (Topic + Sentiment)

<p align="center">
  <b>Machine Learning • NLP • Text Classification</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Scikit--Learn-orange?style=flat-square">
  <img src="https://img.shields.io/badge/Dataset-AG_News-green?style=flat-square">
  <img src="https://img.shields.io/badge/Dataset-IMDB-blue?style=flat-square">
  <img src="https://img.shields.io/badge/Model-SVM-red?style=flat-square">
</p>

---

## 📌 Overview

This project builds a **Natural Language Processing (NLP) pipeline** for:

### ✨ Tasks Implemented

* 📰 **Topic Classification** (AG News)
* 😊 **Sentiment Analysis** (IMDB Reviews)

> ⚡ Uses **classical Machine Learning (TF-IDF + SVM)** for fast and strong baseline performance

---

## ⚙️ Installation

```bash id="inst1"
pip install scikit-learn pandas numpy nltk
```

---

## 📂 Dataset

### 📰 AG News (Topic Classification)

* Classes:

  * World
  * Sports
  * Business
  * Technology

```bash id="data1"
Download from:
https://github.com/mhjabreel/CharCnn_Keras
```

---

### 🎬 IMDB Reviews (Sentiment Analysis)

* Classes:

  * Positive
  * Negative

```bash id="data2"
Download from:
https://ai.stanford.edu/~amaas/data/sentiment/
```

---

## 🧠 Pipeline

### 1️⃣ Data Loading

```python id="load1"
pd.read_csv(...)
```

✔ Load AG News & IMDB datasets
✔ Convert labels to numeric

---

### 2️⃣ Text Preprocessing

```python id="clean1"
def clean_text(text):
```

✔ Lowercase
✔ Remove special characters
✔ Normalize text

---

### 3️⃣ Feature Extraction (TF-IDF)

```python id="tfidf1"
TfidfVectorizer(max_features=5000, ngram_range=(1,2))
```

✔ Unigram + Bigram
✔ Convert text → numerical vectors

---

### 4️⃣ Model (Linear SVM)

```python id="svm1"
LinearSVC()
```

✔ Fast & effective for text data
✔ Works well with sparse features

---

## 🏋️ Training

### Topic Classification

* Model: Linear SVM
* Features: TF-IDF (5000)

### Sentiment Analysis

* Model: Linear SVM
* Features: TF-IDF (5000)

---

## 📊 Evaluation

```python id="eval1"
classification_report(...)
```

### Metrics:

* Accuracy
* Precision
* Recall
* F1-score

✔ Evaluate separately for:

* Topic classification
* Sentiment analysis

---

## 🎯 Inference

```python id="infer1"
predict("Tesla stock rises and investors are very happy")
```

### Output Example:

```
Topic: business
Sentiment: positive
```

✔ Dual prediction:

* Topic (news category)
* Sentiment (emotion)

---

## ▶️ How to Run

### ✅ Google Colab / Local

1. Run script
2. Download datasets automatically
3. Train models
4. Test with custom text

Done ✅

---

## 📁 Project Structure

```id="struct1"
📦 nlp-text-classification
 ┣ 📜 nlp_pipeline.py     # MAIN FILE
 ┣ 📜 ag_train.csv
 ┣ 📜 ag_test.csv
 ┣ 📂 aclImdb/            # IMDB dataset
 ┗ 📜 README.md
```

---

## 🚀 Use Cases

* 📰 News categorization
* 😊 Sentiment analysis (reviews, social media)
* 🤖 Chatbot understanding
* 📊 Text analytics systems

---

## 💡 Key Highlights

* ✅ Dual-task NLP system
* ✅ Clean preprocessing pipeline
* ✅ Strong ML baseline (TF-IDF + SVM)
* ✅ Fast training & inference
* ✅ Easy to deploy

---

## 🚀 Future Improvements

* Use Deep Learning (LSTM, BERT)
* Add multilingual support
* Deploy as API (FastAPI)
* Add real-time prediction UI

---

<p align="center">
🔥 Solid NLP foundation project – simple but very powerful baseline
</p>

<p align="center">
⭐ Star this repo if you found it useful!
</p>
