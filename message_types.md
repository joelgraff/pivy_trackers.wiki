# Overview

The `message_types` module provides enumerants for messaging among Python objects and directly supports the [Message](Message-Trait) trait class.

Both internal / built-in message types and user-defined custom types are supported.

Enumerants are indexed by powers of two, permitting combining multiple message types using bit-wise operations.

# API

## Dependencies

The MessageTypes class inherits [Singleton](singleton) as its metaclass.

## Member Classes

### INTERNAL
  ```python
  class INTERNAL(Const)
  ```

The INTERNAL class provides Const-like support for built-in data types.  It provides class-level member definitions for each message type, as well as a `dict` to provide strings of message type names.

Class members:

  ```python
  _GEOMETRY = 2
  _USER_INTERFACE = 4

  NAMES = {
      _GEOMETRY: '_GEOMETRY',
      _USER_INTERFACE: '_USER_INTERFACE'
  }
  ```

### CUSTOM
  ```python
  CUSTOM = types.SimpleNameSpace()
  ```

CUSTOM is a Python SimpleNameSpace object which accumulates user-defined custom messages.  These messages are added using `MessageTypes.create()`.

### NAMES
  ```python
  NAMES = {}
  ```

NAMES is a Python `dict` object providing string names of user-defined message types.

**Note: `MessageTypes.CUSTOM` and `MessageTypes.NAMES` are mutable objects!**

## Static Methods

### create()
  ```python
  create(message_type_name)
  ``` 
Creates a new custom message type named according to `message_type_name` (string).  Modifies `MessageTypes.CUSTOM` and `MessageTypes.NAMES`.

### finish()
  ```python
  finish(self)
  ```
Destruction and cleanup.

# Example

Refer to the [Message](Message-Trait) documentation for an example.

