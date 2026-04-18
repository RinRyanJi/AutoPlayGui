# Window Management

> **Windows only.** Requires the **pygetwindow** package: `pip install pygetwindow`

---

### `getActiveWindow() → Window`
Returns the currently focused window as a `Window` object.

```python
win = pyautogui.getActiveWindow()
print(win.title, win.left, win.top, win.width, win.height)
```

---

### `getActiveWindowTitle() → str`
Returns the title bar text of the currently focused window.

```python
title = pyautogui.getActiveWindowTitle()
```

---

### `getWindowsAt(x, y) → list[Window]`
Returns all windows whose area contains the screen coordinates `(x, y)`.

```python
windows = pyautogui.getWindowsAt(500, 300)
```

---

### `getWindowsWithTitle(title) → list[Window]`
Returns all windows whose title contains the given string (partial match).

```python
windows = pyautogui.getWindowsWithTitle('Notepad')
for win in windows:
    print(win.title)
```

---

### `getAllWindows() → list[Window]`
Returns all currently open windows.

```python
for win in pyautogui.getAllWindows():
    print(win.title)
```

---

### `getAllTitles() → list[str]`
Returns the title strings of all open windows.

```python
titles = pyautogui.getAllTitles()
```

---

## Window Object Properties

A `Window` object (from pygetwindow) exposes:

| Property | Description |
|----------|-------------|
| `.title` | Window title text |
| `.left` | Left edge x-coordinate |
| `.top` | Top edge y-coordinate |
| `.width` | Window width in pixels |
| `.height` | Window height in pixels |
| `.right` | Right edge x-coordinate |
| `.bottom` | Bottom edge y-coordinate |
| `.box` | `(left, top, width, height)` tuple |
