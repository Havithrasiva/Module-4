## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
~~~
def merge():
    dict1 = {'a': 1, 'b': 2}
    dict2 = {'c': 3, 'd': 4}

    dict3 = {**dict1, **dict2}
    print(dict3)

merge()
~~~


## Output
<img width="868" height="892" alt="image" src="https://github.com/user-attachments/assets/51029c41-7761-474c-88f3-383e093cd687" />


## Result
Result: Thus, the Python program to merge two dictionaries using the ** unpacking operator was executed successfully.

