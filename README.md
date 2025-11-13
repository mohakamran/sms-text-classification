# SMS Spam Classifier

This project implements a **machine learning model** to classify SMS messages as either **"ham" (normal message)** or **"spam" (unwanted/advertisement message)**.  

The model is built using **Python**, **scikit-learn**, and **Logistic Regression**, trained on datasets provided by **freeCodeCamp**.

---

## Features

- Predict whether a message is spam or ham  
- Clean and preprocess text messages before classification  
- TF-IDF vectorization to convert text into numeric features  
- Simple `predict_message()` function to classify any SMS  

---

## Dataset

- **Training data:** `train-data.tsv`  
- **Testing data:** `valid-data.tsv`  
- Provided by [freeCodeCamp](https://cdn.freecodecamp.org/project-data/sms/)  

Each row contains:

| Column | Description |
|--------|-------------|
| `label` | `ham` or `spam` |
| `message` | SMS message content |

---

## How to Run

You have two options to run this notebook:

### **Option 1 — Google Colab**
1. Open [Google Colab](https://colab.research.google.com/)  
2. Upload the notebook `fcc_sms_spam_classifier.ipynb`  
3. Run all cells sequentially  

### **Option 2 — Locally**
1. Make sure Python 3.x is installed  
2. Install required libraries:  
   ```bash
   pip install pandas numpy scikit-learn matplotlib
