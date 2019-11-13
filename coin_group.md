# Overview

The CoinGroup class provides a base scenegraph node structure for a pivy_tracker and/or a trait.

Refer to the [CoinGroup scenegraph structures](scenegraph) documentation for a visual description of the various structures.

# API

## Attributes

### callback
References a coin `SoEventCallback` node, if defined.

### color
References a coin `SoBaseColor` node, if defined.

### coordinate
References a coin `SoCoordinate3` node, if defined.

### draw_style
References a coin `SoDrawStyle` node, if defined.

### line_set
References a coin `SoLineSet` node, if defined.

### group
References a coin `SoGroup` node, if defined.

### marker_set
References a coin `SoMarkerSet` node, if defined.

### parent
References the graph parent into which the root of the graph is inserted.

If parent is of type `CoinGroup`, the root node is inserted as a child of the `parent.top` node.
Otherwise, parent must be of `SoGroup` type.

### picker
References a coin `SoPickStyle` node, if defined.

### root
References the graph root node.  The root node is the top-most node in the graph, typically an `SoSwitch`.

### switch
References the graph `SoSwitch` node, if defined.

### top
References the `top` group node for child node additions.  This is distinct from the `root` node where the CoinGroup
contains both a switch and / or a separator node.  In this case, `top` refers to the immediate child of `root`, rather
than `root` itself.

### transform
References a coin `SoTransform` node, if defined.

## Methods

### add_node()
  ```python
  add_node(self, node_class, name='')
  ```
Adds a node of the specified node class to the current CoinGroup graph using the provided name.
Name is appended to the end of the current group name, separated by a double underscore ('__')

Returns a reference to the new node.
* `node_class` - The class of node to add
* `name` - the node name.  If empty, the coin3D class name is used

### copy()
  ```python
  copy(self)
  ```
Returns a copy of the CoinGroup graph's `root` node

### dump()
  ```python
  dump(self)
  ```
Dumps the structure of the CoinGroup to the console, starting at the `root` node

### finalize()
  ```python
  finalize(self, parent=None):
  ```
Destroy the CoinGroup node graph.

* `parent` - the parent node.  Defaults to `self.parent`

### get_center()
  ```python
  get_center(self)
  ```
Returns the center of rotation for the group transform as a tuple

### get_rotation()
  ```python
  get_rotation(self)
  ```
Returns the axis and angle (radians) of rotation of the transform as `[tuple(), float]`

### get_translation()
  ```python
  get_translation(self)
  ```
Returns the translation for the group transform as a tuple

### insert_node()
  ```python
  insert_node(self, node, index=-1, parent=None)
  ```
Inserts a node into the graph.

* `node` - the node to insert, either a Coin3D `SoNode` or a `CoinGroup`
* `index` - the index position in which to insert the node.  -1 specifies the end of the list.
* `parent` - the node to act as parent.  Defaults to `self.top` if None

### is_visible()
  ```python
  is_visible(self)
  ```
Returns a boolean indicating whether or not the graph is visible

### remove_node()
  ```python
  remove_node(self, node)
  ```
Remove a node from the graph

* `node` - the node to remove

### set_center()
  ```python
  set_center(self, point)
  ```
Set the center point of the group `SoTransform` node.  

* `point` - Center point coordinate in tuple form.

### set_rotation()
  ```python
  set_rotation(self, angle, center=None)
  ```
Set the rotation angle of the group `SoTransform` node.  

* `Center` - Point of rotation as a tuple, uses existing if None.<br>
* `Angle` - Angle of rotation in radians.

### set_translation()
  ```python
  set_translation(self, point)
  ```
Set the translation of the group `SoTransform` node.
* `point` - Total translation expressed as a tuple.

### set_visibility()
  ```python
  set_visibility(self, visible=True)
  ```
Toggles the graph's visibility setting `self.switch.whichChild` to either 0 or -1.

# Example
  ```python
  from pivy_trackers.coin.coin_group import CoinGroup
  from pivy_trackers.coin.coin_enums import NodeTypes as Nodes

  group = CoinGroup(is_separator=True, is_switched=True, name='example_group1')
  group.add_node(Nodes.PICKER, 'picker')
  group.dump()
  ```