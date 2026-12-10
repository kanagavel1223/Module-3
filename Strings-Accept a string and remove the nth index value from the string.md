## 🎯 Aim
To write a Python program that accepts a string and removes the character at the *nth index* from the string.

## 🧠 Algorithm
1. Accept an input string `s` from the user.
2. Accept an integer index `n` representing the position of the character to remove.
3. Check if `n` is within the valid index range (`0 <= n < len(s)`):
   - If valid, slice the string before index `n` (`s[:n]`) and after index `n` (`s[n+1:]`), then concatenate them (`s[:n] + s[n+1:]`).
   - Otherwise, display an invalid index message.
4. Print the resulting string.

## 🧾 Program
```python
s = input("Enter a string: ")
n = int(input("Enter the index to remove: "))

if 0 <= n < len(s):
    result = s[:n] + s[n + 1:]
    print("String after removing index", n, ":", result)
else:
    print("Invalid index.")
```

## Output
```text
Enter a string: python
Enter the index to remove: 2
String after removing index 2 : pyhon
```

## Result
Thus, the Python program to accept a string and remove the character at the nth index was executed successfully and the output was verified.
