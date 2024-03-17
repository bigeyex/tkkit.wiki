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


## Read/Write values:

For example you have a TextBox, you can give it a name:
```
TextBox(name='textbox1')
```

Then you can read its value by `app.get_value('textbox1')` and `app.set_value('textbox1', 'new_value')`

For lables:
```
Label(name='my_label')
```

You can change its text by `app.set_text('my_label', 'new_text')` (the text of a lable is not a "value" as in a user's input)

## Handling events

If you want to run some code after a button is clicked, define a function:
```python
def on_button_click():
  print("the button is clicked")
```

Then pass it to `on_click` of a Button:
```python
Button("A Button", on_click=on_button_click)
```

## Change part of the screen

For example, your window has two columns:
```
window = Window([
    Row([
        Column([...content of the first column...], name="col1"), # give the first column a name "col1"
        Column([...content of the second column...])
    ])
])
```

Then for example when a button is clicked, you can swap the content of a column with other contents:
```
app.replace('col1', Column([...some new content...]))
```