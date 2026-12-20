# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
<img width="722" height="357" alt="image" src="https://github.com/user-attachments/assets/ed6f166e-88b6-4b8e-8077-2f70ff9e272c" />

## Output:
<img width="242" height="61" alt="image" src="https://github.com/user-attachments/assets/2ce8e7ef-b8c2-45e8-911f-7240bd3bf607" />


## Result
Thus, the Python program to filter out the elements of a list that do not contain the letter 'e' using regular expressions was written and executed successfully.
