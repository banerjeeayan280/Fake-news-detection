# Fake News Detection using NLP and Machine Learning

## Project Overview

This project uses **Natural Language Processing (NLP)** and **Machine Learning** to classify news articles as **Fake News** or **Real News**.

The model is trained using a dataset containing real and fake news articles and predicts whether user-provided news text is genuine or misleading.

---

## Problem Statement

With the rapid spread of misinformation online, identifying fake news has become a major challenge.

This project builds a machine learning model capable of automatically classifying news articles based on their textual content.

---

## Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* Scikit-learn
* TF-IDF Vectorizer
* Logistic Regression
* Pickle

---

## Project Workflow

1. Load Fake and Real News datasets
2. Assign labels to both datasets
3. Merge and shuffle dataset
4. Clean and prepare text data
5. Split into training and testing data
6. Convert text into numerical vectors using TF-IDF
7. Train Logistic Regression model
8. Evaluate model performance
9. Predict custom news input
10. Save trained model using Pickle

---

## Model Performance

* Algorithm Used: Logistic Regression
* Text Vectorization: TF-IDF Vectorizer
* Accuracy Achieved: ~98%

---

## Sample Prediction

Input:

India wins ICC World Cup after defeating Australia

Output:

REAL NEWS

---

## Files Included

* Fake_News_Detection.ipynb
* Fake.csv
* True.csv
* fake_news_model.pkl
* vectorizer.pkl
* README.md
* requirements.txt

---

## Future Improvements

* Build Streamlit Web Application
* Deploy model online
* Improve text preprocessing
* Try advanced NLP models

---

## Author

Ayan Banerjee
PGDM Business Analytics | XIME Bangalore
