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
```
num = int(input("Enter a number: "))
temp = num
rev = 0
while temp > 0:
    rev = (10 * rev) + (temp % 10)
    temp = temp // 10
if rev == num:
    print("The number is a palindrome.")
else:
    print("The number is not a palindrome.")
```
## Output
<img width="436" height="292" alt="503003466-df14742e-bded-4ef7-b266-bebb4ef81f8a" src="https://github.com/user-attachments/assets/3a1fe494-da81-4a58-a033-9cd5c14481d5" />
<img width="427" height="287" alt="503003497-0a511faf-596f-4f52-88c8-6da134f12811" src="https://github.com/user-attachments/assets/1bd4cd42-570c-486e-b66e-5740e3af502f" />



## Result
Successfully wrote a Python program that checks whether a given number is a palindrome using loops.
