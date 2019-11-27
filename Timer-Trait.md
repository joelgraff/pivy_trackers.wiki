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
Construct and initialize the class.

### add_timer()
  ```python
  add_timer(self, interval, data, callback=None, timer_id=None, start=True)
  ```
Adds a new timer to the tracker inheriting this trait.

Parameters:
* `interval` - A float indicating the number of seconds at which the timer will recur
* `data` - User data that will be passed back to the callback function
* `callback=None` - User-defined callback function.  If not supplied, the class static function is used, which may be overridden in the inheriting class

### finish()
  ```python
  finish(self)
  ```
Destruction and cleanup.

### remove_timer()
  ```python
  remove_timer(self, timer_id)
  ```
Remove an existing timer, deleting it from the `timers` dictionary.

* `timer_id` - The id of the timer.  If omitted, it is indexed with it's order in the dictionary.

### set_timer_interval()
  ```python
  set_timer_interval(self, timer_id, interval)
  ```
Set the interval at which a timer pops up.

* `timer_id` - The id of the timer as a string
* `interval` - The interval of recurrence in seconds.
### start_timer()
  ```python
  start_timer(self, timer_id)
  ```
Start / schedule a timer

* `timer_id` - The id of the timer as a string.

### stop_timer()
  ```python
  stop_timer(self, timer_id)
  ```
Stop / unschedule a timer

### timer_callback()
  ```python
  timer_callback(self, data, sensor)
  ```
Callback for the timer object.  May be overridden in the inheriting class.  Alternative methods may be used which include the `data` and `sensor` parameters

* `data` - The user-defined data.  This is always a reference to the Timer trait instance itself.  Access user defined data by calling `data.data`
* `sensor` - A reference to the Coin3D `SoTimerSensor` object instance.

* `timer_id` - The id of the timer as a string

# Example
  ```python
  import FreeCADGui as Gui

  from pivy import coin

  from pivy_trackers.trait.base import Base
  from pivy_trackers.trait.timer import Timer

  class MyTimerTracker(Base, Timer):

      def __init__(self):

          super().__init__('MyTimerTracker', Gui.ActiveDocument.ActiveView)

          self.insert_into_scenegraph(True)

      def on_insert(self):
          """
          Base callback method override, called after insert into scenegraph
          """

          self.add_timer(1.0, 'my timer data')

      def timer_callback(self, data, sensor):

          print('MyTimerTracker.timer_callback sensor data:', data.data)

  ```