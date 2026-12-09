# DAY-12-Cross-Validation-in-Machine-Learning-Detailed-Explanation-with-Examples-

1. Why cross-validation is needed.
2. What training data and testing data mean.
3. What K-Fold Cross-Validation is.
4. How cross_val_score() works.
5. How to use cross-validation with Linear Regression, Ridge and Lasso.
6. How to interpret the results.


   2. What is Train-Test Split?
Before understanding cross-validation, let's understand train-test split.

We divide our dataset into two parts:
- Training data: Used to teach the model.
- Testing data: Used to check how well the model learned.
For example, suppose we have 100 records.

Train-Test Split (80:20)
80% Training
20%
80 records 20 records

Python example:

from sklearn.model_selection import train_test_split
from sklearn.datasets import make_regression

X, y = make_regression(
    n_samples=100,
    n_features=3,
    noise=10,
    random_state=42
)

X_train, X_test, y_train, y_test = train_test_split(
    X, y,
    test_size=0.2,
    random_state=42
)

print(X_train.shape)
print(X_test.shape)


3. What is Cross-Validation?
Cross-validation is a technique used to evaluate a machine learning model by training and testing it on different portions of the dataset multiple times.

Let's understand it with an example.

Suppose you have 100 records.

Instead of splitting them just once, we divide them into 5 equal groups.

This is called 5-Fold Cross-Validation.

5-Fold Cross-Validation
