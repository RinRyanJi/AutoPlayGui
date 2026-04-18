# Message Boxes

> Requires the **pymsgbox** package: `pip install pymsgbox`

Message box functions block execution until the user dismisses the dialog.

---

### `alert(text, title='', button='OK') → str`
Displays a simple alert dialog with a single button.  
Returns the label of the button clicked.

```python
pyautogui.alert('Task complete!')
pyautogui.alert('Something went wrong', title='Error', button='Close')
```

---

### `confirm(text, title='', buttons=['OK', 'Cancel']) → str`
Displays a confirmation dialog with customizable buttons.  
Returns the label of the button clicked.

```python
result = pyautogui.confirm('Delete this file?', title='Confirm', buttons=['Yes', 'No'])
if result == 'Yes':
    pass  # proceed
```

---

### `prompt(text, title='', default='') → str | None`
Displays an input dialog where the user can type a response.  
Returns the entered string, or `None` if the user cancels.

```python
name = pyautogui.prompt('Enter your name:', title='Input', default='Alice')
if name is not None:
    print(f'Hello, {name}')
```

---

### `password(text, title='', default='', mask='*') → str | None`
Displays a password input dialog where typed characters are masked.  
Returns the entered string, or `None` if the user cancels.

| Parameter | Description |
|-----------|-------------|
| `mask` | Character used to hide input (default `'*'`) |

```python
pwd = pyautogui.password('Enter password:', title='Auth')
```
