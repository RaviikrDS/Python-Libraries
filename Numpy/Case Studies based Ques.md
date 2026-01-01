
# NumPy Case Study Round (Applied DS/ML Problems)

## 1. **Feature Scaling (Min-Max Normalization & Standardization)**

**Problem:** You’re given a dataset with features on different scales. Normalize them.

```python
import numpy as np

X = np.array([[10, 2000],
              [20, 3000],
              [30, 4000]])

# Min-Max Normalization (0–1)
X_min = X.min(axis=0)
X_max = X.max(axis=0)
X_norm = (X - X_min) / (X_max - X_min)

# Standardization (mean=0, std=1)
X_mean = X.mean(axis=0)
X_std = X.std(axis=0)
X_stdzd = (X - X_mean) / X_std
```

✅ **Use case**: Normalization before training ML models (e.g., logistic regression, neural nets).

---

## 2. **Train/Test Split using NumPy only**

**Problem:** Split a dataset into train/test sets (80–20 split).

```python
np.random.seed(42)
X = np.arange(100).reshape(50,2)   # 50 samples, 2 features
y = np.arange(50)                  # labels

# Shuffle indices
indices = np.arange(X.shape[0])
np.random.shuffle(indices)

split = int(0.8 * len(indices))
train_idx, test_idx = indices[:split], indices[split:]

X_train, X_test = X[train_idx], X[test_idx]
y_train, y_test = y[train_idx], y[test_idx]
```

✅ **Use case**: Implementing ML pipeline splits without sklearn.

---

## 3. **Cosine Similarity Matrix for Recommendations**

**Problem:** Compute pairwise cosine similarity for user embeddings.

```python
X = np.array([[1,2,3],
              [4,5,6],
              [7,8,9]])

# Normalize rows
norms = np.linalg.norm(X, axis=1, keepdims=True)
X_norm = X / norms

# Cosine similarity = dot product of normalized vectors
cos_sim_matrix = X_norm @ X_norm.T
```

✅ **Use case**: Recommendation systems, NLP embeddings similarity.

---

## 4. **PCA from Scratch using NumPy**

**Problem:** Reduce dimensions using PCA.

```python
X = np.array([[2.5, 2.4],
              [0.5, 0.7],
              [2.2, 2.9],
              [1.9, 2.2],
              [3.1, 3.0]])

# Step 1: Standardize
X_mean = X - X.mean(axis=0)

# Step 2: Covariance matrix
cov_matrix = np.cov(X_mean.T)

# Step 3: Eigen decomposition
eig_vals, eig_vecs = np.linalg.eig(cov_matrix)

# Step 4: Sort by importance
idx = eig_vals.argsort()[::-1]
eig_vecs = eig_vecs[:, idx]

# Step 5: Project onto top k components
k = 1
X_pca = X_mean @ eig_vecs[:, :k]
```

✅ **Use case**: Dimensionality reduction, noise filtering.

---

## 5. **Logistic Regression using NumPy (Single Step)**

**Problem:** Implement a forward pass for logistic regression.

```python
# Features and weights
X = np.array([[1, 2], [2, 3], [3, 4]])
y = np.array([0, 1, 1])
w = np.array([0.1, 0.2])
b = -0.3

# Sigmoid
def sigmoid(z):
    return 1 / (1 + np.exp(-z))

# Forward pass
z = X @ w + b
y_pred = sigmoid(z)
```

✅ **Use case**: Understanding ML algorithms without sklearn.

---

## 6. **K-Means Clustering (1 Iteration)**

**Problem:** Cluster data into `k=2` using NumPy.

```python
X = np.array([[1,2],[1,4],[1,0],
              [10,2],[10,4],[10,0]])

# Step 1: Initialize centroids
centroids = np.array([[1,2],[10,2]])

# Step 2: Assign clusters (Euclidean distance)
distances = np.linalg.norm(X[:, np.newaxis] - centroids, axis=2)
labels = np.argmin(distances, axis=1)

# Step 3: Update centroids
new_centroids = np.array([X[labels==k].mean(axis=0) for k in range(2)])
```

✅ **Use case**: Unsupervised clustering from scratch.

---

## 7. **Linear Regression (Closed-Form Solution)**

**Problem:** Fit regression line using normal equation.

```python
X = np.array([[1,1],
              [1,2],
              [1,3],
              [1,4]])   # Add bias column
y = np.array([6,5,7,10])

# Normal equation: (XᵀX)^(-1)Xᵀy
theta = np.linalg.inv(X.T @ X) @ X.T @ y
```

✅ **Use case**: Analytical regression solution without gradient descent.

---

# 🚀 Interview-Ready Insights

* Interviewers want to see you **reproduce sklearn functionality with NumPy**.
* Key areas:

  * Feature scaling
  * Train/test split
  * Similarity metrics
  * PCA
  * Regression (linear/logistic)
  * Clustering

---

