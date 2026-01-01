# NumPy Notes

## 1. Introduction

* **NumPy** (Numerical Python) is the backbone of Python’s data ecosystem.
* Provides:

  * Efficient storage & operations for large, multi-dimensional arrays.
  * Mathematical, statistical, and linear algebra functions.
  * Foundation for **pandas**, **scikit-learn**, **TensorFlow**, and other libraries.

🔑 **Remember**: Always prefer **NumPy vectorized operations** over Python loops for performance.

---

## 2. Installation

```bash
pip install numpy
# In Jupyter Notebook
%pip install numpy
```

---

## 3. Importing NumPy

```python
import numpy as np
```

---

## 4. Creating Arrays

```python
# 1D and 2D arrays
a = np.array([1, 2, 3])
b = np.array([[1, 2, 3], [4, 5, 6]])

# Range of values
c = np.arange(0, 10, 2)     # [0, 2, 4, 6, 8]

# Predefined arrays
d = np.zeros((2, 3))        # 2x3 zeros
e = np.ones((3, 2))         # 3x2 ones
f = np.eye(3)               # Identity matrix
g = np.diag([1, 2, 3])      # Diagonal matrix
```

✅ **Use case**: Initializing data structures, ML weight initialization, placeholders.

⚠️ **Note**: Prefer `np.linspace` when you need evenly spaced floats:

```python
np.linspace(0, 1, 5)  # [0. , 0.25, 0.5 , 0.75, 1. ]
```

---

## 5. Array Data Types (`dtype`)

```python
arr = np.array([1, 2, 3], dtype='float32')
arr.dtype    # float32

arr2 = arr.astype(int)   # Type conversion
```

✅ **Use case**: Control precision (e.g., `float32` in deep learning for memory efficiency).
⚠️ **Note**: Casting can cause **data loss** (e.g., float → int truncates decimals).

---

## 6. Array Attributes

```python
arr = np.array([[1,2,3],[4,5,6]])
arr.shape      # (2, 3)
arr.ndim       # 2
arr.size       # 6
arr.itemsize   # bytes per element
arr.nbytes     # total bytes consumed
```

✅ **Use case**: Memory optimization in production ML pipelines.

---

## 7. Indexing and Slicing

```python
arr = np.arange(10)
arr[2:5]     # [2,3,4]
arr[-1]      # 9
arr[::2]     # [0,2,4,6,8]

arr2d = np.array([[1,2,3],[4,5,6]])
arr2d[1,2]   # 6
arr2d[:,1]   # [2,5]
```

⚠️ **Note**: Slicing **returns a view**, not a copy (changes reflect in original).

✅ **Use case**: Data subsetting in preprocessing.

---

## 8. Boolean Indexing & Masking

```python
arr = np.array([1, 2, 3, 4, 5, 6])
arr[arr % 2 == 0]   # [2,4,6]

# Filtering outliers
data = np.array([10, 12, 15, 100, 14])
data[data < 50]     # [10,12,15,14]
```

✅ **Use case**: Feature filtering, removing outliers, conditional selection.

---

## 9. Vectorized Array Operations

```python
a = np.array([1,2,3])
b = np.array([4,5,6])

a + b      # [5,7,9]
a * b      # [4,10,18]
a ** 2     # [1,4,9]
np.exp(a)  # [2.71, 7.39, 20.08]
```

✅ **Use case**: Feature engineering, normalization, ML transformations.
⚠️ Avoid Python loops → **use vectorization for 10–100x speedup**.

---

## 10. Broadcasting

* NumPy auto-expands shapes for operations:

```python
a = np.arange(3)      # [0,1,2]
b = np.ones((3,3))
a + b
```

✅ **Use case**: Adding bias terms in ML, feature scaling.

⚠️ **Exception**: Broadcasting fails if shapes are not compatible.

---

## 11. Shape Manipulation

```python
arr = np.arange(6)
arr.reshape(2, 3)  # [[0,1,2],[3,4,5]]
arr.flatten()      # copy
arr.ravel()        # view (memory efficient)
arr.T              # Transpose
```

✅ **Use case**: Preparing data for ML models.
⚠️ **Note**: Prefer `ravel()` (view) over `flatten()` (copy) for large datasets.

---

## 12. Aggregations & Statistics

```python
arr = np.array([[1,2,3],[4,5,6]])
arr.sum(axis=0)     # [5,7,9] (col-wise)
arr.mean(axis=1)    # [2.,5.] (row-wise)
np.median(arr)      # 3.5
np.percentile(arr, 50)
```

✅ **Use case**: Feature statistics, normalization, exploratory data analysis.

---

## 13. Random Number Generation

```python
np.random.seed(42)
np.random.randint(1, 10, 5)   # Random ints
np.random.rand(2, 2)          # Uniform [0,1)
np.random.randn(2, 2)         # Normal distribution
```

✅ **Use case**: Train/test split, bootstrapping, initializing weights.

⚠️ **Note**: Always set `seed` for reproducibility.

---

## 14. Copy vs View

```python
a = np.arange(5)
b = a          # View (changes reflect)
c = a.copy()   # Independent copy
```

✅ **Use case**: Prevent accidental data overwrite.
⚠️ **Common bug**: Forgetting `.copy()` when modifying arrays in ML pipelines.

---

## 15. Stacking & Splitting

```python
a = np.array([1,2,3])
b = np.array([4,5,6])
np.vstack((a, b))   # Vertical
np.hstack((a, b))   # Horizontal
np.split(a, 3)      # Split into 3
```

✅ **Use case**: Combining features, splitting datasets for CV.

---

## 16. Linear Algebra (Critical for DS & ML)

```python
A = np.array([[1,2],[3,4]])
B = np.array([[5,6],[7,8]])

np.dot(A, B)          # Matrix multiplication
np.linalg.inv(A)      # Inverse
np.linalg.det(A)      # Determinant
vals, vecs = np.linalg.eig(A)  # Eigen decomposition
```

✅ **Use case**: PCA, regression, dimensionality reduction, transformations.

⚠️ **Note**: Inversion is **numerically unstable**; prefer `np.linalg.solve`.

---

## 17. Useful Functions

```python
arr = np.array([1,2,2,3,4])
np.unique(arr)             # [1,2,3,4]
np.sort(arr)               # [1,2,2,3,4]
np.where(arr > 2)          # indices
```

✅ **Use case**: Data cleaning, encoding, categorical preprocessing.

---

## 18. Saving & Loading

```python
arr = np.arange(5)
np.save("array.npy", arr)
np.load("array.npy")
np.savetxt("array.txt", arr)
np.loadtxt("array.txt")
```

✅ **Use case**: Persisting intermediate results, model weights.

---

## 19. Performance Tips

* ✅ Use **vectorized operations** (`np.sum`, `np.dot`) instead of Python loops.
* ✅ Use **dtype='float32'** for deep learning to save memory.
* ✅ Prefer `ravel()` over `flatten()`.
* ✅ Avoid unnecessary copies (`copy()`) unless required.
* ✅ Use `np.memmap` for working with large datasets on disk.

---

## 20. Resources

* [NumPy Documentation](https://numpy.org/doc/stable/)
* [NumPy Quickstart Tutorial](https://numpy.org/doc/stable/user/quickstart.html)

---

