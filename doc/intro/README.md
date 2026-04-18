# AutoPlayGui — Function Introduction

**Version:** 0.9.54  
**Platform:** Windows · macOS · Linux

AutoPlayGui (PyAutoGUI) is a cross-platform GUI automation library for programmatically controlling the mouse and keyboard.

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Configuration](#configuration)
3. [Mouse Control](mouse.md)
4. [Keyboard Control](keyboard.md)
5. [Screenshot & Image](screenshot.md)
6. [Message Boxes](msgbox.md)
7. [Window Management](window.md)
8. [Utilities](utilities.md)
9. [Mini-Language](minilang.md)
10. [Tweening / Easing](tweening.md)
11. [Exceptions](exceptions.md)

---

## Quick Start

```python
import pyautogui

# Move mouse to (100, 200) over 0.5 seconds
pyautogui.moveTo(100, 200, duration=0.5)

# Click
pyautogui.click()

# Type text
pyautogui.write('Hello, World!', interval=0.05)

# Press a hotkey
pyautogui.hotkey('ctrl', 'c')

# Take a screenshot
img = pyautogui.screenshot()
```

---

## Configuration

Global constants that control runtime behavior.

| Constant | Type | Default | Description |
|----------|------|---------|-------------|
| `PAUSE` | float | `0.1` | Seconds to pause after every public function call |
| `FAILSAFE` | bool | `True` | Move mouse to a corner to abort the script |
| `FAILSAFE_POINTS` | list | `[(0,0),…]` | Screen corners that trigger the failsafe |
| `MINIMUM_DURATION` | float | `0.1` | Minimum seconds for animated mouse movement |
| `MINIMUM_SLEEP` | float | `0.05` | Minimum sleep between animation steps |
| `DARWIN_CATCH_UP_TIME` | float | `0.01` | Extra delay for macOS system sync |
| `LOG_SCREENSHOTS` | bool | `False` | Save a screenshot on each function call |
| `LOG_SCREENSHOTS_LIMIT` | int | `10` | Maximum number of logged screenshots to keep |

```python
pyautogui.PAUSE = 0.25      # slow down all actions
pyautogui.FAILSAFE = False  # disable failsafe (not recommended)
```
