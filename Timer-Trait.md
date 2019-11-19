# Overview

The Timer trait provides recurring timers which may be hooked to a Python callback method for timed events or animation.

Unlike most other traits, the Timer trait does not have a graph structure

# API

## Dependencies

None

## Attributes

### timers
  ```python
  timers = {}
  ```
A dictionary of timers which have been created, keyed to their user-defined id.

## Methods

### __init__()
  ```python
    __init__(self)
  ```
Construct and initialize the class, setting default style values and creating the Style graph structure.

### finish()
  ```python
  finish(self)
  ```
Destruction and cleanup.

### set_style()
  ```python
    set_style(self, style=None, draw=None, color=None)
  ```
Apply `style` to the `draw` and `color` nodes.  If `style` is `None`, the style defined in `coin_style` is used.  If `active_style` is also the passed style, nothing is done.  If `draw` or `color` are defined, `style` is applied to those nodes.  Otherwise, the style is applied to the `style.draw` and `style.color` nodes.

# Example
  ```python

  from pivy_trackers.coin.coin_enums import NodeTypes as Nodes
  from pivy_trackers.coin.coin_styles import CoinStyles as Styles

  from pivy_trackers.trait.base import Base
  from pivy_trackers.trait.event import Event
  from pivy_trackers.trait.style import Style
  from pivy_trackers.trait.geometry import Geometry

  class my_tracker(Base, Event, Style, Geometry):

  def __init__(self):

      super().__init__(name='my_tracker', parent=None)

      #Add a mouse movement and button event callback,
      #creating a new `SoEventCallback` node automatically
      self.add_mouse_event(self.my_mouse_event)
      self.add_button_event(self.my_button_event)

      #Create some geometry
      self.geometry.add_node(Nodes.LINE_SET, 'my_marker')

      #Add a reference to the geometry for creating a path
     self.path_nodes.append(_marker)

      #Place the geometry at the origin
      self.geometry.set_coordinates([(0.0, 0.0, 0.0), (100.0, 100.0, 0.0)])

  def my_mouse_event(self, user_data, event_cb):

     #abort if the object is currently selected
     if self.active_style == Styles.DASHED:
         return

     #highlight if mouse moves over object, revert to default if not
     if self.mouse_state.component == self.name:
         self.set_style(Styles.SELECTED)
     else:
         self.set_style()

  def my_button_event(self, user_data, event_cb):
      
      #toggle selection styles
      if self.active_style == Styles.DASHED:
          self.set_style()
      else:
          self.set_style(Styles.DASHED)
  ```