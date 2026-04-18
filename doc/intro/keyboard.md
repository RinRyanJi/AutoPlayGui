# Keyboard Control

---

## Key Names

All keyboard functions accept **key name strings**. Single characters (`'a'`, `'1'`, `'!'`) are case-sensitive. Multi-character names are case-insensitive.

### Common Key Names

| Category | Key Names |
|----------|-----------|
| Letters | `'a'`–`'z'` |
| Digits | `'0'`–`'9'` |
| Function keys | `'f1'`–`'f24'` |
| Modifiers | `'shift'`, `'ctrl'`, `'alt'`, `'win'` (Windows), `'command'` (macOS) |
| Navigation | `'up'`, `'down'`, `'left'`, `'right'`, `'home'`, `'end'`, `'pageup'`, `'pagedown'` |
| Editing | `'enter'`, `'backspace'`, `'delete'`, `'insert'`, `'tab'`, `'esc'` |
| Lock keys | `'capslock'`, `'numlock'`, `'scrolllock'` |
| Media | `'volumeup'`, `'volumedown'`, `'volumemute'`, `'playpause'`, `'nexttrack'`, `'prevtrack'` |
| Browser | `'browserback'`, `'browserforward'`, `'browserhome'` |

Use `pyautogui.KEYBOARD_KEYS` for the full list (~200 keys).

### `isValidKey(key) → bool`
Returns `True` if the key name is recognized on the current platform.

```python
pyautogui.isValidKey('enter')  # True
pyautogui.isValidKey('xyz')    # False
```

---

## Basic Key Press

### `keyDown(key, ...)`
Presses and **holds** a key without releasing it.

```python
pyautogui.keyDown('shift')
```

### `keyUp(key, ...)`
Releases a held key.

```python
pyautogui.keyUp('shift')
```

### `press(keys, presses=1, interval=0.0, ...)`
Presses and releases one or more keys.

| Parameter | Description |
|-----------|-------------|
| `keys` | A single key name (str) or a list of key names |
| `presses` | How many times to repeat (default `1`) |
| `interval` | Seconds between presses (default `0.0`) |

```python
pyautogui.press('enter')
pyautogui.press('left', presses=3, interval=0.1)   # press left arrow 3 times
pyautogui.press(['left', 'left', 'right'])           # sequence of keys
```

---

## Shortcuts & Combinations

### `hotkey(*args, interval=0.0, ...)` / `shortcut()`
Presses keys in order, then releases them in **reverse order** — the standard way to trigger keyboard shortcuts.

```python
pyautogui.hotkey('ctrl', 'c')            # Copy
pyautogui.hotkey('ctrl', 'shift', 'esc') # Task Manager
pyautogui.hotkey('alt', 'f4')            # Close window
```

### `hold(keys, ...) → context manager`
Holds one or more keys down for the duration of a `with` block, then releases them automatically (even if an exception is raised).

```python
# Select 3 words with Shift+Ctrl+Right
with pyautogui.hold('shift'):
    pyautogui.press('right', presses=3)

# Hold multiple keys
with pyautogui.hold(['ctrl', 'shift']):
    pyautogui.press('t')  # reopen closed tab
```

---

## Text Entry

### `typewrite(message, interval=0.0, ...)` / `write()`
Types a string character by character. Each character is pressed and released individually.

> **Note:** `typewrite` only supports characters available on a standard keyboard. For Unicode or special symbols, use clipboard paste instead.

| Parameter | Description |
|-----------|-------------|
| `message` | A string or list of key names |
| `interval` | Seconds between keystrokes (default `0.0`) |

```python
pyautogui.write('Hello, World!')
pyautogui.write('Hello', interval=0.05)          # 50ms between keys
pyautogui.write(['h','e','l','l','o','enter'])   # list form with Enter
```

---

## Helper

### `isShiftCharacter(character) → bool`
Returns `True` if the character requires the Shift key to type (uppercase letters, `!`, `@`, `#`, etc.).

```python
pyautogui.isShiftCharacter('A')  # True
pyautogui.isShiftCharacter('a')  # False
pyautogui.isShiftCharacter('!')  # True
```
