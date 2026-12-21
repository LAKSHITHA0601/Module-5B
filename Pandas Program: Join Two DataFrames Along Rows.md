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

import pandas as pd


df1 = pd.DataFrame({
    'Name': ['Vijay', 'Ajith'],
    'Age': [25, 30]
})


df2 = pd.DataFrame({
    'Name': ['Surya', 'Karthi'],
    'Age': [28, 32]
})

result = pd.concat([df1, df2], axis=0, ignore_index=True)


print("Joined DataFrame:")
print(result)

## Output
<img width="216" height="155" alt="image" src="https://github.com/user-attachments/assets/0ef78ac2-2533-41b9-95df-c32d88d5cb83" />

## Result
Program has been executed successfully.
