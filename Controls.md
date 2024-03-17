## Button

Standard button, takes `text` and `on_click` handler

```python
Button('Get Text', on_click=get_text_clicked)
```

## Label

Display some static text. Set text dynamically with `app.set_text('LABEL_NAME', 'NEW_TEXT')`

```python
Label('Text on the label')
```

## TextBox

TextBox let the user input some text. 


You can control its appearance and behavior via the arguments:
| Argument | Default Value | Usage |
| ------------- | ------------- | ------------- |
| value | "" | The default value of the TextBox |
| lines | 0 | How many lines of text can fit on the display size of the TextBox |
| password | False | Set true and user inputs will be displayed as "*" |
| scrollable | True | Whether the text is scrollable when they have too many lines, only works when lines is >0 |

<img width="416" alt="textbox-demo" src="https://github.com/bigeyex/tkkit/assets/760670/9f7a2e27-6f35-4576-9a6a-05bcbb12111a">

```python
TextBox(),
TextBox("Default Value"),
TextBox(lines=3),
```


## RadioButton

A list of options where user can only choose one from them.  
Radio Buttons with the same name form one group.
Use `app.get_value('name')` will get the value of the radio group, 
the value is by default the text on the radio, but you can pass another `value`
through the argument.

<img width="65" alt="radio-button" src="https://github.com/bigeyex/tkkit/assets/760670/59764a9b-8006-4327-9bfc-ac74d8ec38d2">

```python
RadioButton('Radio 1', name="radios", selected=True), # use selected=True to make the radio button selected by default
RadioButton('Radio 2', 'radio1', name="radios"), # pass a value argument to make the option has a value other than its label
RadioButton('Radio 3', name="radios"),
```

## CheckBox
A plain standard checkbox. use `app.get_value('name')` to get its value (True/False).
Make it selected by default with `checked=True`

```python
CheckBox('Checkbox One', name="check1", checked=True)
```

## ComboBox
Users can type in input, or pick one of the options from the dropdown.
Options are set with `values`, and the `selected` item is the default selected option.

<img width="124" alt="combobox" src="https://github.com/bigeyex/tkkit/assets/760670/5e885c65-f6e3-4f7a-bc78-e995e4abce4e">

```python
ComboBox(values=('uno', 'dos', 'tres'), selected='tres', on_change=combo_change, name="combo1")
```

## ListBox
Users can choose one or more items from the list.

| Argument | Default Value | Usage |
| ------------- | ------------- | ------------- |
| values | () | A tuple of options to select from |
| lines | 5 | How many lines of options can fit on the display size of the ListBox|
| multiple | False | Whether multiple options can be chosen, by dragging the mouse or holding ctrl key |
| on_change | None | The function to be called when an option is selected |

<img width="114" alt="listbox" src="https://github.com/bigeyex/tkkit/assets/760670/00703c31-c733-448d-9dac-49c8e854c3ad">


```python
ListBox(('first', 'second', 'third', '4th', '5th'), lines=3, name="listbox1", multiple=True, on_change=listbox_change)
```

## Slider
Display a slider for the user to pick a numeric value.

| Argument | Default Value | Usage |
| ------------- | ------------- | ------------- |
| min | 0 | value for the leftmost of the slider |
| max | 5 | value for the rightmost of the slider |
| on_change | None | Function called each time the value of the slider changes (because the user dragged the slider) |

<img width="81" alt="slider" src="https://github.com/bigeyex/tkkit/assets/760670/7a2e0c25-527d-4242-ace9-2ea78d092a00">

```python
Slider(name="slider1", on_change=slider_change)
```

## NumericUpDown
Input a number, or change it with the up down arrows.
Use `min` and `max` argument to set the acceptable range of the numeric value.

<img width="124" alt="numeric" src="https://github.com/bigeyex/tkkit/assets/760670/b2b8d60c-65d1-4946-93ce-dadcd29b39d1">

```python
NumericUpDown()
```

## ProgressBar
Display a progressBar, which you can set its value by `app.set_value('WIDGET_NAME', value)`

<img width="80" alt="progress" src="https://github.com/bigeyex/tkkit/assets/760670/d57d9a2e-efc7-4246-b162-214399426e7c">

```python
ProgressBar(name='progress1')
```

## GroupBox
Organize a group of controls together with this GroupBox.


<img width="444" alt="groupbox" src="https://github.com/bigeyex/tkkit/assets/760670/c7f7cfd9-0e5b-464f-83f7-8330bdd98efd">

```python
GroupBox('Group 1', [...List of controls within the group...])
```

## TabControl
Organize controls with tabs

<img width="131" alt="tab-control" src="https://github.com/bigeyex/tkkit/assets/760670/57630271-e7a3-4cb4-a249-c125b1c0ac6d">

```python
TabControl({
    'Main': [...Controls in the first tab...], 
    'Secondary': [...Controls in the second tab...]
    })
```

## PictureBox
Display an image.

```python
import tkinter as tk
from tkkit import *

photo = tk.PhotoImage(file='./examples/demo_image.png')
PictureBox(photo)
```

## FilePicker
Since file picking is so common in desktop tools, it is made as a widget in tkkit.

| Argument | Default Value | Usage |
| ------------- | ------------- | ------------- |
| text | Select File... | Text shown on the button. |
| filetypes | [('All files', '*.*')] | A list of file types acceptable in the file dialog |
| multiple | False | Whether the user can pick multiple files (by ctrl key or dragging a box) |
| dir | False | Whether the user can pick folders/directory. When dir=True, `filetypes` and `multiple` will be ignored |

<img width="225" alt="fileselect" src="https://github.com/bigeyex/tkkit/assets/760670/c9922704-82ab-4dcb-a4ea-9fb90fa6244c">

```python
FilePicker(multiple=True),
```
