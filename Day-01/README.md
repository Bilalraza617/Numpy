# NumPy Basics: Built-in Functions

Welcome to my NumPy basics repository! Today I learned some of the most fundamental and useful built-in functions in NumPy. This document serves as a quick reference guide.

## Table of Contents
1. [Array Creation](#1-array-creation)
2. [Array Operations & Attributes](#2-array-operations--attributes)
3. [Mathematical & Statistical Functions](#3-mathematical--statistical-functions)

---

## 1. Array Creation

NumPy provides various ways to create arrays.

```python
import numpy as np

# 1. np.array() - Create an array from a Python list
arr = np.array([1, 2, 3, 4, 5])

# 2. np.zeros() - Create an array filled with zeros
zeros_arr = np.zeros((3, 3)) # 3x3 matrix of zeros

# 3. np.ones() - Create an array filled with ones
ones_arr = np.ones((2, 4)) # 2x4 matrix of ones

# 4. np.arange() - Create an array with evenly spaced values within a given interval
range_arr = np.arange(0, 10, 2) # [0, 2, 4, 6, 8]

# 5. np.linspace() - Create an array with evenly spaced numbers over a specified interval
linspace_arr = np.linspace(0, 1, 5) # [0., 0.25, 0.5, 0.75, 1.]

# 6. np.random.rand() - Create an array with random values between 0 and 1
random_arr = np.random.rand(3, 2)
```

## 2. Array Operations & Attributes

Useful functions to inspect and manipulate arrays.

```python
import numpy as np

arr = np.array([[1, 2, 3], [4, 5, 6]])

# 1. .shape - Get the dimensions of the array
print(arr.shape) # Output: (2, 3)

# 2. np.reshape() - Reshape an array without changing its data
reshaped_arr = np.reshape(arr, (3, 2))

# 3. .dtype - Check the data type of the array elements
print(arr.dtype) # Output: int64 (or int32 depending on OS)
```

## 3. Mathematical & Statistical Functions

NumPy shines when it comes to mathematical operations.

```python
import numpy as np

arr = np.array([1, 2, 3, 4, 5])

# 1. np.sum() - Sum of all elements
total = np.sum(arr) # 15

# 2. np.mean() - Mean (average) of the elements
average = np.mean(arr) # 3.0

# 3. np.max() & np.min() - Maximum and minimum values
maximum = np.max(arr) # 5
minimum = np.min(arr) # 1

# 4. np.dot() - Dot product of two arrays
arr1 = np.array([1, 2])
arr2 = np.array([3, 4])
dot_product = np.dot(arr1, arr2) # (1*3) + (2*4) = 11
```

## Usage
To try this out, simply install NumPy (`pip install numpy`) and run the code snippets in a Python environment or Jupyter Notebook!
