# Utilities

---

### `sleep(seconds)`
Pauses execution for the given number of seconds. Thin wrapper around `time.sleep()`.

```python
pyautogui.sleep(2.5)
```

---

### `countdown(seconds)`
Prints a countdown to the terminal, one number per second.

```python
pyautogui.countdown(5)  # prints: 5 4 3 2 1
```

---

### `mouseInfo()`
Launches the interactive **MouseInfo** GUI tool (requires `pip install mouseinfo`).  
Displays real-time mouse coordinates and the RGB color of the pixel under the cursor.  
Blocks until the window is closed.

```python
pyautogui.mouseInfo()
```

---

### `displayMousePosition(xOffset=0, yOffset=0)`
Prints live mouse position and pixel color to the terminal.  
Press `Ctrl+C` to exit.

| Parameter | Description |
|-----------|-------------|
| `xOffset` | Added to the displayed x-coordinate |
| `yOffset` | Added to the displayed y-coordinate |

```python
pyautogui.displayMousePosition()
# or run from command line:
# python -m pyautogui
```

> **Note:** Pixel color display requires Windows or Linux. macOS shows `NaN` for color values.

---

### `failSafeCheck()`
Manually checks if the mouse cursor is in a failsafe corner and raises `FailSafeException` if so. Called automatically by all public functions when `FAILSAFE = True`.

```python
pyautogui.failSafeCheck()
```

---

### `printInfo(dontPrint=False) → str | None`
Prints system and PyAutoGUI environment information.  
Pass `dontPrint=True` to return the info as a string instead.

```python
pyautogui.printInfo()

info = pyautogui.printInfo(dontPrint=True)
```

Output includes: platform, Python version, PyAutoGUI version, executable path, screen resolution, and timestamp.

---

### `getInfo() → tuple`
Returns environment info as a tuple without printing.

```python
platform, py_ver, pg_ver, exe, screen_size, timestamp = pyautogui.getInfo()
```

---

### `getPointOnLine(x1, y1, x2, y2, n) → tuple`
Calculates a point along the line segment from `(x1, y1)` to `(x2, y2)`.  
`n` is a progress value between `0.0` (start) and `1.0` (end).

```python
x, y = pyautogui.getPointOnLine(0, 0, 100, 100, 0.5)
# x=50, y=50 (midpoint)
```
