Perfect 👍 I’ll prepare this as a **README.md style interview prep guide** — with **questions + answers + code snippets** so you can revise quickly before interviews.

Here’s a **well-structured README format for Pandas interview preparation (scenario-based, Accenture style):**

---

# 📘 Pandas Interview Preparation Guide

This document contains the **most frequently asked Pandas interview questions** (including **scenario-based questions**) for companies like **Accenture, Deloitte, TCS, Infosys, etc.**

---

## 🔹 1. Basics

### ❓ Q1: What is Pandas and why do we use it?

**Answer:**
Pandas is a Python library used for **data manipulation and analysis**. It provides two main data structures:

* **Series** → 1D labeled array
* **DataFrame** → 2D labeled tabular structure

---

### ❓ Q2: Difference between `loc[]` and `iloc[]`?

**Answer:**

* `loc[]` → Label-based indexing
* `iloc[]` → Integer-based indexing

```python
import pandas as pd
df = pd.DataFrame({"Name": ["A","B","C"], "Age": [23,25,30]})

print(df.loc[0, "Name"])   # A  (by label)
print(df.iloc[0, 0])       # A  (by position)
```

---

## 🔹 2. Data Cleaning & Transformation

### ❓ Q3: How do you handle missing values in Pandas?

**Answer:**

```python
df = pd.DataFrame({"A":[1,2,None,4], "B":[None,2,3,4]})

# Fill missing with mean
df["A"].fillna(df["A"].mean(), inplace=True)

# Drop rows with NaN
df = df.dropna()
```

---

### ❓ Q4: How do you remove duplicate rows based on a column?

```python
df.drop_duplicates(subset=["ID"], keep="first", inplace=True)
```

---

### ❓ Q5: How do you rename multiple columns at once?

```python
df.rename(columns={"old_col1":"new1", "old_col2":"new2"}, inplace=True)
```

---

## 🔹 3. Data Selection & Filtering

### ❓ Q6: Select rows where column value > 100

```python
result = df[df["Price"] > 100]
```

---

### ❓ Q7: Filter records from the last 30 days using a date column

```python
df["Date"] = pd.to_datetime(df["Date"])
recent = df[df["Date"] >= (pd.Timestamp.today() - pd.Timedelta(days=30))]
```

---

## 🔹 4. Grouping & Aggregation

### ❓ Q8: How to group data and calculate sum/mean?

```python
df.groupby("Department")["Salary"].mean()
```

---

### ❓ Q9: Find the top 3 highest salaries in each department

```python
df.groupby("Department")["Salary"].nlargest(3).reset_index()
```

---

## 🔹 5. Joins & Merging

### ❓ Q10: How do you merge/join two DataFrames?

```python
merged = pd.merge(df1, df2, on="ID", how="inner")   # inner join
left_join = pd.merge(df1, df2, on="ID", how="left") # left join
```

---

## 🔹 6. Reshaping Data

### ❓ Q11: Difference between `pivot` and `melt`?

**Answer:**

* `pivot` → Converts long format to wide format
* `melt` → Converts wide format to long format

```python
df.melt(id_vars=["Name"], var_name="Subject", value_name="Score")
```

---

## 🔹 7. Time Series & Window Functions

### ❓ Q12: How do you calculate rolling averages?

```python
df["Rolling_Avg"] = df["Sales"].rolling(window=3).mean()
```

---

### ❓ Q13: How do you get the difference between current and previous row values?

```python
df["Diff"] = df["Sales"].diff()
```

---

## 🔹 8. Statistics & Analysis

### ❓ Q14: How do you find correlation between columns?

```python
df.corr()
```

---

### ❓ Q15: How to find outliers using IQR method?

```python
q1 = df["Salary"].quantile(0.25)
q3 = df["Salary"].quantile(0.75)
iqr = q3 - q1
outliers = df[(df["Salary"] < (q1 - 1.5*iqr)) | (df["Salary"] > (q3 + 1.5*iqr))]
```

---

## 🔹 9. Performance Optimization

### ❓ Q16: How to read a large CSV efficiently?

```python
chunks = pd.read_csv("bigfile.csv", chunksize=10000)
for chunk in chunks:
    process(chunk)
```

---

## 🔹 10. Scenario-Based (Accenture-Style)

### ❓ Q17: Find employees who earn more than the average salary

```python
avg_salary = df["Salary"].mean()
df[df["Salary"] > avg_salary]
```

---

### ❓ Q18: Count how many employees are in each department

```python
df["Department"].value_counts()
```

---

### ❓ Q19: Replace all negative values in a column with 0

```python
df["Profit"] = df["Profit"].apply(lambda x: max(x,0))
```

---

### ❓ Q20: Sort employees by Salary (descending) and Age (ascending)

```python
df.sort_values(by=["Salary","Age"], ascending=[False,True])
```

---

# ✅ Final Tips for Interviews

* Be ready to **explain what’s happening in each line of code**.
* Interviewers often test **real-world problem solving** (data cleaning, filtering, grouping).
* They also check **efficiency** (e.g., `chunksize`, vectorization with `apply`, avoiding loops).

---

👉 This **README format** is directly usable as your **interview prep notes**.

Would you like me to also prepare this as a **real `README.md` file (downloadable)** so you can keep it in your repo and practice from there?
