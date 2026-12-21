# Python Runner: Python Code Runner and Playground for Chrome

[![Chrome Web Store](https://img.shields.io/badge/Chrome_Web_Store-install_free-4285F4?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D1%82%D0%B8%D1%82%D1%8C-python-%D0%BE%D0%BD%D0%BB%D0%B0%D0%B9%D0%BD-p/lioibcedpohmlcepmignijeddplkejpo)
[![Offline](https://img.shields.io/badge/works_offline-blueviolet)]()

Python Runner is a free Python playground that opens in a Chrome tab. Paste code or drop a `.py` file, press Run and read the output. You don't need to install Python or sign up. CPython 3 (Pyodide) lives inside the extension with the full standard library, numpy and pandas, so your code never leaves your computer.

<p align="center">
  <img src="run-flow.png" alt="Python Runner: Python playground with code editor, Run button and output">
</p>

## What you can do with it

- Test a snippet from a tutorial, a chat or a GitHub issue before you use it.
- Use it as a Python sandbox to try an idea without touching your system Python.
- Check data with a few lines of pandas or numpy without creating a virtual environment.
- Test a regex or a date calculation**.
- Show code in class** on a computer where you can't install anything.
- Open a colleague's script and see what it prints.

## How to execute .py files without installing Python

1. **[Install Python Runner from the Chrome Web Store](https://chromewebstore.google.com/detail/%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D1%82%D0%B8%D1%82%D1%8C-python-%D0%BE%D0%BD%D0%BB%D0%B0%D0%B9%D0%BD-p/lioibcedpohmlcepmignijeddplkejpo).** It's free and takes one click.
2. **Pin the extension** and click its icon. The runner opens in its own tab.
3. **Drop your `.py` file** into the window, or paste the code.
4. **Press Run** or Ctrl+Enter. The output appears next to the editor.

<p align="center">
  <img src="step-1-2-pin.png" alt="Chrome Extensions menu: pin the Python code runner">
</p>

## Python script runner features

The editor highlights syntax, numbers the lines and indents for you. Press Run or Ctrl+Enter, and the output appears live, like in a Python shell. Errors come with a CPython traceback whose line numbers match your code. If a script asks for something with `input()`, type it in the stdin field. The Stop button halts even an infinite loop.

You can also select code on a web page, right-click it and choose "Run selected Python". Snippets you save stay on your device. There are light and dark themes.

## What this Python executor can run

| Works | Does not work |
|---|---|
| CPython 3 and the full standard library | Installing other packages with pip, such as `requests` |
| numpy and pandas, built in | Network access from your script |
| `input()` through the stdin field | matplotlib, turtle and other graphics |
| Whole `.py` files, top to bottom | Typing one line at a time, as in a REPL |
| Saved snippets | Files that persist after a restart |

## An online Python compiler alternative that works offline

A website that runs Python usually needs a connection, and many send your code to their server. Python Runner runs everything inside your browser, so it keeps running on a plane, behind a corporate firewall or with Wi-Fi turned off. Your work scripts, client data and unfinished homework stay with you.

## Python examples to try

Paste any of these into the runner and press Run.

**Ask for input**

```python
name = input("Your name: ")
print(f"Hello, {name}!")
```

Type your name in the stdin field first.

**Test a regular expression**

```python
import re

text = "Order 1532 shipped, order 1533 pending"
print(re.findall(r"\d+", text))  # ['1532', '1533']
```

**Count days between two dates**

```python
from datetime import date

print((date(2027, 1, 1) - date(2026, 12, 21)).days)  # 11
```

**Summarize data with pandas**

```python
import pandas as pd

sales = pd.DataFrame({"city": ["Boston", "Austin", "Boston"], "total": [120, 80, 200]})
print(sales.groupby("city")["total"].sum())
```

## Python Runner vs online code runner websites

| | Python Runner | Typical website |
|---|---|---|
| Works without internet | Yes | Usually no |
| Where your code runs | In your browser | Often on a server |
| Account | Not needed | Sometimes needed |
| Install extra packages | No | Some allow it |
| Charts and graphics | No | Some support them |

## When you need something else

The extension is made for running code quickly, not for building large projects. If you need extra packages, charts, network requests or a debugger, install Python on your computer or use a full IDE.

## FAQ

<details open>
<summary><b>Is this Python code runner free?</b></summary>

Yes. No account and no sign-in.

</details>

<details>
<summary><b>Do I need Python installed?</b></summary>

No. The interpreter is part of the extension.

</details>

<details>
<summary><b>Which Python version does it use?</b></summary>

CPython 3, compiled to WebAssembly with Pyodide.

</details>

<details>
<summary><b>Can I use numpy and pandas?</b></summary>

Yes, both are built in. You can't install other packages.

</details>

<details>
<summary><b>Does <code>input()</code> work?</b></summary>

Yes. Type the values in the stdin field.

</details>

<details>
<summary><b>Does it work offline?</b></summary>

Yes. The interpreter is stored inside the extension.

</details>

<details>
<summary><b>Where is my code stored?</b></summary>

On your device only. There is no server, analytics or tracking.

</details>

## Links

- **Install:** [Chrome Web Store](https://chromewebstore.google.com/detail/%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D1%82%D0%B8%D1%82%D1%8C-python-%D0%BE%D0%BD%D0%BB%D0%B0%D0%B9%D0%BD-p/lioibcedpohmlcepmignijeddplkejpo)
- **Privacy:** [privacy policy](https://pinwisp.com/python-runner/privacy/)
- **More free tools:** [pinwisp.com](https://pinwisp.com)

If Python Runner saved you a setup headache, a short review on the store page helps other people find it.
