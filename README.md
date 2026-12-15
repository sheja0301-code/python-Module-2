## SHEJASHRI L J (26016939)
# Python Module 2

# 1. Built-in Functions -Binary Conversion Using Built-in Functions in Python

## 🎯 Aim

To write a Python program to convert the number 16 into its binary representation using built-in Python functions.

## 🧠 Algorithm

1. Assign the value `16` to a variable `a`.
2. Use the built-in `bin()` function to convert the number to binary.
3. Print the result.

## 🧾 Program

```python
a = int(input("Enter a decimal number: "))
b = bin(a)
print("Binary value:", b)
```

## Output

```text
Enter a decimal number: 10
Binary value: 0b1010
```

## Result

Thus, the Python program to convert a decimal number into binary using the built-in bin() function was executed successfully.

---

# 2. Functions in Python: Modulo Calculator

## 🎯 Aim

To write a Python program that defines a function which accepts two values and returns their modulo using the `%` operator.

## 🧠 Algorithm

1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program

```python
def modulo(a, b):
    return a % b

x = int(input("Enter first number: "))
y = int(input("Enter second number: "))

result = modulo(x, y)
print("Remainder:", result)
```

## Output

```text
Enter first number: 10
Enter second number: 3
Remainder: 1
```

## Result

Thus, the Python program to calculate the remainder using a user-defined function was executed successfully.

---

# 3. Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim

To write a Python program that defines a lambda function which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm

1. Get two integer inputs from the user.
2. Use a lambda function to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program

```python
add = lambda a, b: a + b

x = int(input("Enter first number: "))
y = int(input("Enter second number: "))

result = add(x, y)
print("Sum:", result)
```

## Output

```text
Enter first number: 10
Enter second number: 20
Sum: 30
```

## Result

Thus, the Python program to perform addition of two numbers using a lambda function was executed successfully.

---

# 4. Looping(Patterns) - Pascal's Triangle Generator in Python

## 🎯 Aim

To write a Python program that generates Pascal's Triangle using numbers. The number of rows is accepted from the user.

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print the numbers of the triangle.
   - Calculate the next number using the formula.
5. Print all rows of Pascal's Triangle.
6. End the program.

## 🧾 Program

```python
n = int(input("Enter number of rows: "))

for i in range(n):
    num = 1
    for j in range(i + 1):
        print(num, end=" ")
        num = num * (i - j) // (j + 1)
    print()
```

## Output

```text
Enter number of rows: 5
1
1 1
1 2 1
1 3 3 1
1 4 6 4 1
```

## Result

Thus, the Python program to generate Pascal's Triangle using looping statements was executed successfully.

---

# 5. Loops in Python: Palindrome Number Checker

## 🎯 Aim

To write a Python program that checks whether a given number is a palindrome using loops.

## 🧠 Algorithm

1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0.
4. Use a `while` loop to reverse the digits:
   - Calculate the last digit using `n % 10`.
   - Add the digit to the reversed number.
   - Remove the last digit using `n // 10`.
5. Compare `rev` with `temp`.
   - If equal, print "Palindrome".
   - Otherwise, print "Not Palindrome".

## 🧾 Program

```python
n = int(input("Enter a number: "))
temp = n
rev = 0

while n > 0:
    digit = n % 10
    rev = rev * 10 + digit
    n = n // 10

if temp == rev:
    print("Palindrome")
else:
    print("Not Palindrome")
```

## Output

```text
Enter a number: 121
Palindrome
```

## Result

Thus, the Python program to check whether a given number is a palindrome using a while loop was executed successfully.
