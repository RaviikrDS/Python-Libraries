
## 🔹 2. Advanced Pandas Interview Questions

### ❓ Q21: What is MultiIndex in Pandas and how do you use it?

**Answer:**
MultiIndex allows hierarchical indexing (multiple levels of row/column labels).

```python
import pandas as pd
df = pd.DataFrame({
    "Region":["East","East","West","West"],
    "Department":["HR","IT","HR","IT"],
    "Salary":[1000,2000,1500,2500]
})

grouped = df.groupby(["Region","Department"]).sum()
print(grouped)
```

---

### ❓ Q22: How do you reset the index of a DataFrame?

```python
df.reset_index(drop=True, inplace=True)
```

---

### ❓ Q23: How do you optimize memory usage in Pandas?

* Convert object/string columns to **categorical**.
* Downcast numeric columns.

```python
df["Category"] = df["Category"].astype("category")
df["Value"] = pd.to_numeric(df["Value"], downcast="integer")
```

---

### ❓ Q24: What is the difference between `apply()`, `map()`, and `applymap()`?

* `map()` → Works on Series (1D).
* `apply()` → Works on Series or DataFrame along axis.
* `applymap()` → Works element-wise on entire DataFrame.

```python
df["Salary"].map(lambda x: x*2)       # Series
df.apply(lambda x: x.max() - x.min()) # DataFrame row/col
df.applymap(lambda x: len(str(x)))    # Every element
```

---

### ❓ Q25: How to use `query()` for filtering (SQL-style)?

```python
df.query("Salary > 2000 and Department == 'IT'")
```

---

### ❓ Q26: How to create new columns using `assign()`?

```python
df = df.assign(Bonus = df["Salary"] * 0.10)
```

---

### ❓ Q27: How do you combine multiple aggregations in groupby?

```python
df.groupby("Department").agg({"Salary":["mean","max"], "Age":"min"})
```

---

### ❓ Q28: How do you pivot a DataFrame with multiple aggregations?

```python
pd.pivot_table(df, index="Department", values="Salary", aggfunc=["mean","max"])
```

---

### ❓ Q29: How to reshape data using `stack()` and `unstack()`?

```python
stacked = df.stack()
unstacked = stacked.unstack()
```

---

### ❓ Q30: How do you explode a list column into multiple rows?

```python
df = pd.DataFrame({"Name":["A","B"], "Skills":[["Python","SQL"],["Excel"]]})
df.explode("Skills")
```

---

### ❓ Q31: How do you merge more than 2 DataFrames at once?

```python
from functools import reduce
dfs = [df1, df2, df3]
final = reduce(lambda left, right: pd.merge(left, right, on="ID"), dfs)
```

---

### ❓ Q32: How do you join DataFrames like SQL (with conditions)?

```python
df1.merge(df2, how="inner", left_on="ID", right_on="Emp_ID")
```

---

### ❓ Q33: How do you rank values within groups?

```python
df["Rank"] = df.groupby("Department")["Salary"].rank(ascending=False)
```

---

### ❓ Q34: How do you find the n-largest or n-smallest values?

```python
df.nlargest(3, "Salary")
df.nsmallest(2, "Age")
```

---

### ❓ Q35: How do you work with categorical data in Pandas?

```python
df["Department"] = df["Department"].astype("category")
```

---

### ❓ Q36: How do you perform window functions like cumulative sum and expanding?

```python
df["Cumulative"] = df["Sales"].cumsum()
df["Expanding_Mean"] = df["Sales"].expanding().mean()
```

---

### ❓ Q37: How do you merge/join on multiple keys?

```python
df1.merge(df2, on=["ID","Department"], how="inner")
```

---

### ❓ Q38: How do you remove outliers using z-score method?

```python
from scipy import stats
df = df[(abs(stats.zscore(df["Salary"])) < 3)]
```

---

### ❓ Q39: How do you write a DataFrame to Excel with multiple sheets?

```python
with pd.ExcelWriter("output.xlsx") as writer:
    df1.to_excel(writer, sheet_name="Sheet1")
    df2.to_excel(writer, sheet_name="Sheet2")
```

---

### ❓ Q40: How do you integrate Pandas with SQL?

```python
import sqlite3
conn = sqlite3.connect("mydb.db")

# Read from SQL
df = pd.read_sql("SELECT * FROM employees", conn)

# Write to SQL
df.to_sql("employees", conn, if_exists="replace", index=False)
```

---

# ✅ Final Checklist

### Must-Know Topics Before Interview

✔ `loc[]`, `iloc[]`, `ix[]` (deprecated)
✔ Missing values handling (`fillna`, `dropna`)
✔ Duplicates (`drop_duplicates`)
✔ Filtering (`query`, boolean conditions)
✔ GroupBy + Aggregations (`sum`, `mean`, `agg`)
✔ Joins (`merge`, `concat`, `join`)
✔ Reshaping (`pivot`, `melt`, `stack`, `unstack`)
✔ Time-based operations (`rolling`, `expanding`, `resample`)
✔ Outlier detection (`IQR`, `z-score`)
✔ Performance tricks (`astype`, `chunksize`)

---

