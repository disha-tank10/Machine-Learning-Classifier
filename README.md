# Project 04: First Machine Learning Classifier

## 1. Introduction

The objective of this project is to build a Machine Learning classification model using Python and Scikit-Learn.

I used the Titanic dataset to predict whether passengers survived or did not survive based on their passenger class, gender, age and fare.

## 2. Dataset Preparation

I used the Titanic dataset from Seaborn.

The selected columns were:
- Survived
- Pclass
- Sex
- Age
- Fare

I removed rows containing missing values and converted gender into numerical values (female = 1, male = 0).

## 3. Model Development

I separated the dataset into features (X) and target (y).

I divided the dataset into 80% training data and 20% testing data using train_test_split.

I trained a Decision Tree Classifier using:
- max_depth = 4
- random_state = 42

## 4. Model Evaluation

Baseline Accuracy: [Your result]

Decision Tree Accuracy: [Your result]

Mean Squared Error: [Your result]

I evaluated the model using accuracy and a confusion matrix to understand correct and incorrect predictions.

## 5. Overfitting Analysis

I tested different tree depths from 1 to 12 and plotted training and testing accuracy.

The graph helped me understand how increasing tree depth affects model performance and how overfitting can occur.

## 6. Feature Importance

The feature importance analysis showed which input variables contributed most to the model's predictions.

The most important feature was: [Your actual result].

## 7. Limitations

The model has some limitations:

- Rows with missing values were removed, which reduces the dataset size.
- The Titanic dataset is relatively small.
- The model may overfit when tree depth is too high.
- The model cannot guarantee accurate predictions for passengers outside this dataset.

## 8. Conclusion

Through this project, I learned how to prepare data, split datasets, train a Decision Tree Classifier, make predictions and evaluate model performance.

I also learned about baseline accuracy, confusion matrices, feature importance and overfitting.

This project helped me understand the basic machine learning workflow using Python and Scikit-Learn.
