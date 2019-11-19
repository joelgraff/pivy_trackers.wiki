# Overview

The Base trait provides common core features for other traits.  These features include [Publish](Publish-Trait) / [Subscribe](Subscribe-Trait) traits, initialization of the [ViewState](view_state) and [MouseState](mouse_state) singletons, and scenegraph node management convenience wrappers

Refer to the diagram for the [Base scenegraph structure](scenegraph#base-structure) for more information.

# API

## Dependencies

The Base Trait inherits the [Publish](Publish-Trait) and [Subscribe](Subscribe-Trait) traits.

## Prototypes

None

## Static Attributes

### view_state
  ```python
  view_state = ViewState()
  ```
Provides access to the ViewState singleton in the view_state module

### mouse_state
  ```python
  mouse_state = MouseState()
  ```
Provides access to the MouseState singleton in the mouse_state module

## Static Methods

### init_graph()
  ```python
  init_graph(is_switched=True, is_separated=True, switch_first=True)
  ```
Sets flags which determine the initial structure of a [CoinGroup](coin_group) object.  Used by trackers to initialize the base coin group in custom configurations

### on_insert()
  ```python
  on_insert()
  ```
Overrideable static callback which provides a guaranteed point at which the tracker graph has been added to the scenegraph.  Used by the [Timer trait](Timer-Trait) to schedule Coin3D sensors.  Triggered from [insert_into_scenegraph()](Base-Trait#insert_into_scenegraph).

## Attributes

### base
  ```python
  base = CoinGroup(
         is_separator=True, is_switched=True,
         name=self.name + '_base', parent=parent)
  ```
Default [scenegraph node structure](scenegraph#base-structure)

### name
  ```python
  base.name = self.names[0]
  ```
The tracker name derived from `base.names`

### names
  ```python
  base.names = name.split('.')[::-1]
  ```
List of names used to name the tracker.  Names is typically composed of three elements:  Document name, object name, and tracker name, separated by periods.  Document and Object names are names for the parent document and object, which are needed by the Select trait (specifically, the FreeCAD coin3D class `FCSelection`).  Thus, when defining the base node, pass the name parameter as:

    'document_name.object_name.tracker_name'

The last name is always the tracker name, regardless of how many names are passed.  Name order is reversed in the list after parsing.

### path_node
  ```python
  path_node = None
  ```
Node to be assigned by the [Select trait](Select-trait) for path-constrained events.  This is used to ensure input events do not trigger callbacks unless a specific node is picked.

### sg_root
  ```python
  base.sg_root = self.view_state.sg_root
  ```
The root node of the entire scenegraph structure.  Also exposed in the `ViewState` class as `ViewState().sg_root`

### transform
  ```python
  transform = base.add_node(Nodes.TRANSFORM, 'Transform')
  ```
Reference to a coin `SoTransformNode` at the top of the node structure.  Useful for applying transformations to all geometry.

### top, root
  ```python
  top = base.top
  root = base.root
  ```
Convenience attributes for access to the top / root nodes of the [CoinGroup](coin_group) structure referenced by the 'base' attribute.

## Methods

### __init__()
  ```python
  __init__(self, name, parent=None)
  ```
Class constructor.  Requires `name` as a string.  Names may have up to three parts, delimited by a period (.).  The last name is considered the name for the tracker object itself.  Optional `parent` is passed to the underlying [CoinGroup](coin_group) instance.

### finish()
  ```python
  finish(self)
  ```
Destruction and cleanup.

### insert_into_scenegraph()
  ```python
  self.insert_into_scenegraph(self, verbose=False)
  ```
Insert the base node into the scenegraph

**verbose** - Boolean (False).  Indicates whether or not the scenegraph node structure should be dumped to the console.

Insertion into an active scenegraph needs to occur outside of scenegraph traversals.  To accomplish this, the [todo] class is employed.  The internal function [_do_insert](Base-Trait#_do_insert) is passed as the function to call for insertion.

### _do_insert()
  ```python
  self._do_insert(self)
  ```
Callback for 'todo.delay' method used in 'insert_into_scenegraph'.  In this method, the root node of the CoinGroup created for the base trait is inserted as an immediate child of the scenegraph root.  [Event](Event-Trait) pathing is also triggered, establishing paths for specified geometry and their corresponding SoEventCallback nodes.

### copy()
  ```python
  self.copy()
  ```
Wrapper for [CoinGroup.copy()](coin_group#copy).  Copies a graph structure.

### insert_group()
  ```python
  self.insert_group(self, coin_group)
  ```
Wrapper for [CoinGroup.insert_group()](coin_group#insert_group). Inserts the graph of a CoinGroup as a child of the current graph.

### is_visible()
  ```python
  self.is_visible(self)
  ```
Wrapper for [CoinGroup.is_visible()](coin_group#is_visible).  Returns True / False indicating graph visibility for graphs with a `SoSwitch` node.

### set_visibility()
  ```python
  self.set_visibility(self, visible=True)
  ```
Wrapper for [CoinGroup.set_visibility()](coin_group#set_visibility).  Enables / disables visibility for graphs with a `SoSwitch` node.

### transform_points()
  ```python
  transform_points(self, points, node)
  ```
Transform a list / tuple of 3D coordinates in tuple form by the transformation applied to the passed node.
## Example

Create an instance of the Base trait class, defining it's name and inserting it into the scenegraph
  ```python
  from pivy_trackers.base import Base

  def base_trait_example():

      #Create the Base trait class instance
      base_trait = Base(name='DocumentName.ObjectName.MyTracker')

      #set the trait visibility
      base_trait.set_visibility(False)

      #insert the graph into the main scenegraph
      base_trait.insert_into_scenegraph()
  ```