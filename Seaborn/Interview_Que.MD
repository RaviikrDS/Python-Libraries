````md
# Seaborn Interview Questions (Data Scientist)

This document covers **commonly asked Seaborn interview questions** for **Data Scientist roles**, including **conceptual, practical, and scenario-based questions**.  
Questions are grouped by difficulty and use cases.

---

## 1. Basic Seaborn Questions

### Q1. What is Seaborn and how is it different from Matplotlib?
**Answer:**
- Seaborn is a **high-level data visualization library** built on top of Matplotlib.
- It provides:
  - Better default aesthetics
  - Built-in themes
  - Tight integration with Pandas DataFrames
- Matplotlib is more **low-level and flexible**, while Seaborn is **statistical and declarative**.

---

### Q2. What are the main types of plots available in Seaborn?
**Answer:**
- Relational plots (`scatterplot`, `lineplot`)
- Categorical plots (`boxplot`, `violinplot`, `barplot`)
- Distribution plots (`histplot`, `kdeplot`)
- Regression plots (`regplot`, `lmplot`)
- Matrix plots (`heatmap`, `clustermap`)
- Multi-plot grids (`FacetGrid`, `PairGrid`)

---

### Q3. What is the difference between `sns.displot()` and `sns.histplot()`?
**Answer:**
- `histplot()` → Axes-level function (single plot)
- `displot()` → Figure-level function (supports faceting)

---

## 2. Intermediate Seaborn Questions

### Q4. What is the difference between figure-level and axes-level functions?
**Answer:**
- **Axes-level**: Plots on a given Matplotlib axis (`scatterplot`, `boxplot`)
- **Figure-level**: Creates its own figure and supports faceting (`relplot`, `catplot`)

---

### Q5. How does Seaborn handle missing values?
**Answer:**
- Automatically ignores missing (`NaN`) values
- No need for explicit filtering in most plots

---

### Q6. What is `hue` parameter used for?
**Answer:**
- Adds a **semantic mapping** (color encoding)
- Used to visualize subgroups within data

Example:
```python
sns.scatterplot(data=df, x="age", y="salary", hue="gender")
````

---

## 3. Statistical Visualization Questions

### Q7. Difference between `boxplot` and `violinplot`?

**Answer:**

* **Boxplot**: Shows quartiles, median, outliers
* **Violinplot**: Shows full data distribution using KDE

---

### Q8. When would you use `barplot` vs `countplot`?

**Answer:**

* `countplot` → Counts observations
* `barplot` → Shows aggregate values (mean by default)

---

### Q9. What estimator does `sns.barplot()` use by default?

**Answer:**

* Mean (`np.mean`)
* Can be changed using `estimator` parameter

---

## 4. Scenario-Based Interview Questions

### Q10. Scenario: You have a dataset with customer age, income, and churn status.

How would you visualize the relationship between income and churn?

**Answer:**

* Use `boxplot` or `violinplot` with churn as categorical variable

```python
sns.boxplot(x="churn", y="income", data=df)
```

---

### Q11. Scenario: You want to compare distributions of a feature across multiple categories.

What plot would you choose and why?

**Answer:**

* **Violinplot** → shows full distribution
* **Boxplot** → summary statistics comparison

---

### Q12. Scenario: You are exploring correlations between 10 numerical features.

What Seaborn plot is most suitable?

**Answer:**

* `heatmap` with correlation matrix

```python
sns.heatmap(df.corr(), annot=True, cmap="coolwarm")
```

---

### Q13. Scenario: Your scatterplot is too crowded due to large data.

How would you improve visualization?

**Answer:**

* Reduce opacity (`alpha`)
* Use `hue` carefully
* Aggregate using `hexbin` (via Matplotlib)
* Sample the dataset

---

## 5. Advanced Seaborn Questions

### Q14. What is `FacetGrid` and when would you use it?

**Answer:**

* Used for **multi-panel visualizations**
* Helps compare subsets of data across categories

---

### Q15. Difference between `lmplot` and `regplot`?

**Answer:**

* `regplot` → Axes-level
* `lmplot` → Figure-level with faceting support

---

### Q16. How do you customize Seaborn themes?

**Answer:**

```python
sns.set_theme(style="whitegrid", palette="pastel")
```

---

## 6. Real Interview Scenario Questions

### Q17. Scenario: Your manager wants a quick comparison of sales trends across regions over time.

Which Seaborn plot would you use?

**Answer:**

* `lineplot` with `hue=region`

---

### Q18. Scenario: You want to check whether two numerical variables have a linear relationship.

What plot would you use?

**Answer:**

* `regplot` or `scatterplot` with regression line

---

### Q19. Scenario: You are presenting results to non-technical stakeholders.

How does Seaborn help?

**Answer:**

* Cleaner default aesthetics
* Less code
* Better color palettes
* Readable statistical plots

---

## 7. Common Tricky Questions

### Q20. Can Seaborn plots be combined with Matplotlib?

**Answer:**
Yes. Seaborn uses Matplotlib under the hood and can be customized using Matplotlib functions.

---

### Q21. Does Seaborn support interactive plots?

**Answer:**
No. Seaborn is static.
For interactivity, use Plotly or Bokeh.

---

## 8. Bonus Coding Question

### Q22. Write code to plot a grouped boxplot of salary by department and gender.

```python
sns.boxplot(x="department", y="salary", hue="gender", data=df)
```

---

## 9. Interview Tip

> In interviews, **always explain why you chose a plot**, not just how to create it.

---
