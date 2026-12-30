# Spam Message Detector (Text Classification)

## Project Overview
This project uses Machine Learning and Natural Language Processing (NLP) to classify SMS messages as Spam or Ham (Normal).

Two machine learning algorithms, Multinomial Naive Bayes and Logistic Regression, are trained and evaluated using TF-IDF features.

## Dataset Information
- Dataset: sms_messages.csv
- Total Messages: 5,520
- Ham Messages: 4,730
- Spam Messages: 790
- Source: CSV dataset provided with the project starter files.

## Technologies Used
- Python
- Pandas
- Scikit-learn
- Natural Language Processing (NLP)
- TF-IDF Vectorization
- Google Colab

## Project Workflow
1. Load the SMS dataset.
2. Clean text by converting it to lowercase and removing punctuation and numbers.
3. Identify the most common words in Spam and Ham messages.
4. Split the dataset into training and testing sets.
5. Convert text into numerical features using TF-IDF.
6. Train Multinomial Naive Bayes and Logistic Regression models.
7. Evaluate model performance.
8. Test predictions using custom messages.

## Model Performance

| Metric (Spam Class) | Naive Bayes | Logistic Regression |
|---|---:|---:|
| Precision | 0.99 | 0.99 |
| Recall | 0.92 | 0.92 |
| F1-Score | 0.95 | 0.95 |
| Accuracy | 0.99 | 0.99 |

Both models achieved similar performance on the test dataset.

## Incorrect Predictions

Five examples of incorrect predictions:

| Message | Actual | Predicted |
|---|---|---|
| urgent submit the english assignment by pm today or marks will be cut | Spam | Ham |
| reached safely will call later | Spam | Ham |
| what time does home close | Spam | Ham |
| wifi password is on the fridge | Spam | Ham |
| you have reward points expiring today redeem now | Ham | Spam |

These errors may occur because some messages contain words and sentence patterns that resemble the opposite class.

## Custom Message Predictions

Three self-written test messages were evaluated:

| Message | Prediction |
|---|---|
| Congratulations! You won a free gift today | Ham |
| Hey, are we meeting for lunch tomorrow? | Ham |
| URGENT! Claim your free reward now | Spam |

## Why Accuracy Alone Is Misleading

The dataset contains approximately:
- 85.69% Ham messages
- 14.31% Spam messages

Because the dataset is imbalanced, a model could achieve high accuracy by predicting mostly Ham messages while failing to detect spam.

Therefore, Precision, Recall and F1-Score are also important evaluation metrics.

## Conclusion

This project demonstrates how machine learning and NLP techniques can be used to classify SMS messages.

Multinomial Naive Bayes and Logistic Regression both achieved strong performance using TF-IDF features.

The project also demonstrates the importance of evaluating precision, recall and F1-score when working with imbalanced datasets.
