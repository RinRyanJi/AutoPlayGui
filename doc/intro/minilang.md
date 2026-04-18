# Mini-Language (run command)

The `run()` function accepts a compact string syntax for scripting sequences of GUI actions without writing full Python.

---

### `run(commandStr)`

Executes the command string. Whitespace is ignored. Commands are case-sensitive (lowercase).

```python
pyautogui.run('c g+100,0 c')  # click, move right 100px, click
```

---

## Command Reference

| Command | Description | Example |
|---------|-------------|---------|
| `c` | Left-click (PRIMARY button) | `c` |
| `l` | Left-click | `l` |
| `m` | Middle-click | `m` |
| `r` | Right-click | `r` |
| `su` | Scroll up 1 click | `su` |
| `sd` | Scroll down 1 click | `sd` |
| `ss` | Take a screenshot | `ss` |
| `gX,Y` | `moveTo(X, Y)` — move to absolute coordinates | `g500,300` |
| `g+X,+Y` | `move(X, Y)` — move relative (use `-` for negative) | `g+50,-10` |
| `dX,Y` | `dragTo(X, Y)` — drag to absolute coordinates | `d200,400` |
| `d+X,+Y` | `drag(X, Y)` — drag relative | `d+100,0` |
| `k'key'` | `press('key')` — press a keyboard key | `k'enter'` |
| `w'text'` | `write('text')` — type text | `w'hello'` |
| `h'k1,k2'` | `hotkey(k1, k2, …)` — keyboard shortcut | `h'ctrl,c'` |
| `a'msg'` | `alert('msg')` — show alert box | `a'Done!'` |
| `sN` | `sleep(N)` — pause N seconds | `s2` |
| `pN` | Set `PAUSE = N` for remaining commands | `p0.5` |
| `fN(cmds)` | Repeat `cmds` N times (loop) | `f3(c s1)` |

---

## Examples

```python
# Double-click, wait 1 second, type text, press Enter
pyautogui.run("c c s1 w'Hello World' k'enter'")

# Move to (800, 400), right-click
pyautogui.run("g800,400 r")

# Drag from current position 200px right
pyautogui.run("d+200,0")

# Press Ctrl+S to save
pyautogui.run("h'ctrl,s'")

# Repeat a click 5 times with 0.5s pause between each
pyautogui.run("f5(c s0.5)")

# Take 3 screenshots
pyautogui.run("ss ss ss")
```

---

## Notes

- Coordinates with `+`/`-` prefix are **relative**; bare numbers are **absolute**.
- The `p` command sets `PAUSE` only for the duration of the `run()` call; the original value is restored afterward.
- Nested loops (`fN(fM(...))`) are supported.
