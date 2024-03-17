## Width and Height

You may pass additional tkinter widget arguments, like `width` and `height`, in tkkit:
```python
PictureBox(photo, width=50),
```

## Row and Column

Tkkit use a row and column layout: a row has several columns (which can also have rows inside).
Columns are stacked horizontally while rows vertically. In fact, `Window()` is just an alias of `Column()`.

Size of rows and columns are calculated automatically. But for example if you want a column to have a fixed width, 
you may give it a fixed width and set `expand=False`:

```python
Column([...children of the column...], expand=False, width=50)
```

## Paddings and Gaps

`padding` can be set to every component. It could be a number, indicating a uniform padding in all four directions, or a tuple of two numbers,
specifying the padding in Y and X axis.

```python
Button('Three', padding=25)
Button('Three', padding=(5, 15))
```

`gap` applies on `Column` or `Row`. It's the spacing between the components inside the `Column` or `Row`.
In fact, have of the `gap` value is added to the components inside the `Column` or `Row`.


```python
Column([...content of column...], gap=5)
```