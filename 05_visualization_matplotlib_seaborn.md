# Data Visualization: Matplotlib & Seaborn Deep Dive

## Table of Contents
1.  [The Matplotlib Object Hierarchy](#1-the-matplotlib-object-hierarchy)
2.  [State-based vs Object-Oriented Interface](#2-state-based-vs-object-oriented-interface)
3.  [Customizing Plots: Colors, Markers, and Lines](#3-customizing-plots-colors-markers-and-lines)
4.  [Advanced Layouts and Subplots](#4-advanced-layouts-and-subplots)
5.  [Text, Annotations, and Legends](#5-text-annotations-and-legends)
6.  [Seaborn: Statistical Data Visualization](#6-seaborn-statistical-data-visualization)
7.  [Visualizing Distributions](#7-visualizing-distributions)
8.  [Visualizing Categorical Data](#8-visualizing-categorical-data)
9.  [Matrix Plots and Heatmaps](#9-matrix-plots-and-heatmaps)

---

## 1. The Matplotlib Object Hierarchy

Understanding the internal structure of a plot is key to mastering Matplotlib.

1.  **Figure**: The top-level container (the window or page). It holds all plot elements.
2.  **Axes**: The actual plot (what we think of as a "chart"). A Figure can contain multiple Axes. It contains the `XAxis` and `YAxis`.
3.  **Axis**: The number-line-like objects that handle limits and generate ticks/labels.
4.  **Artist**: Everything you see on the figure (lines, text, rectangles) is an Artist.

---

## 2. State-based vs Object-Oriented Interface

### State-based (Pyplot)
Mimics MATLAB. Good for quick scripts but bad for complex plots.
```python
import matplotlib.pyplot as plt
plt.plot([1, 2, 3])
plt.title("Simple") # Implicitly targets the "current" axes
```

### Object-Oriented (OO) Style **(Recommended)**
Explicitly creating Figure and Axes objects.
```python
fig, ax = plt.subplots() # Create Figure and Axes
ax.plot([1, 2, 3])
ax.set_title("OO Style") # Explicit method call
ax.set_xlabel("X Label")
```

---

## 3. Customizing Plots: Colors, Markers, and Lines

### Colors
*   **Named**: 'red', 'blue', 'g', 'k' (black).
*   **Hex**: '#FF0000'.
*   **RGB/RGBA tuples**: (1, 0, 0, 0.5).

### Markers and Linestyles
```python
ax.plot(x, y, color='green', marker='o', linestyle='dashed',
        linewidth=2, markersize=12)
```

---

## 4. Advanced Layouts and Subplots

### `plt.subplots`
The easiest way to create grids.
```python
fig, axes = plt.subplots(nrows=2, ncols=2, figsize=(10, 10))
axes[0, 0].plot(x, y)
axes[0, 1].scatter(x, y)
```

### `GridSpec`
For complex layouts (e.g., one plot spanning multiple columns).
```python
import matplotlib.gridspec as gridspec

fig = plt.figure()
gs = gridspec.GridSpec(3, 3)
ax1 = fig.add_subplot(gs[0, :]) # Top row, all columns
ax2 = fig.add_subplot(gs[1, :-1])
ax3 = fig.add_subplot(gs[1:, -1])
```

---

## 5. Text, Annotations, and Legends

### Annotations
Adding text pointing to a specific data point.
```python
ax.annotate('Local Max', xy=(2, 1), xytext=(3, 1.5),
            arrowprops=dict(facecolor='black', shrink=0.05))
```

### Math Text (LaTeX)
Matplotlib supports TeX-like expression.
```python
ax.set_title(r'$\sigma_i=15$')
```

---

## 6. Seaborn: Statistical Data Visualization

Seaborn is built on top of Matplotlib and integrates closely with Pandas DataFrames.

### Themes and Styles
```python
import seaborn as sns
sns.set_theme(style="darkgrid")
```

### The Seaborn API
Seaborn functions are generally divided into:
1.  **Relational**: `relplot` (scatter, line)
2.  **Distribution**: `displot` (hist, kde, ecdf)
3.  **Categorical**: `catplot` (box, violin, bar)

These "Figure-level" functions (`relplot`, `catplot`) create their own figures and are good for faceting. The "Axes-level" functions (`scatterplot`, `boxplot`) plot onto existing axes.

---

## 7. Visualizing Distributions

### Histograms and KDE
```python
# Figure-level
sns.displot(data=df, x="age", kde=True, bins=20)

# Axes-level
sns.histplot(data=df, x="age")
```

### Joint Plots
Visualizing two variables and their distributions.
```python
sns.jointplot(data=df, x="height", y="weight", kind="reg")
```

---

## 8. Visualizing Categorical Data

### Box Plots
Shows median, quartiles, and outliers.
```python
sns.boxplot(x="day", y="total_bill", data=tips)
```

### Violin Plots
Combines box plot with KDE (density).
```python
sns.violinplot(x="day", y="total_bill", data=tips, split=True)
```

---

## 9. Matrix Plots and Heatmaps

Great for correlation matrices.

```python
corr = df.corr()
mask = np.triu(np.ones_like(corr, dtype=bool)) # Mask upper triangle

f, ax = plt.subplots(figsize=(11, 9))
sns.heatmap(corr, mask=mask, cmap='coolwarm', vmax=.3, center=0,
            square=True, linewidths=.5, cbar_kws={"shrink": .5})
```
