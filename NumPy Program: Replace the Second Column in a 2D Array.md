# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
```
import numpy as np

arr = np.array([[1, 2, 3],
                [4, 5, 6],
                [7, 8, 9]])

new_col = np.array([10, 20, 30])

print("Original Array:")
print(arr)

# Delete the second column
arr1 = np.delete(arr, 1, axis=1)

# Insert the new column at the second position
result = np.insert(arr1, 1, new_col, axis=1)

print("Updated Array:")
print(result)
```

## Output
<img width="170" height="237" alt="image" src="https://github.com/user-attachments/assets/bb8c91fc-17d9-41e1-b601-4bd560e429a0" />

## Result
Thus, the NumPy program to delete the second column and insert a new column at the same position was successfully executed and the output was verified.
