# Iris Ensemble Learning Analysis

This project explores and compares multiple machine learning classification algorithms using the Iris dataset.

The objective is to evaluate model performance using various metrics and visualization techniques while experimenting with ensemble learning through Voting Classifiers.

---

## Features

- Data preprocessing
- Label encoding
- 10-Fold Cross Validation
- Confusion Matrix
- Classification Report
- Decision Boundary Visualization
- Hard Voting Classifier
- Soft Voting Classifier
- Weighted Voting Optimization
- Model Performance Comparison

---

## Models Used

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree Classifier
- Support Vector Machine (SVM)

---

## Evaluation Metrics

Each model is evaluated using:

- Accuracy Score
- Cross Validation Accuracy
- Confusion Matrix
- Precision
- Recall
- F1-Score

---

## Ensemble Learning

The project implements:

### Hard Voting

The final prediction is determined by majority voting among classifiers.

### Soft Voting

The final prediction is determined using the average predicted probabilities from all classifiers.

### Weighted Soft Voting

Different weights are assigned to classifiers to determine the best-performing ensemble.

Example:

```python
VotingClassifier(
    estimators=estimators,
    voting='soft',
    weights=[2, 3, 1, 3]
)
```

---

## Decision Boundary Visualization

Decision boundaries are generated using:

- Sepal Length
- Sepal Width

This helps visualize how different classifiers separate the three Iris species.

---

## Results

The project compares:

- Individual classifier performance
- Ensemble performance
- Optimal voting weights

and identifies the best-performing model based on cross-validation accuracy.

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn

---

## Project Structure

```
iris-ensemble-learning-analysis/
│
├── Iris.csv
├── model_comparison.ipynb
├── README.md
```

---

## Future Improvements

- Random Forest Classifier
- Gradient Boosting
- XGBoost
- Hyperparameter Tuning using GridSearchCV
- Feature Selection
- Additional Visualizations

---

## Dataset

The project uses the famous Iris dataset containing three flower species:

- Iris Setosa
- Iris Versicolor
- Iris Virginica

with measurements of:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

---

## Author

Uday Gupta
