# Overview

The LineTracker class provides a fully-interactive single Line (or series of lines).  If more than one line is defined (i.e., more than two coordinates or multiple coordinate sets are specified), all lines are highlighted / selected as a group.

Refer to the diagram for the [LineTracker scenegraph structure](scenegraph#line-tracker-structure) for more information.

# API 

## Dependencies

The LineTracker class inherits the [`GeometryTracker`](GeometryTracker) class.

## Attributes

### drag_style
  ```python
  drag_style = self.DragStyle.AVERAGE
  ```
Default method by which the drag style is computed in the [LineTracker.update_drag_center()](LineTracker#update_drag_center) callback.

### line
  ```python
  line = self.geometry.add_node(coin_enums.NodeTypes.LINE_SET, name)
  ```
Reference to the coin `SoLineSet` node

### linked_markers
  ```python
  linked_markers = {}
  ```
Stores references to markers linked to line points as a Python `dict`.  Format is `marker reference: index` where `index` is an integer indicating the coordinate index the marker updates in the `SoCoordinate3` node.

### points
  ```python
  points = points
  ```
A list of points (3-tuples) for the line definition.

## Methods

### __init__()
  ```python
  __init__(self, name, points, parent, view=None)
  ```
Initializes the [`LineTracker`](LineTracker), applying the list of points (in tuple form) to the underlying `SoCoordinate3` node.

### finish()
  ```python
  finish(self)
  ```
Destruction and cleanup.

### link_marker()
  ```python
  link_marker(self, marker, index)
  ```
Links a [MarkerTracker](MarkerTracker) to a line coordinate, updating that coordinate the line's `SoCoordinate3` node when the marker is updated.  A marker cannot be linked more than once.  The marker and line trackers are registered with each other, ensuring two-way communications using the [Message](Message-Trait) trait class.

### notify_geometry()
  ```python
  notify_geometry(self, message)
  ```
Notification callback for messages of the type `MessageTypes.INTERNAL._GEOMETRY`.  Incoming geometry updates must have the same number of coordinates as are currently defined in the LineTracker's `SoCoordinate3` node.  Updates from linked markers are also managed in this method.

### notify_widget()
  ```python
  notify_widget(self, message)
  ```
Notification callback for messages of the type `MessageTypes.INTERNAL._WIDGET`.

### update()
  ```python
  update(self, points)
  ```
Update the line coordinates with the passed list of points in tuple form.

### update_drag_center()
  ```python
  update_drag_center(self)
  ```
Update the drag center point for rotation based on the style specified in [drag_style](LineTracker#drag_style)

# Example
**(requires FreeCAD-specific module dependencies)**

  ```python
  import FreeCADGui as Gui

  from pivy_trackers.tracker.context_tracker import ContextTracker
  from pivy_trackers.tracker.line_tracker import LineTracker


  class MyLineTracker(ContextTracker):

      def __init__(self):

          super().__init__('MyLineTracker', Gui.ActiveDocument.ActiveView)

          self.line_tracker = \
              LineTracker('line_tracker', [(0.0, 0.0, 0.0), (100.0, 100.0, 0.0)], self.base)

          self.set_visibility()
          self.insert_into_scenegraph(True)
  ```