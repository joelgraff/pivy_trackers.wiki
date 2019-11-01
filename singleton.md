# Overview

The Singleton class provides a singleton class pattern for Python classes, ensuring only one instance is created and is universally accessible.

This class is used primarily for global state tracking in pivy_trackers.

# API

## Attributes

### _instances
  ```python
  _instances = {}
  ```
Internal use only.  Dict of instanced singletons.

## Methods

### __call__()
  ```python
  __call__(cls, *args, **kwargs)
  ```
Internal use only.


### instance_of()
  ```python
  instance_of(cls)
  ```
Internal use only. Test for instance match.

# Example

    from pivy_trackers.support.singleton import Singleton

    class MySingleton(metaclass=Singleton):

        counter = 0

        def __init__(self):

           MySingleton.counter += 1

    x = MySingleton()
    print (x.counter)
  
    y = MySingleton()
    print(y.counter)
