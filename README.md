# Fake News Detection Using Machine Learning

A machine learning-based project that classifies news statements as **Fake** or **Real** using Natural Language Processing (NLP).

## Project Overview

This project explores how machine learning techniques can be used to identify potentially misleading news statements through text classification.

The dataset is preprocessed and transformed into numerical features using TF-IDF vectorization. Two classification algorithms are implemented and evaluated.

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Natural Language Processing (NLP)
- TF-IDF Vectorization
- Logistic Regression
- Multinomial Naive Bayes
- Jupyter Notebook

## Project Workflow

1. Dataset loading and exploration
2. Data cleaning and preprocessing
3. Text normalization
4. TF-IDF feature extraction
5. Model training
6. Model evaluation and comparison

## Machine Learning Models

### 1. Logistic Regression
- Accuracy: 61.62%

### 2. Multinomial Naive Bayes
- Accuracy: 60.39%

Logistic Regression achieved the higher accuracy in this experiment.

## Dataset and Preprocessing

- Original dataset: 10,240 records
- Processed dataset: 8,126 records
- Text preprocessing included lowercasing and removal of unwanted characters.
- TF-IDF was used to convert text into numerical features.

## Project Structure

```text
Fake-News-Detection/
│
├── Fake_News_Detection.ipynb
├── README.md
└── .gitignore
```

## Future Improvements

- Improve model accuracy through hyperparameter tuning.
- Experiment with additional machine learning algorithms.
- Explore advanced NLP techniques.
- Develop a web interface for real-time predictions.

## Author

**Nilesh Pathak**

Electronics & Communication Engineering Undergraduate

Interested in Python Development, Artificial Intelligence and Machine Learning.
