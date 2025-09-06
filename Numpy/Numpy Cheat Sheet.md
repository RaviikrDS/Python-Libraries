---

# 📌 NumPy Cheat Sheet for Data Science

---

## 🔹 1. Basics

```python
import numpy as np
```

* **Installation:** `pip install numpy`
* Foundation of **pandas, scikit-learn, TensorFlow, PyTorch**.

---

## 🔹 2. Creating Arrays

```python
np.array([1, 2, 3])                # From list
np.arange(0, 10, 2)                 # Range array [0,2,4,6,8]
np.linspace(0, 1, 5)                # 5 equally spaced values from 0 to 1
np.zeros((2,3))                     # 2x3 zero matrix
np.ones((3,2))                      # 3x2 ones matrix
np.eye(3)                           # Identity matrix
np.full((2,2), 7)                   # Fill matrix with 7
```

⚡ **Use-case:** dataset initialization, placeholder arrays.

---

## 🔹 3. Array Attributes

```python
arr.shape     # Dimensions
arr.ndim      # Number of dimensions
arr.size      # Total elements
arr.dtype     # Data type
```

⚠️ **Remember:** NumPy defaults to `float64` if type not specified.

---

## 🔹 4. Indexing & Slicing

```python
arr = np.arange(10)
arr[2:6]        # Slice
arr[-1]         # Last element
arr[::2]        # Step slice
arr2d = np.array([[1,2,3],[4,5,6]])
arr2d[1,2]      # Single element (6)
arr2d[:,1]      # Column (array([2,5]))
```

⚡ **Use-case:** feature selection, filtering.

---

## 🔹 5. Boolean Indexing

```python
arr = np.array([1,2,3,4,5,6])
arr[arr % 2 == 0]      # array([2,4,6])
```

⚡ **Use-case:** filtering outliers, condition-based feature extraction.

---

## 🔹 6. Data Types & Conversion

```python
arr = np.array([1,2,3], dtype='float32')
arr.astype(int)         # Type casting
```

⚠️ **Remember:** Converting from float → int truncates values.

---

## 🔹 7. Broadcasting

```python
a = np.arange(3)        # [0,1,2]
b = np.ones((3,3))      
a + b                   # Adds row-wise
```

⚡ **Use-case:** applying operations across rows/columns without loops.

---

## 🔹 8. Reshaping & Transpose

```python
arr.reshape(2,3)        # Change shape
arr.flatten()           # Copy to 1D
arr.ravel()             # View (faster)
arr.T                   # Transpose
```

⚠️ **Remember:** `flatten()` = copy, `ravel()` = view.

---

## 🔹 9. Aggregation Functions

```python
arr.sum()                # Sum of elements
arr.mean(axis=0)         # Column mean
arr.std()                # Standard deviation
np.median(arr)           # Median
np.percentile(arr, 50)   # Percentile
```

⚡ **Use-case:** descriptive statistics, normalization.

---

## 🔹 10. Random Numbers

```python
np.random.seed(42)            # Reproducibility
np.random.randint(1,10,5)     # Random integers
np.random.rand(3,2)           # Uniform [0,1)
np.random.randn(2,2)          # Normal distribution
```

⚡ **Use-case:** ML weight initialization, simulations, sampling.
⚠️ **Remember:** Seed ensures reproducibility.

---

## 🔹 11. Linear Algebra

```python
A = np.array([[1,2],[3,4]])
B = np.array([[5,6],[7,8]])
A @ B                      # Matrix multiplication
np.linalg.inv(A)           # Inverse
np.linalg.det(A)           # Determinant
np.linalg.eig(A)           # Eigenvalues, eigenvectors
```

⚡ **Use-case:** PCA, regression, transformations.

---

## 🔹 12. Stacking & Splitting

```python
a = np.array([1,2,3])
b = np.array([4,5,6])
np.vstack([a,b])          # Vertical stack
np.hstack([a,b])          # Horizontal stack
np.split(a, 3)            # Split into 3 parts
```

---

## 🔹 13. Useful Functions

```python
np.unique(arr)                 # Unique values
np.sort(arr)                   # Sort
np.concatenate([a,b])          # Concatenate arrays
np.where(arr > 2)              # Indices of condition
np.isin(arr, [2,3])            # Boolean check
```

---

## 🔹 14. Saving & Loading

```python
np.save('data.npy', arr)       # Save binary
arr2 = np.load('data.npy')     # Load binary
np.savetxt('data.csv', arr)    # Save text
arr3 = np.loadtxt('data.csv')  # Load text
```

⚡ **Use-case:** dataset storage, checkpointing models.

---

## 🔹 15. Copy vs View

```python
a = np.arange(5)
b = a            # View (linked)
c = a.copy()     # Independent copy
```

⚠️ **Remember:** modifying `b` also modifies `a`, but not `c`.

---

## 🔹 16. Performance Tips

* Prefer **vectorized operations** over loops.
* Use `np.ravel()` for fast flattening (view).
* Use `np.random.seed()` for reproducibility.
* Use `astype()` for memory optimization (`float32` vs `float64`).

---

# ✅ NumPy Use-Cases in Data Science

* **Data Preprocessing:** normalization, missing value handling.
* **Feature Engineering:** transformation, polynomial features.
* **ML Models:** PCA, regression, neural net weight initialization.
* **Statistics:** hypothesis testing, random sampling.
* **Matrix Operations:** covariance, correlation.

---
