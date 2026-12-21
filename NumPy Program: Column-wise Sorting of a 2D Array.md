# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
import numpy as np

# Create a 2D NumPy array
arr = np.array([
    [12, 5, 9],
    [4, 18, 2],
    [8, 1, 15]
])

print("Original 2D Array:")
print(arr)

# Sort column-wise in ascending order
sorted_asc = np.sort(arr, axis=0)

print("\nColumn-wise Sorted Array (Ascending):")
print(sorted_asc)

# Sort column-wise in descending order
sorted_desc = np.sort(arr, axis=0)[::-1]

print("\nColumn-wise Sorted Array (Descending):")
print(sorted_desc)

## Output
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/37ca5880-cc70-48f3-ac11-2dea2f557c96" />

## Result
Program has been executed successfully
