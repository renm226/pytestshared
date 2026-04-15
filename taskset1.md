1. Data Types (2 Questions)

Q1.
You are given a list:

data = [1, 2, 2, 3, 4, 4, 5]

Without using set(), write a program that removes duplicates while preserving order.
👉 Explain why your approach works.

Q2.
Create a program that takes a sentence and returns a dictionary showing how many times each character appears (ignore spaces).
👉 Then modify it to return the most frequent character only.

2. Variables & Memory (2 Questions)

Q3.
Write a function that takes a list and modifies it by adding a value.
👉 Call the function and explain why the original list changes.

Q4.
Create two variables referencing the same list.
Modify one and observe the result.
👉 Now fix it so modifying one does NOT affect the other.

3. Operators & Logic (2 Questions)

Q5.
Write a program that checks if a password is valid:

At least 8 characters
Contains a number
Contains a special character

👉 Do this using logical operators only.

Q6.
Given a list of numbers, return only numbers that are:

Divisible by 3
NOT divisible by 5

👉 Do this in a single condition.

4. Control Flow (2 Questions)

Q7.
Simulate a login system:

User has 3 attempts
After 3 failed attempts → lock account

👉 Add logic so correct login exits early.

Q8.
Write a grading system:

90+ → A
80–89 → B
70–79 → C
Below → Fail

👉 Now modify it so invalid inputs are handled gracefully.

5. Loops (2 Questions)

Q9.
Write a program that generates all 3-digit PIN combinations (000–999).
👉 Stop the loop when a specific PIN is found.

Q10.
Given a list of words, count how many contain the letter "a" without using built-in count functions.

6. Functions (2 Questions)

Q11.
Write a function that takes a number and returns:

"Even" if even
"Odd" if odd

👉 Now modify it to handle invalid inputs (like strings).

Q12.
Create a function that takes a list and returns a new list with only unique values.
👉 Do NOT use set().

7. Strings (2 Questions — critical)

Q13.
Given:

text = "username=admin&password=1234"

Extract:

username
password

👉 Do it using string methods only (no libraries).

Q14.
Write a program that checks if a string is a palindrome
👉 Ignore spaces and case sensitivity.

8. Collections Deep Dive (2 Questions)

Q15.
Given:

names = ["alice", "bob", "alice", "eve"]

Convert it into a dictionary where:

Key = name
Value = number of occurrences

👉 Use a loop (not built-in shortcuts first).

Q16.
Rewrite Q15 using a dictionary comprehension.

9. Error Handling (2 Questions)

Q17.
Write a program that asks the user for a number and divides 100 by it.
👉 Handle:

Non-numeric input
Division by zero

Q18.
Create a program that reads a list index from user input.
👉 Handle invalid index errors gracefully.

10. File Handling (2 Questions)

Q19.
Create a file with multiple passwords.
Write a script that reads the file and prints only passwords longer than 8 characters.

Q20.
Read a text file and count:

Total words
Total lines

👉 Then identify the most common word.
