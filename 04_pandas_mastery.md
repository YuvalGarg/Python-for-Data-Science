# Pandas Mastery: The Definitive Guide

## Table of Contents
1.  [Introduction to Pandas](#1-introduction-to-pandas)
2.  [Core Data Structures: Series and DataFrame](#2-core-data-structures-series-and-dataframe)
3.  [Essential Functionality: Reindexing, Selection, Filtering](#3-essential-functionality-reindexing-selection-filtering)
4.  [Data Cleaning and Preparation](#4-data-cleaning-and-preparation)
5.  [Data Wrangling: Join, Combine, and Reshape](#5-data-wrangling-join-combine-and-reshape)
6.  [Aggregation and Group Operations](#6-aggregation-and-group-operations)
7.  [Time Series Analysis](#7-time-series-analysis)
8.  [Advanced Pandas: MultiIndex and Categoricals](#8-advanced-pandas-multiindex-and-categoricals)
9.  [Performance Optimization](#9-performance-optimization)

---

## 1. Introduction to Pandas

Pandas provides high-level data structures and functions designed to make working with structured or tabular data fast, easy, and expressive. It is built on top of NumPy.

---

## 2. Core Data Structures: Series and DataFrame

### The Series
A one-dimensional array-like object containing a sequence of values and an associated array of data labels, called its **index**.

```python
import pandas as pd
import numpy as np

obj = pd.Series([4, 7, -5, 3], index=['d', 'b', 'a', 'c'])
print(obj.values) # [ 4  7 -5  3]
print(obj.index)  # Index(['d', 'b', 'a', 'c'], dtype='object')

# Vectorized operations preserve index
print(obj[obj > 0] * 2)
```

### The DataFrame
A rectangular table of data and contains an ordered collection of columns. It has both a row and column index.

```python
data = {'state': ['Ohio', 'Ohio', 'Nevada', 'Nevada'],
        'year': [2000, 2001, 2001, 2002],
        'pop': [1.5, 1.7, 2.4, 2.9]}
frame = pd.DataFrame(data)

# Columns can be accessed as attributes or dict keys
print(frame.state)
print(frame['pop'])
```

---

## 3. Essential Functionality: Reindexing, Selection, Filtering

### Indexing Mechanics
*   `df[col]`: Select column.
*   `df.loc[label]`: Select row(s) by **Label**.
*   `df.iloc[pos]`: Select row(s) by **Integer Position**.

```python
# Slicing with labels includes the endpoint!
print(obj['b':'c']) 
```

### Selection with `loc` and `iloc`
This is the preferred method for robust code.

```python
# Select rows 'a' and 'b', columns 'city' and 'state'
# df.loc[['a', 'b'], ['city', 'state']]

# Select 2nd row, 3rd column
# df.iloc[1, 2]
```

---

## 4. Data Cleaning and Preparation

### Handling Missing Data
Pandas uses `NaN` (Not a Number) to represent missing data.
*   `dropna()`: Filter axis labels based on missing data.
*   `fillna()`: Fill in missing data with some value or interpolation method.
*   `isnull()` / `notnull()`: Boolean masks.

```python
df.fillna(method='ffill') # Forward fill (propagate last valid observation)
df.fillna(df.mean())      # Fill with mean
```

### Data Transformation
*   `duplicated()` / `drop_duplicates()`
*   `map()`: Element-wise transformation using a function or dict.
*   `replace()`: Replace specific values.

---

## 5. Data Wrangling: Join, Combine, and Reshape

### Hierarchical Indexing (MultiIndex)
Allows you to have multiple index levels on an axis.

```python
data = pd.Series(np.random.randn(9),
                 index=[['a', 'a', 'a', 'b', 'b', 'c', 'c', 'd', 'd'],
                        [1, 2, 3, 1, 3, 1, 2, 2, 3]])
print(data['b'])    # Selects all data under 'b'
print(data[:, 2])   # Selects all data with inner index 2
```

### Merging (Joins)
`pd.merge()` connects rows in DataFrames based on one or more keys. Implements database-style joins.
*   `how='inner'`: Intersection of keys (default).
*   `how='left'`: Use all keys from left frame.
*   `how='outer'`: Union of keys.

### Concatenation
`pd.concat()` glues objects together along an axis.

---

## 6. Aggregation and Group Operations

The Split-Apply-Combine paradigm.

1.  **Split** the data into groups based on keys.
2.  **Apply** a function to each group (aggregation, transformation, filtration).
3.  **Combine** the results.

```python
# Group by 'key1' and calculate mean of 'data1'
# df.groupby('key1')['data1'].mean()

# Iterating over groups
for name, group in df.groupby('key1'):
    print(name)
    print(group)
```

### Pivot Tables
Spreadsheet-style pivot tables.
```python
# table = df.pivot_table(values='data', index='rows', columns='cols', aggfunc='mean')
```

---

## 7. Time Series Analysis

Pandas was originally developed for financial time series.

### Date Ranges and Indexing
```python
rng = pd.date_range('1/1/2020', periods=10, freq='D')
ts = pd.Series(np.random.randn(10), index=rng)

# Indexing by string
print(ts['2020-01-04'])
```

### Resampling
Converting a time series from one frequency to another.
*   **Downsampling**: Aggregating higher frequency data to lower (e.g., 5-min to 1-hour).
*   **Upsampling**: Interpolating lower frequency to higher.

```python
# Calculate monthly mean
ts.resample('M').mean()
```

### Rolling Windows
Moving window functions (e.g., moving average).
```python
ts.rolling(window=3).mean()
```

---

## 8. Advanced Pandas: MultiIndex and Categoricals

### Categorical Data
Using the `category` dtype can save huge amounts of memory and increase performance for string columns with few unique values.

```python
df['grade'] = df['grade'].astype('category')
```

---

## 9. Performance Optimization

### Vectorization
Avoid iterating over rows (`iterrows`, `itertuples`) whenever possible. Use vectorized operations or `apply`.

### Using `eval()` and `query()`
For large DataFrames, these use NumExpr to speed up operations and save memory.

```python
# Faster than df[df.A < df.B] for large arrays
result = df.query('A < B')
```
