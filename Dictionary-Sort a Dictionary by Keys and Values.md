# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
~~~
dict1 = {'b': 'Banana', 'a': 'Apple', 'c': 'Mango'}

print("Original Dictionary:", dict1)

sort_keys = dict(sorted(dict1.items()))
print("Dictionary sorted by keys:", sort_keys)

sort_values = dict(sorted(dict1.items(), key=lambda item: item[1]))
print("Dictionary sorted by values:", sort_values)
~~~

## Sample Output
<img width="868" height="892" alt="image" src="https://github.com/user-attachments/assets/ac2576dd-03ef-49a2-9bb5-25cd8d13ca1e" />


## Result
Thus, the Python program to sort a dictionary by keys and values in alphabetical order was executed successfully.

