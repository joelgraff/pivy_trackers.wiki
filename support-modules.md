# Overview

Support modules provide additional classes and functions that are used throughout pivy_trackers

# Modules

* [button_state](button_state) - Tracks the state of the mouse buttons.  Used by [mouse_state](mouse_state)
* [const](const) - Superclass to inherit for defining classes with constant behaviors
* [message_data](message_data) - Support class for passing messages between objects.  Used by [Message](message)
* [message_types](message_types) - Enumerants of types for inter-object messaging.  Used by [Message](message)
* [mouse_state](mouse_state) - Singleton-type class.  Tracks the state of the mouse.
* [publisher_events](publisher_events) - Deprecated.
* [singleton](singleton) - Metaclass for implementing singleton-type behaviors in classes.
* [todo](todo) - Reimplementation of the FreeCAD [DraftGui.todo](https://github.com/FreeCAD/FreeCAD/blob/master/src/Mod/Draft/DraftGui.py) class.
* [view_state](view_state) - Singleton class. State tracker to manage the application view.  (FreeCAD-specific)