# Mouse Control

All mouse functions share these common parameters:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `x`, `y` | int / tuple / str / None | `None` | Target coordinates. Accepts integers, `(x,y)` tuple, image filename, or `None` (stay in place) |
| `duration` | float | `0.0` | Seconds to animate movement (0 = instant) |
| `tween` | callable | `linear` | Easing function for animation (see [Tweening](tweening.md)) |
| `logScreenshot` | bool | `False` | Save a screenshot of this action |
| `_pause` | bool | `True` | Apply global `PAUSE` after execution |

---

## Position & Screen Info

### `position(x=None, y=None) → Point`
Returns the current mouse cursor position.  
`x` and `y` are optional overrides that replace the live reading.

```python
pos = pyautogui.position()
print(pos.x, pos.y)
```

### `size() → Size` / `resolution()`
Returns the screen dimensions as `Size(width, height)`.

```python
w, h = pyautogui.size()
```

### `onScreen(x, y=None) → bool`
Returns `True` if the given coordinates lie within the primary display.

```python
pyautogui.onScreen(100, 200)   # True
pyautogui.onScreen((100, 200)) # also True
```

---

## Movement

### `moveTo(x=None, y=None, duration=0.0, tween=linear, ...)`
Moves the mouse to an **absolute** screen position.

```python
pyautogui.moveTo(500, 300)                          # instant
pyautogui.moveTo(500, 300, duration=1.0)            # 1 second animation
pyautogui.moveTo(500, 300, duration=1.0, tween=pyautogui.easeInOutQuad)
```

### `moveRel(xOffset=None, yOffset=None, duration=0.0, tween=linear, ...)` / `move()`
Moves the mouse **relative** to its current position.  
Negative `xOffset` moves left; negative `yOffset` moves up.

```python
pyautogui.moveRel(-50, 0)   # move 50px left
pyautogui.move(0, 100)      # move 100px down
```

---

## Clicking

### `click(x=None, y=None, clicks=1, interval=0.0, button=PRIMARY, duration=0.0, ...)`
General-purpose click function.

| Parameter | Description |
|-----------|-------------|
| `clicks` | Number of clicks (default `1`) |
| `interval` | Seconds between consecutive clicks |
| `button` | `'left'`, `'right'`, `'middle'`, `'primary'`, `'secondary'`, or `1`/`2`/`3` |

```python
pyautogui.click()                         # left-click at current position
pyautogui.click(200, 300)                 # left-click at (200, 300)
pyautogui.click(200, 300, button='right') # right-click
pyautogui.click(clicks=3, interval=0.1)  # triple-click with delay
```

### `leftClick(x=None, y=None, ...)` 
Left-click shortcut. Equivalent to `click(..., button='left')`.

### `rightClick(x=None, y=None, ...)`
Right-click shortcut. Equivalent to `click(..., button='right')`.

### `middleClick(x=None, y=None, ...)`
Middle-click shortcut. Equivalent to `click(..., button='middle')`.

### `doubleClick(x=None, y=None, interval=0.0, button=LEFT, ...)`
Double-click. Equivalent to `click(..., clicks=2)`.

```python
pyautogui.doubleClick(400, 400)
```

### `tripleClick(x=None, y=None, interval=0.0, button=LEFT, ...)`
Triple-click. Useful for selecting a full line of text.

```python
pyautogui.tripleClick(400, 400)
```

### `mouseDown(x=None, y=None, button=PRIMARY, ...)`
Presses a mouse button **without** releasing it. Must be paired with `mouseUp()`.

### `mouseUp(x=None, y=None, button=PRIMARY, ...)`
Releases a previously pressed mouse button.

```python
pyautogui.mouseDown(button='left')
pyautogui.moveTo(300, 300, duration=0.5)
pyautogui.mouseUp(button='left')
```

---

## Dragging

### `dragTo(x=None, y=None, duration=0.0, tween=linear, button=PRIMARY, mouseDownUp=True, ...)`
Drags the mouse to an **absolute** position while holding a button.  
Set `mouseDownUp=False` if you manage `mouseDown()`/`mouseUp()` manually.

```python
pyautogui.dragTo(400, 400, duration=1.0, button='left')
```

### `dragRel(xOffset=0, yOffset=0, duration=0.0, tween=linear, button=PRIMARY, mouseDownUp=True, ...)` / `drag()`
Drags the mouse **relative** to its current position.

```python
pyautogui.drag(100, 0, duration=0.5)  # drag 100px to the right
```

---

## Scrolling

### `scroll(clicks, x=None, y=None, ...)`
Vertical scroll. Positive `clicks` scroll **up**; negative scroll **down**.

```python
pyautogui.scroll(3)    # scroll up 3 clicks
pyautogui.scroll(-5)   # scroll down 5 clicks
```

### `vscroll(clicks, x=None, y=None, ...)`
Explicit vertical scroll (primarily for Linux/X11).

### `hscroll(clicks, x=None, y=None, ...)`
Horizontal scroll (primarily for Linux/X11).

---

## Button Constants

| Constant | Value |
|----------|-------|
| `LEFT` | `'left'` |
| `MIDDLE` | `'middle'` |
| `RIGHT` | `'right'` |
| `PRIMARY` | `'primary'` (respects OS mouse-swap setting) |
| `SECONDARY` | `'secondary'` (respects OS mouse-swap setting) |
