# NumPy Comprehensive Guide: The Engine of Data Science

## Table of Contents
1.  [Introduction to NumPy](#1-introduction-to-numpy)
2.  [The `ndarray` Object: Internals and Memory](#2-the-ndarray-object-internals-and-memory)
3.  [Array Creation Routines](#3-array-creation-routines)
4.  [Data Types (Dtypes)](#4-data-types-dtypes)
5.  [Indexing and Slicing: Basic to Advanced](#5-indexing-and-slicing-basic-to-advanced)
6.  [Broadcasting: The Magic of NumPy](#6-broadcasting-the-magic-of-numpy)
7.  [Vectorization and Universal Functions (ufuncs)](#7-vectorization-and-universal-functions-ufuncs)
8.  [Array Manipulation and Reshaping](#8-array-manipulation-and-reshaping)
9.  [Linear Algebra and Randomness](#9-linear-algebra-and-randomness)

---

## 1. Introduction to NumPy

NumPy (Numerical Python) provides the high-performance multidimensional array object and tools for working with these arrays. It is the foundation of the Python data science stack (Pandas, Scikit-Learn, SciPy, etc.).

### Why NumPy?
*   **Performance**: Implemented in C, optimized for contiguous memory access.
*   **Vectorization**: Eliminates the need for explicit loops.
*   **Functionality**: Extensive library of mathematical functions.

---

## 2. The `ndarray` Object: Internals and Memory

The core of NumPy is the `ndarray` (N-dimensional array). Unlike Python lists, which are arrays of pointers to objects, NumPy arrays are densely packed blocks of memory containing elements of the **same type**.

### Anatomy of an Array
1.  **Data Pointer**: Points to the memory block holding the data.
2.  **Shape**: Tuple indicating the size of each dimension (e.g., `(3, 4)`).
3.  **Dtype**: Data type of elements (e.g., `float64`).
4.  **Strides**: Tuple of bytes to step in each dimension when traversing the array.

### Strides and Memory Layout
Strides determine how the array moves in memory.
*   **C-Order (Row-major)**: Default. Last index changes fastest.
*   **F-Order (Column-major)**: Fortran style. First index changes fastest.

```python
import numpy as np

arr = np.array([[1, 2, 3], [4, 5, 6]], dtype=np.int32)
print(arr.strides) 
# (12, 4) -> 12 bytes to move to next row (3 ints * 4 bytes), 4 bytes to move to next col
```

---

## 3. Array Creation Routines

### From Existing Data
```python
a = np.array([1, 2, 3])
b = np.array([(1.5, 2, 3), (4, 5, 6)], dtype=float)
```

### Numerical Ranges
```python
# arange: Like range() but returns array
print(np.arange(0, 10, 2)) # [0 2 4 6 8]

# linspace: Evenly spaced numbers over an interval
print(np.linspace(0, 2, 9)) # 9 numbers from 0 to 2
```

### Placeholder Arrays
```python
np.zeros((3, 4))
np.ones((2, 3, 4), dtype=np.int16)
np.full((2, 2), 7)      # Fill with 7
np.eye(2)               # 2x2 Identity matrix
np.empty((2, 3))        # Uninitialized (garbage values) - FAST
```

---

## 4. Data Types (Dtypes)

NumPy supports a greater variety of numerical types than Python.
*   `int8`, `int16`, `int32`, `int64`
*   `uint8` (Unsigned, 0 to 255 - useful for images)
*   `float16`, `float32`, `float64`
*   `complex64`, `complex128`
*   `bool`

```python
x = np.float32(1.0)
y = np.int_([1, 2, 4])
z = np.arange(3, dtype=np.uint8)
```

---

## 5. Indexing and Slicing: Basic to Advanced

### Basic Slicing (Views)
Basic slicing creates a **view**, not a copy. Modifying the view modifies the original array.
`arr[start:stop:step]`

```python
arr = np.arange(10)
slice_arr = arr[5:8]
slice_arr[0] = 12345
print(arr) # Original array is modified!
```

### Advanced Indexing (Copies)
Advanced indexing creates a **copy**.

#### Integer Array Indexing
Passing a list/array of indices.
```python
a = np.arange(10)**2
idxs = [1, 3, 5]
print(a[idxs]) # [1 9 25]
```

#### Boolean Indexing (Masking)
Using a boolean array to filter elements.
```python
a = np.array([[1, 2], [3, 4], [5, 6]])
mask = a > 2
print(a[mask]) # [3 4 5 6]
```

---

## 6. Broadcasting: The Magic of NumPy

Broadcasting describes how NumPy treats arrays with different shapes during arithmetic operations.

### The Rules of Broadcasting
1.  If arrays have different number of dimensions, pad the smaller shape with 1s on the **left**.
2.  Compare dimensions from right to left. Two dimensions are compatible if:
    *   They are equal, OR
    *   One of them is 1.
3.  If compatible, the array with dimension 1 is "stretched" to match the other.

```python
A = np.array([[1, 2, 3], [4, 5, 6]]) # Shape (2, 3)
B = np.array([10, 20, 30])           # Shape (3,)

# Step 1: B becomes (1, 3)
# Step 2: Compare (2, 3) and (1, 3).
#         Cols match (3 vs 3).
#         Rows match (2 vs 1) -> Stretch B's row.
# Result: B acts like [[10, 20, 30], [10, 20, 30]]

print(A + B)
```

---

## 7. Vectorization and Universal Functions (ufuncs)

Ufuncs are functions that operate element-by-element on ndarrays. They are implemented in compiled C code.

### Common Ufuncs
*   **Arithmetic**: `np.add`, `np.subtract`, `np.multiply`, `np.divide`
*   **Trigonometric**: `np.sin`, `np.cos`, `np.tan`
*   **Exponents/Logs**: `np.exp`, `np.log`, `np.sqrt`

```python
x = np.arange(1000000)
# Fast (Vectorized)
y = np.sin(x)

# Slow (Loop)
# y = [math.sin(i) for i in x]
```

---

## 8. Array Manipulation and Reshaping

### Reshaping
Changing the shape without changing data.
```python
a = np.arange(12)
b = a.reshape(3, 4) # 3 rows, 4 cols
c = a.reshape(3, -1) # -1 infers the dimension (4)
```

### Flattening
*   `ravel()`: Returns a view (if possible).
*   `flatten()`: Returns a copy.

### Concatenation and Splitting
```python
a = np.array([[1, 2], [3, 4]])
b = np.array([[5, 6]])

# Axis 0 (Vertical stack)
print(np.concatenate((a, b), axis=0))

# Axis 1 (Horizontal stack)
# print(np.concatenate((a, b.T), axis=1))
```

---

## 9. Linear Algebra and Randomness

### Linear Algebra (`np.linalg`)
```python
from numpy.linalg import inv, eig

A = np.array([[1, 2], [3, 4]])
A_inv = inv(A)       # Inverse
eigenvals, eigenvecs = eig(A) # Eigenvalues/vectors
```

### Random Sampling (`np.random`)
```python
# Seed for reproducibility
np.random.seed(42)

# Distributions
u = np.random.rand(5)        # Uniform [0, 1)
n = np.random.randn(5)       # Standard Normal (Gaussian)
i = np.random.randint(0, 10, 5) # Integers
```
