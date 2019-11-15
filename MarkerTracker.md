# Overview

The MarkerTracker class provides a fully-interactive single Marker (or series of markers).  If more than one marker is defined (i.e., multiple coordinates are specified), all markers are highlighted / selected as a group.

Refer to the diagram for the [MarkerTracker scenegraph structure](scenegraph#marker-tracker-structure) for more information.

# API

## Dependencies

The MarkerTracker Class inherits the [GeometryTracker](GeometryTracker) class.

## Attributes

### marker
  ```python
  marker = self.geometry.add_node(coin_enums.NodeTypes.MARKER_SET, name)
  ```
Reference to the `SoMarkerSet` node in the Geometry trait graph

### point
  ```python
  point = tuple()
  ```
Point (or list of points) in tuple form applied to the `geometry.coordinate` node

## Methods

### __init__()
  ```python
  __init__(self, name, point, parent)
  ```
Initialize the MarkerTracker class, defining the marker point(s), it's name, and parent node.
Also ensures marker node is visible, and style is set.

### finish()
  ```python
  finish(self)
  ```
Destruction and cleanup.

### notify_geometry()
  ```python
  notify_geometry(self, message)
  ```
Message notification callback for `MessageTypes.INTERNAL._GEOMETRY` messages.  If more than one coordinate is passed, only the first is used.  Coordinates must be world coordinates passed as a list of tuples.  Also handles updates from [LineTracker](LineTracker) objects to which the MarkerTracker is linked.

### notify_widget()
  ```python
  notify_widget(self, message)
  ```
Notification callback for messages of the type `MessageTypes.INTERNAL._WIDGET`.

### set_style()
  ```python
  set_style(self, style=None, draw=None, color=None)
  ```
Overload of `Style.set_style()`, setting the coin `SoMarkerSet.markerIndex` attribute according to the value specified in `style`

### update()
  ```python
  update(self, coordinates=None)
  ```
Update the coordinate values for the MarkerTracker graph

### update_drag_center()
  ```python
  update_drag_center(self)
  ```
Update the drag center point for the tracker when drag operations occur.  This is a callback which is passed to the internal [DragTracker](DragTracker) class when instanced.

# Example
**(requires FreeCAD-specific module dependencies)**

  ```python
  import FreeCADGui as Gui

  from pivy_trackers.tracker.context_tracker import ContextTracker
  from pivy_trackers.tracker.marker_tracker import MarkerTracker

  class MyMarkerTracker(ContextTracker):

      def __init__(self):

          super().__init__('MyMarkerTracker', Gui.ActiveDocument.ActiveView)

          self.marker_tracker = \
              MarkerTracker('mt', (0.0, 0.0, 0.0), self.base)

          self.set_visibility()
          self.insert_into_scenegraph(True)
  ```