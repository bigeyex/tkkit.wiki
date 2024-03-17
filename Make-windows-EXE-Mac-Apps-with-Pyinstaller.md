Tkapp apps can be made into standalone exe or Mac app easily with Pyinstaller. 
You can learn more about Pyinstaller at its [doc page](https://pyinstaller.org/en/stable/)

1. First, install pyinstaller:

```
pip install pyinstaller
```

2. Then package your app like:

```
pyinstaller ./examples/demo.py --onefile --windowed
```

Here, the `onefile` option makes the output a single file not a directory of dlls; and `windows` option hides the console window, 
since we are a window GUI application.



