type python in in linux
type py in windows

to quit interpreter
control + d in linux
control + z in windows

can also type quit() function

on some systems command line editing is not supported
check by type a word then moving cursor with arrow key

The interpreter operates somewhat like the Unix shell: when called with standard input connected to a tty device, it reads and executes commands interactively; when called with a file name argument or with a file as standard input, it reads and executes a script from that file.

### A bit of history

In the early days of computing, people didn't have monitors and keyboards. They used **teletypes**—machines that looked like typewriters. You typed commands on the keyboard, and the machine printed the computer's responses on paper.

Because Unix was developed during that era, the term **TTY** is still used even though we now use software terminals instead of physical teletypes.

---

### Today, a TTY is usually:

* **Windows:** Command Prompt, PowerShell, Windows Terminal
* **Linux:** GNOME Terminal, Konsole, xterm, or a virtual console
* **macOS:** Terminal.app or iTerm2

When you run:

```bash
python
```

your terminal is acting as a **TTY device**.

```
+----------------------+
| Terminal (TTY)       |
|                      |
| $ python             |
| >>> print("Hello")   |
| Hello                |
| >>>                  |
+----------------------+
```

Python knows you're typing interactively, so it shows the `>>>` prompt.

---

### What if stdin is **not** a TTY?

Suppose you run:

```bash
python hello.py
```

or

```bash
python < hello.py
```

or

```bash
cat hello.py | python
```

In these cases, Python's **standard input isn't coming from a keyboard**. It's coming from a file or another program, so there's no need to display the `>>>` prompt. Python just reads the code and executes it.

---

### How does Python know?

Operating systems provide a way for programs to ask:

> "Is my standard input connected to a terminal (TTY), or is it coming from somewhere else?"

In Python, you can check this yourself:

```python
import sys

print(sys.stdin.isatty())
```

* If you run it interactively:

```bash
$ python
>>> import sys
>>> sys.stdin.isatty()
True
```

* If you pipe input into it:

```bash
$ echo "hello" | python check.py
False
```

`isatty()` returns:

* `True` → input is coming from a terminal (TTY).
* `False` → input is coming from a file, pipe, or another non-interactive source.

another way of using python interpreter - 

python -c 'Commands separated by new line'

example - 

python -c 'print("Hello")
print("World")'

Some Python modules are also useful as scripts. These can be invoked using python -m module [arg] ..., which executes the source file for module as if you had spelled out its full name on the command line.

python -i

Normally, when a script finishes, Python exits.

Example:

# test.py

x = 10
y = 20

print(x + y)

Run:

python test.py

Output:

30

Python terminates.

The variables x and y disappear.

If you instead run:

python -i test.py

Output:

30
>>>

Notice the >>>.

Python executed the script and then stayed open in interactive mode.

Now you can inspect everything created by the script.

Example:

>>> x
10

>>> y
20

>>> x * y
200

The variables are still available because the interpreter didn't exit.

Argument Passing

When known to the interpreter, the script name and additional arguments thereafter are turned into a list of strings and assigned to the argv variable in the sys module. You can access this list by executing import sys. The length of the list is at least one; when no script and no arguments are given, sys.argv[0] is an empty string. When the script name is given as '-' (meaning standard input), sys.argv[0] is set to '-'. When -c command is used, sys.argv[0] is set to '-c'. When -m module is used, sys.argv[0] is set to the full name of the located module. Options found after -c command or -m module are not consumed by the Python interpreter’s option processing but left in sys.argv for the command or module to handle.

>>> world_flat = True
>>> if world_flat:
...     print("Don't Fall")
...
Don't Fall
>>>

here if we do shift+enter then interpreter will execute the line of code example 2 and throw an error.
to tell interpreter that wait for more line of code inside the system press enter, when you do that 3 >>> becomes 3 ...

By default, Python source files are treated as encoded in UTF-8. In that encoding, characters of most languages in the world can be used simultaneously in string literals, identifiers and comments — although the standard library only uses ASCII characters for identifiers, a convention that any portable code should follow. To display all these characters properly, your editor must recognize that the file is UTF-8, and it must use a font that supports all the characters in the file.


o declare an encoding other than the default one, a special comment line should be added as the first line of the file. The syntax is as follows:

# -*- coding: encoding -*-

where encoding is one of the valid codecs supported by Python.

For example, to declare that Windows-1252 encoding is to be used, the first line of your source code file should be:

# -*- coding: cp1252 -*-

