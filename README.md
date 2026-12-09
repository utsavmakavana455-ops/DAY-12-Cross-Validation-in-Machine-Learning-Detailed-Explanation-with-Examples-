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

4. Why do we use Cross-Validation?
Let's say you are comparing two machine learning models.

You get these results:
Model	Round 1	Round 2	Round 3	Round 4	Round 5
Linear Regression	0.80	0.82	0.78	0.84	0.81
Ridge Regression	0.85	0.86	0.84	0.87	0.86


The average scores are:
- Linear Regression: 0.81
- Ridge Regression: 0.856
Ridge has a higher average score in this example.

This helps us compare models using multiple testing rounds instead of relying on only one split.

Cross-validation is useful for:
- Comparing different models.
- Evaluating model performance.
- Selecting model hyperparameters.
- Detecting unstable performance across different splits.
5. What is K-Fold?
K-Fold is a cross-validation technique.

Here, K represents the number of folds.

For example:
K value	Meaning
cv=3	Divide data into 3 folds
cv=5	Divide data into 5 folds
cv=10	Divide data into 10 folds


Suppose you have 100 records.
- With cv=5, each fold contains approximately 20 records.
- With cv=10, each fold contains approximately 10 records.
In each round, one fold is used for testing and the remaining folds for training.

Which K value should you use?

Usually, 5 or 10 is a good starting point. Higher K values require more model training, so they can take longer.
