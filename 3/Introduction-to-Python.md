to comment use # in python

+ - add
- - sub
/ - div
* - multiply
** - raise to example - 7**2 = 49
// - divide and get integer result
% - mod to get remainder
= assignment operator


This paragraph is referring to a **special built-in variable**, most likely `__name__` in the Python tutorial.

Let's break it down.

> **This variable should be treated as read-only by the user.**

The variable already has a value that **Python sets automatically**.

You should **use** it, but generally **not change** it.

For example:

```python
print(__name__)
```

When you run a script directly:

```text
__main__
```

When the file is imported as a module:

```text
my_module
```

Python assigns these values for you.

---

> **Don't explicitly assign a value to it**

Don't do this:

```python
__name__ = "hello"
```

or

```python
__name__ = "my_program"
```

because you'll overwrite the special value that Python created.

---

> **you would create an independent local variable**

Suppose Python originally has:

```python
__name__ = "__main__"
```

If you write:

```python
__name__ = "Ram"
```

you've replaced the original value with your own.

Now:

```python
print(__name__)
```

prints

```text
Ram
```

instead of

```text
__main__
```

Python's special meaning is gone in your program.

---

> **masking the built-in variable**

"Masking" means **hiding** an existing variable by creating another variable with the same name.

Example:

```python
len = 5
```

Now try:

```python
len("hello")
```

You get:

```text
TypeError: 'int' object is not callable
```

Why?

Normally,

```python
len
```

refers to Python's built-in function.

After writing

```python
len = 5
```

your variable named `len` **masks** (hides) the built-in `len()` function.

The same idea applies to special variables like `__name__`.

---

> **with its magic behavior**

Some variables have **special meanings** in Python because the interpreter uses them.

For example:

```python
if __name__ == "__main__":
    print("Running directly")
```

Python automatically makes this work by setting `__name__`.

If you overwrite it yourself:

```python
__name__ = "hello"

if __name__ == "__main__":
    print("Running directly")
```

Nothing prints because `__name__` is no longer `"__main__"`.

---

### In simple terms

Think of Python giving you a badge:

```text
Python:
    __name__ = "__main__"
```

You can **look at the badge**:

```python
print(__name__)
```

But you shouldn't replace it:

```python
__name__ = "something else"   # Don't do this
```

because then Python's special behavior that depends on that badge no longer works as intended.

**Rule of thumb:** Variables like `__name__`, `__file__`, `__package__`, and similar "dunder" (double underscore) variables are usually **provided by Python**. Read them when you need them, but don't assign new values to them unless you have a very specific reason and understand the consequences.


python supports int, float, decimal, fractions and complex numbers


string exists in python str you can use '' or "" it would have same result


escape sequences - \



If you don’t want characters prefaced by \ to be interpreted as special characters, you can use raw strings by adding an r before the first quote:

print('C:\this\name')  # here \t means tab, \n means newline
C:      his
ame
print(r'C:\this\name')  # note the r before the quote
C:\this\name

<so this means even in raw string you can't end string with \

>>> print(r"C:\Users\Ram\")
  File "<python-input-8>", line 1
    print(r"C:\Users\Ram\")
          ^
SyntaxError: unterminated string literal (detected at line 1); perhaps you escaped the end quote?

create multi lined string literal - use """ ... """ or ''' ... '''
example -
print("""
The
World
""")

strings concatination = + 
strings repeat by using *

>>> hello = 4*"world"
>>> print(hello)
worldworldworldworld
>>>

Two or more string literals (i.e. the ones enclosed between quotes) next to each other are automatically concatenated.

'Py' 'thon'
'Python'


This only works with two literals though, not with variables or expressions:

prefix = 'Py'
prefix 'thon'  # can't concatenate a variable and a string literal
  File "<stdin>", line 1
    prefix 'thon'
           ^^^^^^
SyntaxError: invalid syntax
('un' * 3) 'ium'
  File "<stdin>", line 1
    ('un' * 3) 'ium'
               ^^^^^
SyntaxError: invalid syntax

If you want to concatenate variables or a variable and a literal, use +:
