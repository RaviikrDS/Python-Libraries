
# 🎯 Scenario-Based Matplotlib Interview Questions & Answers

---

## 1. **Plot Sales Trends Over Time**

📌 *Question:* You are given monthly sales data. How would you visualize both the sales trend and highlight the highest month?

**Answer:**

```python
import matplotlib.pyplot as plt

months = ["Jan", "Feb", "Mar", "Apr", "May"]
sales = [220, 340, 290, 410, 380]

plt.plot(months, sales, marker='o', label="Sales Trend")
plt.title("Monthly Sales Trend")
plt.xlabel("Month")
plt.ylabel("Sales")
plt.grid(True)

# Highlight max sales
max_idx = sales.index(max(sales))
plt.annotate("Highest Sales", 
             xy=(months[max_idx], sales[max_idx]),
             xytext=(months[max_idx], sales[max_idx]+30),
             arrowprops=dict(facecolor='red', shrink=0.05))

plt.legend()
plt.show()
```

👉 **Tests ability:** Trend visualization + annotation.

---

## 2. **Compare Categories in a Single Plot**

📌 *Question:* You have three products (A, B, C) and their sales over 5 years. How would you show them in a **single chart**?

**Answer:**

```python
years = [2019, 2020, 2021, 2022, 2023]
A = [100, 120, 180, 150, 200]
B = [90, 110, 140, 170, 210]
C = [80, 95, 160, 140, 180]

plt.plot(years, A, label="Product A", marker='o')
plt.plot(years, B, label="Product B", marker='s')
plt.plot(years, C, label="Product C", marker='^')

plt.title("Sales Comparison Over Years")
plt.xlabel("Year")
plt.ylabel("Sales")
plt.legend()
plt.show()
```

👉 **Tests ability:** Multiple line plotting + legends.

---

## 3. **Visualize Data Distribution**

📌 *Question:* You have exam scores of 200 students. How would you check the **distribution and skewness**?

**Answer:**

```python
import numpy as np

scores = np.random.normal(70, 10, 200)  # Simulated data

plt.hist(scores, bins=15, color='skyblue', edgecolor='black')
plt.title("Exam Score Distribution")
plt.xlabel("Score")
plt.ylabel("Frequency")
plt.axvline(scores.mean(), color='red', linestyle='--', label="Mean")
plt.legend()
plt.show()
```

👉 **Tests ability:** Histogram + statistical insights.

---

## 4. **Dual Y-Axis Plot**

📌 *Question:* Plot **temperature (°C)** and **rainfall (mm)** over 12 months in the same graph with two Y-axes.

**Answer:**

```python
months = ["Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"]
temp = [12,14,18,22,26,30,32,31,28,24,18,14]
rainfall = [80,60,100,120,150,200,220,210,160,120,100,90]

fig, ax1 = plt.subplots()

ax1.set_xlabel("Month")
ax1.set_ylabel("Temperature (°C)", color="red")
ax1.plot(months, temp, color="red", marker="o")
ax1.tick_params(axis="y", labelcolor="red")

ax2 = ax1.twinx()  # Second y-axis
ax2.set_ylabel("Rainfall (mm)", color="blue")
ax2.bar(months, rainfall, alpha=0.4, color="blue")
ax2.tick_params(axis="y", labelcolor="blue")

plt.title("Temperature vs Rainfall")
plt.show()
```

👉 **Tests ability:** Multiple axes plotting (common in business dashboards).

---

## 5. **Stacked Bar Chart for Market Share**

📌 *Question:* Visualize the **market share of 3 companies** across 4 regions using stacked bar plots.

**Answer:**

```python
import numpy as np

regions = ["North", "South", "East", "West"]
A = [30, 25, 20, 15]
B = [20, 35, 30, 25]
C = [50, 40, 50, 60]

bar_width = 0.5
plt.bar(regions, A, label="Company A")
plt.bar(regions, B, bottom=A, label="Company B")
plt.bar(regions, C, bottom=np.array(A)+np.array(B), label="Company C")

plt.title("Market Share by Region")
plt.ylabel("Market Share %")
plt.legend()
plt.show()
```

👉 **Tests ability:** Stacked visualization.

---

## 6. **Correlation Visualization**

📌 *Question:* Show the **relationship between hours studied and exam scores**.

**Answer:**

```python
hours = [2,3,4,5,6,7,8,9,10]
scores = [40,45,50,55,60,65,75,80,85]

plt.scatter(hours, scores, color="purple")
plt.title("Study Hours vs Exam Score")
plt.xlabel("Hours Studied")
plt.ylabel("Exam Score")
plt.grid(True)
plt.show()
```

👉 **Tests ability:** Scatter plots for correlation.

---

## 7. **Highlight Missing Data**

📌 *Question:* How would you visualize **missing values** in a dataset with Matplotlib?

**Answer:**

```python
import pandas as pd
import numpy as np

data = {
    "Name": ["A","B","C","D","E"],
    "Score": [85, np.nan, 90, np.nan, 75]
}
df = pd.DataFrame(data)

plt.imshow(df.isnull(), cmap="viridis", aspect="auto")
plt.title("Missing Data Heatmap")
plt.xlabel("Columns")
plt.ylabel("Rows")
plt.colorbar(label="Missing")
plt.show()
```

👉 **Tests ability:** Heatmap + data quality check.

---

