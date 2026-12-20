<img width="868" height="892" alt="image" src="https://github.com/user-attachments/assets/5cb5d678-5c6e-4421-acb7-4e1d5f7f6bf6" /># File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
~~~
count = 0

try:
    with open("story.txt", "r") as f:
        for line in f:
            if not line.startswith('T'):
                count += 1

    print("Number of lines not starting with T:", count)

except FileNotFoundError:
    print("File story.txt not found!")

~~~
## Output

<img width="868" height="892" alt="image" src="https://github.com/user-attachments/assets/662d0284-6641-419e-ad02-8f79adbba52c" />


## Result

Result: Thus, the Python program to count the number of lines in story.txt that do not start with the letter 'T' was executed successfully, and the output obtained was 3.


