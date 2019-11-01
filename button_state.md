# Overview

ButtonState is a support class for MouseState, tracking the state of mouse buttons.

# API

## Attributes

### pressed

  ```python
  pressed = False
  ```
Sets / returns state of button press

### screen_position
  ```python
  screen_position = ()
  ```
2-Tuple describing the screen position in pixels of the last button press

### world_position
  ```python
  world_position = ()
  ```
3-Tuple describing the position in document units of the last button press

### dragging
  ```python
  dragging = False
  ```
Flag indicating whether the button has been depressed as a part of a dragging operation

### drag_start
  ```python
  drag_start = ()
  ```
Tuple indicating the start of the drag operation in world coordinates.

## Methods

### __init__()
  ```python
  __init__(self)
  ```
Provides attribute initial values

### finish()
  ```python
  finish(self)
  ```
Destruction and cleanup.

### reset()
  ```python
  reset(self)
  ```
Resets the button values by calling __init__()

# Example
```python
  from pivy_trackers.support.button_state import ButtonState

  button = ButtonState()
  button.pressed = True
```