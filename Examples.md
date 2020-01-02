# Overview

The `pivy_tracker.examples` module contains examples of pivy trackers designed for use in FreeCAD.  Each example contains a 'command' and 'task' class module which may be used directly in a FreeCAD Python workbench.  Simply import the 'command' module class into a workbench's `init_gui.py` file to begin testing with it.

Otherwise, the individual trackers themselves may be instanced directly from the Python console in FreeCAD, as noted in each example's documentation.

**note:** It may be necessary to "fit the view" (click the magnifying glass icon) to bring the tracker into view after generation.

# SelectDragTracker
  ```python
  pivy_trackers.examples.select_drag
  ```

The select_drag tracker demonstrates basic tracker highlighting, selection, and dragging using a simple box consisting of four unconnected markers and lines are created.  

<img src="images/select_drag_single.gif" alt="select drag">|
<img src="images/select_drag_multiple.gif" alt="multiple select drag">
:---:|:---:
|Single Select and Drag | Multiple Select and Drag|


Import it using the FreeCAD Python console:

  ```python
  from pivy_trackers.examples.select_drag.select_drag_tracker import SelectDragTracker
  tracker = SelectDragTracker(Gui.ActiveDocument.ActiveView)
  tracker.insert_into_scenegraph(True)
  ```

### Selection Controls:

* **Highlight:** Move the mouse on / off a visible element.
* **Single selection / deselection:** Left click on a visible element.
* **Multiple selection / deselection:** `Ctrl` + left click on a visible element.

### Dragging Controls:

* **Translation:** Left click (hold) and move the mouse
* **Rotation:** `Alt` + left click (hold) and move the mouse
* **Microdragging:** `Shift` + <`Alt` + > left click (hold) and move the mouse for 1/10th translation / rotation (UNIMPLEMENTED)

# SelectDragLinkedTracker

Similar to SelectDragTracker, SelectDragLinkedTracker demonstrates how to link trackers together such that changes in one will affect others.

<img src="images/select_drag_linked_single.gif" alt="select drag linked single">|
<img src="images/select_drag_linked_multiple.gif" alt="select drag linked multiple">
:---:|:---:
|Single Linked Select and Drag | Multiple Linked Select and Drag|


Import it using the FreeCAD Python console:

  ```python
  from pivy_trackers.examples.select_drag_linked.select_drag_linked_tracker import SelectDragLinkedTracker
  tracker = SelectDragLinkedTracker(Gui.ActiveDocument.ActiveView)
  tracker.insert_into_scenegraph(True)
  ```
# Other Examples

Other examples may be found in the Example section of the [Trackers](Modules#trackers) and [Traits](Modules#traits) classes documented in the [Module API](Modules).  Note that most examples found there are not self-contained and are, thus, not complete.