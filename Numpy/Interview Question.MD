# NumPy Common Interview Questions with Solutions 💡

## 1. Difference between `ravel()`, `flatten()`, and `reshape(-1)`?

**Answer:**

* `ravel()` → Returns a **view** (no copy if possible).
* `flatten()` → Always returns a **copy**.
* `reshape(-1)` → Reshapes array into 1D; **may return view or copy** depending on memory.

```python
arr = np.array([[1,2],[3,4]])
arr.ravel()     # view → [1,2,3,4]
arr.flatten()   # copy → [1,2,3,4]
arr.reshape(-1) # flexible reshape → [1,2,3,4]
```

✅ **Interview tip**: Use `ravel()` for efficiency, `flatten()` only when you must ensure a copy.

---

## 2. How is NumPy faster than Python lists?

**Answer:**

* NumPy uses **contiguous memory blocks (C-implementation)**.
* Operations are **vectorized**, avoiding Python loops.
* Exploits **SIMD (Single Instruction Multiple Data)** and **BLAS/LAPACK** libraries.

```python
import numpy as np, time

arr = np.arange(10**6)
lst = list(range(10**6))

# NumPy
t1 = time.time(); arr_sum = np.sum(arr); print(time.time()-t1)

# List
t2 = time.time(); lst_sum = sum(lst); print(time.time()-t2)
```

✅ **Interview tip**: Highlight **cache locality + vectorization**.

---

## 3. What is broadcasting? Give an example.

**Answer:**
Broadcasting allows operations on arrays with different shapes by **automatically expanding dimensions**.

```python
a = np.array([1,2,3])
b = np.array([[10],[20],[30]])
a + b
# [[11,12,13],
#  [21,22,23],
#  [31,32,33]]
```

✅ **Use case**: Adding bias term to each row in ML models.

---

## 4. What’s the difference between `np.dot()` and `np.matmul()`?

**Answer:**

* `np.dot` → Works for both 1D, 2D, nD but **flattens if 1D**.
* `np.matmul` (`@`) → Strict matrix multiplication, respects dimensions.

```python
a = np.array([1,2,3])
b = np.array([4,5,6])
np.dot(a, b)     # 32 (inner product)
np.matmul(a, b)  # ERROR (must be 2D or broadcastable)
```

✅ **Interview tip**: Use `@` operator for clean matrix multiplication.

---

## 5. How do you find unique rows in a 2D NumPy array?

```python
arr = np.array([[1,2],[1,2],[3,4]])
unique_rows = np.unique(arr, axis=0)
print(unique_rows)   # [[1,2],[3,4]]
```

---

## 6. How do you handle missing values (`NaN`) in NumPy?

```python
arr = np.array([1, 2, np.nan, 4])
np.isnan(arr)              # [False, False, True, False]
arr[~np.isnan(arr)]        # [1, 2, 4]
np.nanmean(arr)            # 2.33
```

✅ **Use case**: Preprocessing datasets with missing values.

---

## 7. Difference between `view()` and `copy()`?

**Answer:**

* `view()` → Shares same memory → changes affect original.
* `copy()` → Independent memory → changes do not affect original.

```python
a = np.array([1,2,3])
b = a.view()
c = a.copy()
a[0] = 100
print(b)  # [100,2,3]
print(c)  # [1,2,3]
```

---

## 8. How to generate a reproducible random sequence?

```python
np.random.seed(42)
print(np.random.randint(0,10,5))
```

✅ **Interview tip**: Always mention **reproducibility in ML experiments**.

---

## 9. How to compute eigenvalues and eigenvectors?

```python
A = np.array([[1,2],[2,3]])
vals, vecs = np.linalg.eig(A)
print(vals)   # Eigenvalues
print(vecs)   # Eigenvectors
```

✅ **Use case**: PCA, dimensionality reduction.

---

## 10. How do you normalize an array?

```python
arr = np.array([10, 20, 30])
normalized = (arr - arr.min()) / (arr.max() - arr.min())
# [0.0, 0.5, 1.0]
```

✅ **Use case**: Scaling features before ML training.

---

## 11. What is memory layout: `C` vs `F` order?

**Answer:**

* `C` → Row-major (default in Python).
* `F` → Column-major (Fortran-style).

```python
arr = np.array([[1,2,3],[4,5,6]], order='F')
print(arr.flags['F_CONTIGUOUS'])  # True
```

✅ **Interview tip**: Mention efficiency in **linear algebra & deep learning frameworks**.

---

## 12. How to compute cosine similarity between vectors using NumPy?

```python
a = np.array([1,2,3])
b = np.array([4,5,6])
cos_sim = np.dot(a,b) / (np.linalg.norm(a)*np.linalg.norm(b))
```

✅ **Use case**: Recommendation systems, NLP embeddings.

---

## 13. How to shuffle rows of a 2D array?

```python
arr = np.arange(9).reshape(3,3)
np.random.shuffle(arr)
```

✅ **Use case**: Randomizing dataset rows before training.

---

## 14. How do you compute correlation between two arrays?

```python
x = np.array([1,2,3,4,5])
y = np.array([5,4,6,7,8])
np.corrcoef(x, y)[0,1]   # 0.832
```

✅ **Use case**: Feature correlation analysis.

---

## 15. Given a large array, how do you compute the top-k elements efficiently?

```python
arr = np.array([10,50,30,60,40])
k = 3
topk = np.partition(arr, -k)[-k:]   # [40,50,60]
```

✅ **Use case**: Top feature selection, ranking problems.

---

# 🚀 Quick Recap:

* ✅ Always explain **why** you use a NumPy function (use case).
* ✅ Expect performance-related Qs (broadcasting, vectorization, memory).
* ✅ Matrix ops (dot, eig, SVD) are **must-know** for DS interviews.

---

