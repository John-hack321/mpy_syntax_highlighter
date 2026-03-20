# MicroPy Syntax Highlighter

Syntax highlighting for **MicroPy** (`.mpy`) files — a Python subset mini-language designed for compiler construction education.

---

## group members

John Otieno Okello  SCS3/2286/2023
Marxeem Nyambura    SCS3/2607/2022
Taha Karimjee   SCS3/146721/2023
Collins Upendo  P15/136859/2019

---

## Features

-  Keyword highlighting — `if`, `else`, `while`, `print`, `input`, `int`, `str`, `float`
-  String highlighting — both `"double"` and `'single'` quoted strings
-  F-string highlighting — including `{variable}` expressions inside f-strings
-  Number highlighting — integers and floats
-  Boolean highlighting — `True` and `False`
-  Operator highlighting — arithmetic, comparison and logical operators
-  Comment highlighting — everything after `#`
-  Auto-closing brackets and quotes

---

## Example

```mpy
num1 = int(input('enter first number'))
num2 = int(input('enter second number'))

if num1 == num2:
    print("numbers are equal")
else:
    print(f"num1 is {num1} and num2 is {num2}")

while num1 < 10:
    num1 = num1 + 1

boolean_value = num1 == num2
print(boolean_value)
```

---

## Installation

1. Open VS Code
2. Go to Extensions (`Ctrl+Shift+X`)
3. Search for **MicroPy**
4. Click **Install**

All `.mpy` files will automatically be highlighted.

---

## About MicroPy

MicroPy is a simplified subset of Python created for teaching compiler construction concepts. It supports:

- 4 token types — keywords, identifiers, numbers, strings
- 2 control structures — `if/else` and `while`
- 2 expression types — arithmetic and logical/boolean expressions

---

## Author

**SCS3305 GROUP 3**

---

## License

MIT