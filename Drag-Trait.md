# Overview

The Drag trait provides dragging operations for a tracker.  Features include:

* Single / multiple object dragging
* Microdragging (`Shift` key) - Drag at one-tenth the movement of the cursor
* Rotation (`Alt` key) - Rotate about the tracker's center point

# API

## Prototypes

Drag defines prototypes implemented in the [Base](Base), [Select](Select), and [Event](Event) trait modules:

  ```python
  base = None
  name = ''
  mouse_state = None
  view_state = None
  select = None

  def is_selected(self)
  def add_mouse_event(self, callback)
  def add_button_event(self, callback)

  #prototype to be implemented by inheriting class
  def update_drag_center(self)
  ```

## Statics

### drag_tracker
  ```python
  drag_tracker = None
  ```
`drag_tracker` is a class-level static reference to an instance of the [DragTracker](DragTracker) class, a special class to be used specifically with the `Drag` trait class.

## Attributes

None

## Methods

### drag_mouse_event()
  ```python
  drag_mouse_event(self, user_data, event_cb)
  ```
`drag_mouse_event()` is a `SoLocation2` pathed event that is called to initiate dragging operations.  It is called only once at the start of a drag operation when a tracker is specifically picked with the mouse.

### drag_button_event()
  ```python
  drag_button_event(self, user_data, event_cb)
  ```
`drag_button_event()` is a `SoMouseButton` pathed event that is called at the end of a drag operation, before the `DragTracker` class event.

### finish()
  ```python
  finish(self)
  ```
Destruction and cleanup.

# Example

  ```python
  class MyDragTracker(Base, Style, Event, Select, Drag, Geometry):

  def __init__(self, point, name, parent, view=None):

    super().init(name=name, parent=parent, view=view)

    self.marker = self.geometry.add_node(Nodes.MARKER_SET, name)

    self.add_mouse_event(self.select_mouse_event)
    self.add_button_event(self.select_button_event)

    self.set_visibility()

    self.point = point
    self.update(point)

  def update_drag_center(self):
    return self.point
  ```