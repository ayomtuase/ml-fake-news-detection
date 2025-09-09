# Fake News Detection Using Machine Learning

This project explores the use of various Python-based machine learning and natural language processing libraries to build a model capable of detecting fake news articles based on their text content.

## Table of Contents

1. [Problem Definition](#problem-definition)
2. [Data](#data)
3. [Evaluation](#evaluation)
4. [Features](#features)
5. [Modelling](#modelling)
6. [Installation](#installation)
7. [Usage](#usage)
8. [Results](#results)
9. [Contributing](#contributing)
10. [License](#license)

## Problem Definition

In this project, we aim to answer the following question:

**Given the text content of a news article, can we predict whether it is real or fake news?**

## Data

The dataset consists of two main files:

- `Fake.csv`: Contains fake news articles
- `True.csv`: Contains real news articles

Each dataset includes the following features:

- Title: The headline of the news article
- Text: The full text content of the article
- Subject: The subject/category of the news
- Date: Publication date of the article

## Evaluation

The model's performance is evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-score

## Features

The key features used for training the model include:

- Text content of the news articles
- Text preprocessing including:
  - Lowercasing
  - Removal of special characters and punctuation
  - Stop words removal
  - Text vectorization using TF-IDF

## Modelling

The project implements and compares the performance of the following machine learning algorithms:

- Logistic Regression
- Decision Tree Classifier
- Random Forest
- Gradient Boosting Classifier

The text data is preprocessed and vectorized before being fed into these models for classification.

## Installation

To get started with this project, ensure you have the following installed:

- Python 3.x
- Jupyter Notebook or any IDE of your choice
- Required Python libraries:
  ```bash
  pip install pandas numpy scikit-learn matplotlib seaborn
  ```

## Usage

1. Clone this repository to your local machine:

```bash
  git clone https://github.com/ayomtuase/ml-fake-news-detection.git
```

2. Navigate to the project directory:

```bash
  cd ml-fake-news-detection
```

3. Run the Jupyter notebook:

```bash
  jupyter notebook start.ipynb
```

4. Run the notebook cells to execute the analysis and model training.

## Results

The project demonstrates the effectiveness of different machine learning models in detecting fake news. The performance metrics for each model are compared to identify the most suitable approach for this classification task.

## Contributing

Contributions are welcome! If you would like to contribute to this project, please follow these steps:

1. Fork the repository.
2. Create a new branch (`git checkout -b feature-branch`).
3. Make your changes and commit them (`git commit -m 'Add new feature'`).
4. Push to the branch (`git push origin feature-branch`).
5. Create a pull request.

## License

This project is licensed under the MIT License
