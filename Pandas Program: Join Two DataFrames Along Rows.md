# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
```
import pandas as pd

student_data1 = {
    'Name': ['Arun', 'Bala', 'Charan'],
    'Age': [18, 19, 20],
    'Marks': [85, 90, 78]
}

student_data2 = {
    'Name': ['David', 'Ezhil', 'Farhan'],
    'Age': [21, 18, 19],
    'Marks': [88, 92, 80]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

result = pd.concat([df1, df2], axis=0)

print("Combined DataFrame:")
print(result)
```
## Output
<img width="245" height="232" alt="image" src="https://github.com/user-attachments/assets/ba78cfdd-3bd2-43b6-9957-6ede95aac217" />

## Result
Thus, the Pandas program to join two DataFrames along rows using pd.concat() was successfully executed and the output was verified.
