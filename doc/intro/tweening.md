# Tweening / Easing Functions

Tweening functions control the **acceleration curve** of animated mouse movements. Pass them as the `tween` parameter to `moveTo()`, `moveRel()`, `dragTo()`, `dragRel()`, etc.

> Requires the **pytweening** package: `pip install pytweening`  
> A built-in `linear` fallback is always available.

---

## Usage

```python
import pyautogui

pyautogui.moveTo(500, 300, duration=1.0, tween=pyautogui.easeInOutQuad)
pyautogui.drag(200, 0, duration=2.0, tween=pyautogui.easeOutBounce)
```

---

## Available Tween Functions

All functions take a single `n` argument (progress `0.0` → `1.0`) and return the adjusted progress value.

### Linear (built-in)
| Function | Behavior |
|----------|----------|
| `linear` | Constant speed (default) |

### Quadratic
| Function | Behavior |
|----------|----------|
| `easeInQuad` | Slow start, accelerates |
| `easeOutQuad` | Fast start, decelerates |
| `easeInOutQuad` | Slow start and end, fast middle |

### Cubic
| Function | Behavior |
|----------|----------|
| `easeInCubic` | Stronger slow start |
| `easeOutCubic` | Stronger fast start |
| `easeInOutCubic` | Stronger ease in and out |

### Quartic
| Function | Behavior |
|----------|----------|
| `easeInQuart` | Very slow start |
| `easeOutQuart` | Very fast start |
| `easeInOutQuart` | Extreme ease in and out |

### Quintic
| Function | Behavior |
|----------|----------|
| `easeInQuint` | Extremely slow start |
| `easeOutQuint` | Extremely fast start |
| `easeInOutQuint` | Maximum ease in and out |

### Sinusoidal
| Function | Behavior |
|----------|----------|
| `easeInSine` | Gentle slow start |
| `easeOutSine` | Gentle slow end |
| `easeInOutSine` | Smooth S-curve |

### Exponential
| Function | Behavior |
|----------|----------|
| `easeInExpo` | Very sharp acceleration |
| `easeOutExpo` | Very sharp deceleration |
| `easeInOutExpo` | Sharp in and out |

### Circular
| Function | Behavior |
|----------|----------|
| `easeInCirc` | Circular acceleration |
| `easeOutCirc` | Circular deceleration |
| `easeInOutCirc` | Circular S-curve |

### Elastic
| Function | Behavior |
|----------|----------|
| `easeInElastic` | Rubbery overshoot at start |
| `easeOutElastic` | Rubbery overshoot at end |
| `easeInOutElastic` | Rubbery on both ends |

### Back (overshoot)
| Function | Behavior |
|----------|----------|
| `easeInBack` | Pulls back before moving |
| `easeOutBack` | Overshoots then settles |
| `easeInOutBack` | Pulls back and overshoots |

### Bounce
| Function | Behavior |
|----------|----------|
| `easeInBounce` | Bounces at the beginning |
| `easeOutBounce` | Bounces at the end |
| `easeInOutBounce` | Bounces on both ends |

---

## Custom Tween

Any function that accepts `n ∈ [0.0, 1.0]` and returns a float can be used:

```python
def myTween(n):
    return n ** 3  # cubic ease-in

pyautogui.moveTo(400, 400, duration=1.5, tween=myTween)
```
