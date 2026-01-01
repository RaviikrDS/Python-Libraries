
---

# 📊 Matplotlib Interview Questions & Answers

## 1. What is Matplotlib and why is it used?

**Answer:**
Matplotlib is a powerful Python library for data visualization. It provides 2D plotting capabilities and is widely used to create line charts, bar plots, scatter plots, histograms, heatmaps, and more.

* Helps in **exploratory data analysis (EDA)**.
* Provides **fine control** over plots (axes, labels, legends, colors, styles).
* Works well with **NumPy, Pandas, and SciPy**.

---

## 2. Difference between `pyplot` and `pylab` in Matplotlib?

**Answer:**

* **pyplot**: A module inside Matplotlib that provides MATLAB-like plotting functions (`plt.plot()`, `plt.show()`).
* **pylab**: A convenience module that imports `numpy` and `pyplot` together (not recommended in modern code, as it pollutes namespace).

---

## 3. How do you create a basic line plot in Matplotlib?

**Answer:**

```python
import matplotlib.pyplot as plt
x = [1, 2, 3, 4, 5]
y = [2, 4, 6, 8, 10]

plt.plot(x, y)
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.title("Simple Line Plot")
plt.show()
```

---

## 4. What is the difference between `plt.show()` and `plt.savefig()`?

**Answer:**

* `plt.show()` → Displays the plot on the screen.
* `plt.savefig("plot.png")` → Saves the plot as an image (PNG, JPG, PDF, SVG, etc.).

---

## 5. How do you create subplots in Matplotlib?

**Answer:**

```python
fig, ax = plt.subplots(2, 2)  # 2x2 grid
ax[0,0].plot([1,2,3], [1,4,9])
ax[0,1].bar([1,2,3], [3,2,1])
ax[1,0].scatter([1,2,3], [3,6,9])
ax[1,1].hist([1,2,2,3,3,3,4,4,5])
plt.show()
```

👉 Useful for **multi-visual comparisons**.

---

## 6. What are different types of plots available in Matplotlib?

**Answer:**

* Line plot → `plt.plot()`
* Bar chart → `plt.bar()`
* Histogram → `plt.hist()`
* Scatter plot → `plt.scatter()`
* Pie chart → `plt.pie()`
* Boxplot → `plt.boxplot()`
* Stack plot → `plt.stackplot()`
* Heatmap (via `imshow()` or `matshow()`)

---

## 7. How do you customize plots in Matplotlib?

**Answer:**

* **Colors**: `plt.plot(x, y, color="red")`
* **Line style**: `plt.plot(x, y, linestyle="--")`
* **Markers**: `plt.plot(x, y, marker="o")`
* **Legends**: `plt.legend(["Series1"])`
* **Grid**: `plt.grid(True)`

---

## 8. What is the difference between `plt.plot()` and `ax.plot()`?

**Answer:**

* `plt.plot()` → Uses the **state machine interface** (quick and easy).
* `ax.plot()` → Uses the **object-oriented interface** (`fig, ax = plt.subplots()`), preferred in production for better control.

---

## 9. How to improve performance for large datasets in Matplotlib?

**Answer:**

* Use **NumPy arrays** instead of lists.
* Use `agg` backend for rendering.
* Reduce markers (`marker="."`) or use **downsampling**.
* Use `line.set_data()` for dynamic updates instead of replotting.

---

## 10. Difference between `plt.figure()` and `plt.subplots()`?

**Answer:**

* `plt.figure()` → Creates a new figure window (for single plot or manual axes creation).
* `plt.subplots()` → Creates a figure **and** a grid of subplots in one step.

---

## 11. How do you plot multiple lines in one graph?

**Answer:**

```python
x = [1, 2, 3, 4]
y1 = [1, 4, 9, 16]
y2 = [2, 4, 6, 8]

plt.plot(x, y1, label="Square")
plt.plot(x, y2, label="Double")
plt.legend()
plt.show()
```

---

## 12. How do you add annotations in Matplotlib?

**Answer:**

```python
plt.plot([1,2,3,4], [10,20,25,30])
plt.annotate("Peak", xy=(3,25), xytext=(2,27),
             arrowprops=dict(facecolor='black', shrink=0.05))
plt.show()
```

👉 Used for highlighting **important points** in a chart.

---

## 13. What is the difference between `tight_layout()` and `constrained_layout`?

**Answer:**

* `plt.tight_layout()` → Adjusts spacing automatically to prevent overlap.
* `constrained_layout=True` (when creating fig) → Better modern approach to auto-adjust layout.

---

## 14. How do you plot with Pandas DataFrame using Matplotlib?

**Answer:**

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.DataFrame({
    "A": [1, 2, 3, 4],
    "B": [10, 20, 25, 30]
})
df.plot(x="A", y="B", kind="line")  # Uses Matplotlib internally
plt.show()
```

---

## 15. What are some common interview scenario-based questions?

**Examples:**

1. Plot **sales vs month** using both a **bar chart** and a **line chart** together.
2. Given a **time series**, plot rolling averages with shaded confidence intervals.
3. Visualize **missing values** in data using a heatmap (`plt.imshow(df.isnull())`).
4. Create a **dashboard-like view** with multiple plots (subplots).

---
