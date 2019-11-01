# Overview

The DragTracker class is a special tracker intended to be used in conjunction with the [Drag](Drag) Trait.  The use of a tracker as a child object of a trait does violate the design intent of Trackers and Traits, as Traits are intended to be 'atomic' features of Trackers.

However, due to the special nature of dragging operations, and to implement dragging as a trait, this implementation is necessary.

The DragTracker is somewhat complex and generates it's own graph which is manipulated strictly during dragging operations.  Trackers to be dragged append copies of their graphs to the DragTracker graph to enable transformation of multiple trackers with a single transform node.  The efficiency of this structure is necessary to help maintain responsiveness during user dragging operations.  Thus, dragging operations have no effect on trackers themselves, as only copies of their graphs are used.  Tracker positions are updated at the end of drag operations.

The DragTracker not only provides transformations for entire selected trackers, but also parts of them.  A tracker graph may be passed to the DragTracker as a 'partial' drag, meaning only one or certain visible elements of the graph will be changed as a result of the drag operation.  This is accomplished by also passing a list of indices for those coordinates which are to be manipulated by the drag operation.

The mouse movement event (`SoLocation2` class) is sunk by the DragTracker class during drag operations.  This ensures mouse movements intended for dragging do not trigger other behaviors, like element highlighting.

Refer to the diagram for the [DragTracker scenegraph structure] for more information.

# API

## Dependencies

The DragTracker class inherits the [Base](base), [Style](Style), [Event](Event), [Pick](Pick), [Geometry](Geometry), and [Singleton](Singleton) classes.

## Attributes

### angle
  ```python
  angle = 0.0
  ```
Angle of drag rotation as a bearing from the positive Y axis in radians.

### drag
  ```python
  drag = CoinGroup(is_switched=True, is_separated=True, parent=self.base, name='drag_tracker')
  ```
CoinGroup which provides the base graph structure for the drag graph

### drag.full
  ```python
  drag.full = CoinGroup(is_switched=True, is_separated=True, parent=self.drag, name='drag_tracker_full')
  ```
CoinGroup which provides the subgraph for tracker geometry which is entirely transformed by drag operations

### drag.full.group
  ```python
  drag.full.group = drag.full.add_node(coin_enums.NodeTypes.GROUP, 'group')
  ```
Group node which contains copies of tracker graphs for full dragging visualization

### drag.full.transform
  ```python
  drag.full.transform = self.drag.full.add_node(coin_enums.NodeTypes.TRANSFORM, 'transform')
  ```
Transform node which applies to fully-dragged tracker geometry

### drag.part
  ```python
  drag.part = CoinGroup(is_switched=true, is_separated=True, parent=self.drag, name='drag_tracker_part')
  ```
CoinGroup which provides the subgraph for tracker geometry which is only partially-transformed by drag operations

### drag_center
  ```python
  drag_center = (0.0, 0.0, 0.0)
  ```
Center point of the drag operation for rotation.  Updated via the inheriting class's `update_drag_center()` callback.

### dragging
  ```python
  dragging = False
  ```
Flag to indicate the DragTracker instance is currently in a dragging operation

### is_rotating
  ```python
  is_rotating = False
  ```
Flag to indicate whether or not a drag rotation operation is occuring.

### partial_nodes
  ```python
  partial_nodes = []
  ```
List of nodes which are partially dragged

### partial_indices
  ```python
  partial_indices = {}
  ```
Dict of coordinate indices updated by dragging operations, keyed to their respective nodes.

### rotation
  ```python
  rotation = 0.0
  ```
Cumulative rotation of the dragging operation in radians

### update_center_fn
  ```python
  update_center_fn = lambda: print('update_center_fn')
  ```
Reference to the `update_drag_center()` callback of the tracker class inheriting the `Drag` trait class.

## Methods

### __init__()
  ```python
  __init__(self, parent)
  ```
Constructor

### drag_button_event()
  ```python
  drag_button_event(self, user_data, event_cb)
  ```
DragTracker `SoMouseButton` event callback

### drag_mouse_event()
  ```python
  drag_mouse_event(self, user_data, event_cb)
  ```
DragTracker `SoLocation2` event callback

### finish()
  ```python
  finish(self)
  ```
Destruction and cleanup.

### insert_full_drag()
  ```python
  insert_full_drag(self, node)
  ```
Inserts a graph with the root at `node` into the full drag graph (`drag.full.top`) of the DragTracker

`node` - root node of the graph to be inserted

### insert_partial_drag()
  ```python
  insert_partial_drag(self, node, indices)
  ```
Inserts a graph with the root at `node` into the partial drag graph (`drag.part.top`) of the DragTracker

`node` - root node of the graph to be inserted
`indices` - list of coordinate indices to be updated by drag operations

### rotate()
  ```python
  rotate(self, center_coord, radius_coord, micro)
  ```
Apply a rotation to the transform node as the angle between the vector defined by `center_coord` and `radius_coord` and the +Y axis.

`start_coord` - The starting coordinate of the rotation radius vector as a tuple
`end_coord` = The ending coordinate of the rotation radius vector as a tuple
`micro` = flag indicating a micro-rotation, at 1/10th the total value

### translate()
  ```python
  translate(self, start_coord, end_coord, micro)
  ```
Apply a translation to the transform node as the different between `start_coord` and `end_coord`

`start_coord` - The starting coordinate of the translation as a tuple
`end_coord` = The ending coordinate of the translation as a tuple
`micro` = flag indicating a micro-translation, at 1/10th the total value

# Example

The DragTracker class is not intended to be instanced apart from the Drag class
