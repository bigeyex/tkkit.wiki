tkkit, or tkinter kit, is a tkinter wrapper that saves your time on making desktop UI in Python.

## Installation
```
pip install tkkit
```
That's all. Tkkit doesn't depend on any package else than tkinter, which comes with Python by default.


## Quickstart
The following program, will render a simple window:

<img width="246" alt="simple application" src="https://github.com/bigeyex/tkkit/assets/760670/8f75b3d6-f196-4b7c-bfc9-4497a66f51aa">

```python
from tkkit import *

app = TKApp('My App')

window = Window([                                   # the title of the app will be "My App"
    Row([Button('First Button'),                    # the first row, has two buttons
         Button('Second Button')]),
    Row([
        Column([TextBox(""), Label('A label')]),    # the second row has two columns 
        Column([
            ProgressBar(value=50),
            CheckBox('Checkbox One'),
            RadioButton('Radio 1', name="radios"),
            RadioButton('Radio 2', name="radios"),
            RadioButton('Radio 3', name="radios"),
        ]),
    ])
])

app.show(window)                                    # use show to display the window to the screen
app.run()                                           # don't forget call app.run() at the end.
```
