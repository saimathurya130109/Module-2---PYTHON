## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
<img width="542" height="413" alt="image" src="https://github.com/user-attachments/assets/583167b1-5e28-432a-ba1d-1a687b513cc2" />

## Output
<img width="302" height="215" alt="image" src="https://github.com/user-attachments/assets/27a486d9-5b72-421e-b4a1-fbaa5770cf68" />

## Result
The Python program successfully reverses the digits of the user-provided number (121) using a while loop, compares the reversed value (121) with the original number, and confirms that it is a palindrome.
