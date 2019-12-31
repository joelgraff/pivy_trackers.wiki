# Overview

The GeometryTracker class is a basic tracker implementation for creating a fully-featured tracker.  The implementation is straightforward and is intended as a superclass for inheritance in a custom tracker which renders interactive 2D geometry in a view.

Refer to the diagram for the [GeometryTracker scenegraph structure](scenegraph#geometry-tracker-structure) for more information.

# API

## Dependencies
The GeometryTracker class inherits the [Base](Base-Trait), [Message](Message-Trait), [Style](Style-Trait),  [Geometry](Geometry-Trait), [Event](Event-Trait), [Pick](Pick-Trait), [Select](Select-Trait), and [Drag](Drag-Trait) trait classes.

## Attributes

### DragStyle
  ```python
  DragStyle = trait.enums.DragStyle
  ```
Indicates the drag style (the method by which the drag center point is determined) for the tracker.

## Methods

### __init__()
  ```python
  __init__(self, name, parent, view=None)
  ```
Constructor

### add_node_events()
  ```python
  add_node_events(self, node=None, add_callback=False, pathed=True)
  ```
Add `SoEventCallback` nodes and Select trait callback references to the graph.
Must be called by the inheriting class to enable node events.

### finish()
  ```python
  finish(self)
  ```
Destruction and cleanup.

Parameters:
* node - a reference to the geometry node.  Required if applying event pathing.
* add_callback - add a `SoEventCallback` node to the graph.  Useful only if a path is applied.
* pathed - Enforce event pathing.  Forced to true if `add_callback` is True.

### notify_geometry()
  ```python
  notify_geometry(self, message)
  ```
Override of `Message` trait class method.  Used to provide geometry update notifications for linked geometry.

### update()
  ```python
  update(self, coordinates, notify=True)
  ```
Updates the `SoCoordinate3` node using the passed coordinates.  Early termination if the passed coordinates are identical to those in the `SoCoordinate3`.  Also dispatches an update message if desired.

Parameters:
* `coordinates` - A list of world coordinates in tuple form.
* `notify` - Should update be dispatched as a message to registered subscribes?  Default True.

# Example

  ```python
  from pivy_trackers.trait.coin.coin_enums import NodeTypes as Nodes
  from pivy_trackers.geometry_tracker import GeometryTracker

  class MyGeometryTracker(GeometryTracker):

      def __init__(self, name, point):

          super().__init__(name=name, parent=parent)

          #build node structure for the tracker
          self.marker = self.geometry.add_node(Nodes.MARKER_SET, name)

          self.set_style()
          self.set_visibility(True)
          self.update(self.point)
  ```