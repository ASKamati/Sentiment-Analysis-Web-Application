# Sentiment Analysis Web Application

This project is a simple sentiment analysis web application built using Python, Flask, and Machine Learning. It predicts whether the given input text is positive or negative.

## Technologies Used

- Python
- Flask
- Pandas
- Scikit-learn
- HTML
- TF-IDF Vectorizer
- Logistic Regression

## Project Description

The project takes text input from the user through a web page and predicts the sentiment of the text. The machine learning model is trained on a dataset containing text reviews and labels. The labels are classified as positive or negative.

The text is preprocessed by:
- converting to lowercase
- removing URLs
- removing numbers
- removing punctuation
- removing extra spaces

After preprocessing, the text is converted into numerical features using TF-IDF. Then Logistic Regression is used to classify the sentiment.

## Project Structure

```text
sentiment-analysis-project/
│
├── app.py
├── train_model.py
├── sentiment_dataset.csv
├── sentiment_model.pkl
├── requirements.txt
└── templates/
    └── index.html
