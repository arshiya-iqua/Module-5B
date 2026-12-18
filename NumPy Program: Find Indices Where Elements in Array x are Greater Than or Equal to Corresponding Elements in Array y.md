# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program
```
import numpy as np
a=eval(input())
b=eval(input())
x=np.array(a)
y=np.array(b)
greater=np.where(x>y)
position=np.where(x==y)
print(greater)
print(position)
```

## Output
<img width="981" height="217" alt="image" src="https://github.com/user-attachments/assets/a2ce0ba7-96d8-47f6-a9a4-20b8b1821704" />

## Result
Thus,the given python program has been executed successfully.

