# Overview

TimerSensor is a child class which serves the [Timer trait](Timer-Trait) class.  It inherits the Coin3D `SoTimerSensor`class, providing additional attributes and initialization code

# API

## Dependencies

Inherits `SoTimerSensor`

## Attributes

### data
  ```python
  self.data = data
  ```
Stores the user-defined data passed during initialization to be passed to the callback

### id
  ```python
  self.id = id
  ```
Stores the id of the sensor, passed during initialization

## Methods

### __init__()
  ```python
  __init__(self, timer_id, data, interval, schedule, callback=None)
  ```
Initializes the instance with the following parameters:
* `timer_id` - the id of the timer as a string
* `data` - user-defined data to be passed to the timer callback
* `interval` - the interval at which the timer callback is called in seconds (float)
* `schedule` - boolean indicating whether or not the timer should be scheduled in the scenegraph when constructed
* `callback=None` - timer callback.  If None, a default lambda function is supplied

# Example

Not to be used independently.  Refer to the [Timer trait class example](Timer-Trait#Example) for more information
  