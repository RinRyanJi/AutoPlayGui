# Exceptions

---

### `PyAutoGUIException`
Base exception class for all AutoPlayGui errors. Catch this to handle any library error.

```python
try:
    pyautogui.click(button='invalid')
except pyautogui.PyAutoGUIException as e:
    print(e)
```

---

### `FailSafeException(PyAutoGUIException)`
Raised when the mouse cursor moves to a **failsafe corner** while `FAILSAFE = True`.

The default failsafe corners are the four corners of the primary screen.  
This lets you abort a runaway script by quickly throwing the mouse to any corner.

```python
try:
    while True:
        pyautogui.moveTo(500, 500)
except pyautogui.FailSafeException:
    print('Failsafe triggered — script aborted')
```

**Configuration:**
```python
pyautogui.FAILSAFE = False         # disable failsafe entirely (not recommended)
pyautogui.FAILSAFE_POINTS = [(0, 0)]  # only top-left corner triggers failsafe
```

---

### `ImageNotFoundException(PyAutoGUIException)`
Raised by image-location functions (`locateOnScreen`, `locateCenterOnScreen`, etc.) when the target image is not found on screen — **only when this behavior is enabled**.

By default, these functions return `None` on failure. Call `useImageNotFoundException(True)` to switch to raising this exception instead.

```python
pyautogui.useImageNotFoundException(True)

try:
    pyautogui.locateOnScreen('button.png')
except pyautogui.ImageNotFoundException:
    print('Button not found on screen')

# Revert to returning None:
pyautogui.useImageNotFoundException(False)
```
