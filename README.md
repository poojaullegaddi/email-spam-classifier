# 📧 Email Spam Classifier

## 🚀 Project Overview

This project is a **Machine Learning-based Email Spam Classifier** that predicts whether a given message is **Spam** or **Not Spam (Ham)** using Natural Language Processing (NLP) techniques.

---

## 🎯 Objective

The goal of this project is to:

* Detect spam messages automatically
* Learn text preprocessing and feature extraction
* Build a classification model using machine learning

---

## 📂 Dataset

* Dataset used: SMS Spam Collection Dataset
* Source: Kaggle
* Contains labeled messages:

  * **Spam (1)** → Unwanted messages
  * **Ham (0)** → Normal messages

---

## 🧠 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* NLTK (Natural Language Toolkit)
* Scikit-learn

---

## ⚙️ Project Workflow

### 1. Data Loading

* Loaded dataset using Pandas
* Handled encoding issues

### 2. Data Cleaning

* Removed unnecessary columns
* Converted labels (spam → 1, ham → 0)

### 3. Text Preprocessing

* Converted text to lowercase
* Removed special characters
* Removed stopwords

### 4. Feature Engineering

* Used **CountVectorizer (Bag of Words)** to convert text into numerical form

### 5. Model Building

* Used **Naive Bayes (MultinomialNB)** for classification

### 6. Model Evaluation

* Accuracy Score
* Confusion Matrix
* Precision, Recall, F1-score

---

## 📊 Model Performance

* Achieved high accuracy on test data
* Efficient in detecting spam messages

---

## 🧪 Example Prediction

Input:

```
"Congratulations! You won a free ticket"
```

Output:

```
Spam
```

---

## 📁 Project Structure

```
email-spam-classifier/
│
├── email_spam_classifier.ipynb
├── spam.csv
├── README.md
```

---

* Dataset source: Kaggle
* Libraries: Scikit-learn, NLTK, Pandas

---
