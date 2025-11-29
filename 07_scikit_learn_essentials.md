# Scikit-Learn Essentials: The Machine Learning Toolbox

## Table of Contents
1.  [The Scikit-Learn Design Philosophy](#1-the-scikit-learn-design-philosophy)
2.  [Data Representation and Preprocessing](#2-data-representation-and-preprocessing)
3.  [Feature Engineering](#3-feature-engineering)
4.  [Model Selection and Hyperparameter Tuning](#4-model-selection-and-hyperparameter-tuning)
5.  [Supervised Learning Algorithms](#5-supervised-learning-algorithms)
6.  [Unsupervised Learning Algorithms](#6-unsupervised-learning-algorithms)
7.  [Model Evaluation Metrics](#7-model-evaluation-metrics)
8.  [Pipelines and Composite Estimators](#8-pipelines-and-composite-estimators)

---

## 1. The Scikit-Learn Design Philosophy

Scikit-Learn is famous for its clean, uniform API.
*   **Estimators**: Any object that can learn from data. All have a `fit()` method.
*   **Transformers**: Estimators that can transform data (e.g., scaling). Have `transform()` and `fit_transform()`.
*   **Predictors**: Estimators that can make predictions. Have `predict()`.

---

## 2. Data Representation and Preprocessing

Machine learning models generally require:
1.  **Numerical Data**: No strings (mostly).
2.  **No Missing Values**: No `NaN`s.
3.  **Scaled Data**: Features on similar scales (often).

### Scaling and Normalization
```python
from sklearn.preprocessing import StandardScaler, MinMaxScaler, RobustScaler

# StandardScaler: Mean=0, Variance=1 (Good for SVM, Neural Nets)
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

# MinMaxScaler: Scales to [0, 1] (Good for Image data)
# RobustScaler: Robust to outliers (Uses median/IQR)
```

### Encoding Categorical Data
```python
from sklearn.preprocessing import OneHotEncoder, LabelEncoder

# OneHotEncoder: Creates binary columns for each category (Good for nominal data)
enc = OneHotEncoder(sparse=False)
X_cat = enc.fit_transform(df[['city']])

# LabelEncoder: Converts to integers (0, 1, 2) (Good for target variable y)
le = LabelEncoder()
y_enc = le.fit_transform(y)
```

---

## 3. Feature Engineering

Creating new features to improve model performance.

### Polynomial Features
Capturing non-linear relationships.
```python
from sklearn.preprocessing import PolynomialFeatures

poly = PolynomialFeatures(degree=2)
X_poly = poly.fit_transform(X) # Adds interaction terms like x1*x2, x1^2
```

### Text Features (Bag of Words)
```python
from sklearn.feature_extraction.text import CountVectorizer, TfidfVectorizer

corpus = ["This is the first document.", "This document is the second document."]
vectorizer = CountVectorizer()
X = vectorizer.fit_transform(corpus)
print(vectorizer.get_feature_names_out())
```

---

## 4. Model Selection and Hyperparameter Tuning

### Cross-Validation
Evaluating model performance on different subsets of data to prevent overfitting.

```python
from sklearn.model_selection import cross_val_score

scores = cross_val_score(model, X, y, cv=5) # 5-fold CV
print(f"Mean Accuracy: {scores.mean()}")
```

### Grid Search
Exhaustive search over specified parameter values.

```python
from sklearn.model_selection import GridSearchCV

param_grid = {'n_estimators': [10, 50, 100], 'max_depth': [None, 10, 20]}
grid_search = GridSearchCV(RandomForestClassifier(), param_grid, cv=5)
grid_search.fit(X_train, y_train)

print(grid_search.best_params_)
```

---

## 5. Supervised Learning Algorithms

### Linear Models
*   **Linear Regression**: Minimizes Residual Sum of Squares.
*   **Ridge/Lasso**: Regularized linear regression (prevents overfitting).
*   **Logistic Regression**: For classification (despite the name).

### Tree-Based Models
*   **Decision Trees**: Simple, interpretable, prone to overfitting.
*   **Random Forests**: Bagging ensemble of trees. Robust and powerful.
*   **Gradient Boosting (GBM)**: Boosting ensemble. Often state-of-the-art for tabular data.

### Support Vector Machines (SVM)
Effective in high-dimensional spaces. Uses kernels to find non-linear boundaries.

---

## 6. Unsupervised Learning Algorithms

### Clustering
*   **K-Means**: Partitions data into K clusters. Assumes spherical clusters.
*   **DBSCAN**: Density-based. Can find arbitrary shapes and outliers.

### Dimensionality Reduction
*   **PCA (Principal Component Analysis)**: Projects data onto orthogonal axes of maximum variance.
*   **t-SNE / UMAP**: Manifold learning for visualization.

---

## 7. Model Evaluation Metrics

### Classification Metrics
```python
from sklearn.metrics import classification_report, roc_auc_score

print(classification_report(y_test, y_pred))
# Precision: TP / (TP + FP) (How many selected items are relevant?)
# Recall: TP / (TP + FN) (How many relevant items are selected?)
# F1-Score: Harmonic mean of Precision and Recall
```

### Regression Metrics
*   **MAE (Mean Absolute Error)**: Average magnitude of errors.
*   **MSE (Mean Squared Error)**: Penalizes large errors more.
*   **R2 Score**: Proportion of variance explained by the model.

---

## 8. Pipelines and Composite Estimators

Pipelines chain preprocessing and modeling steps to prevent data leakage (e.g., scaling using test data statistics).

```python
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer

pipeline = Pipeline([
    ('imputer', SimpleImputer(strategy='median')), # Fill missing values
    ('scaler', StandardScaler()),                  # Scale features
    ('clf', RandomForestClassifier())              # Train model
])

pipeline.fit(X_train, y_train)
pipeline.predict(X_test)
```
