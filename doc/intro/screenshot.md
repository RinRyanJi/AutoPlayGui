# Screenshot & Image Recognition

> Requires the **pyscreeze** package: `pip install pyscreeze`  
> For `confidence` matching, also install **opencv-python**: `pip install opencv-python`

---

## Capturing the Screen

### `screenshot(filename=None) → PIL.Image`
Captures the entire screen and returns a PIL `Image` object.  
If `filename` is provided, the image is also saved to disk.

```python
img = pyautogui.screenshot()
img.save('screen.png')

# Or save directly:
pyautogui.screenshot('screen.png')
```

---

## Locating Images on Screen

### `locateOnScreen(image, confidence=0.999, grayscale=None) → Box | None`
Searches the current screen for `image` and returns its bounding box `(left, top, width, height)`.  
Returns `None` if not found (or raises `ImageNotFoundException` if enabled).

```python
box = pyautogui.locateOnScreen('button.png')
if box:
    print(box.left, box.top, box.width, box.height)
```

### `locateCenterOnScreen(image, confidence=0.999, grayscale=None) → Point | None`
Same as `locateOnScreen` but returns the **center** `(x, y)` of the match.

```python
point = pyautogui.locateCenterOnScreen('button.png')
if point:
    pyautogui.click(point)
```

### `locateAllOnScreen(image, confidence=0.999, grayscale=None) → Generator[Box]`
Returns a generator yielding all matches of `image` on screen.

```python
for box in pyautogui.locateAllOnScreen('icon.png'):
    pyautogui.click(pyautogui.center(box))
```

---

## Locating Images Within Images

### `locate(needleImage, haystackImage, confidence=0.999, grayscale=None) → Box | None`
Finds `needleImage` inside `haystackImage` (both can be filenames or PIL Images).

```python
haystack = pyautogui.screenshot()
box = pyautogui.locate('button.png', haystack)
```

### `locateAll(needleImage, haystackImage, confidence=0.999, grayscale=None) → Generator[Box]`
Returns all matches of `needleImage` within `haystackImage`.

---

## Window Image Location

### `locateOnWindow(image, confidence=0.999, grayscale=None) → Box | None`
Finds `image` within the active window rather than the full screen.

---

## Coordinate Helpers

### `center(region) → Point`
Returns the center `(x, y)` of a bounding box region.

```python
box = pyautogui.locateOnScreen('icon.png')
x, y = pyautogui.center(box)
```

---

## Pixel Color

### `pixel(x, y) → tuple`
Returns the RGB color of the pixel at `(x, y)`.  
On macOS, returns an RGBA tuple.

```python
r, g, b = pyautogui.pixel(100, 200)
```

### `pixelMatchesColor(x, y, expectedRGB, tolerance=0) → bool`
Returns `True` if the pixel at `(x, y)` matches `expectedRGB` within `tolerance`.

```python
if pyautogui.pixelMatchesColor(100, 200, (255, 0, 0)):
    print('Red pixel found')

# With tolerance:
pyautogui.pixelMatchesColor(100, 200, (255, 0, 0), tolerance=10)
```

---

## Exception Control

### `useImageNotFoundException(value=None)`
When called with `True`, image-location functions raise `ImageNotFoundException` instead of returning `None` when no match is found.

```python
pyautogui.useImageNotFoundException(True)

try:
    pyautogui.locateOnScreen('missing.png')
except pyautogui.ImageNotFoundException:
    print('Image not found')
```

---

## Confidence Matching

Set `confidence` between `0.0` and `1.0` (requires OpenCV):

```python
# Accept an 85% visual match
box = pyautogui.locateOnScreen('button.png', confidence=0.85)
```
