# Overview

The `message_data` module provides message creation factory functions as well as the `MessageData` class definition.  This is a key support class for the [Message](Message-Trait) trait class.

A typical message passes a reference to the message sender, the message type, the data, and a randomly-generated id number.

# API

## Dependencies

The MessageTypes class definition in the [message_types]](message_types) module and requires objects which inherit the [Message](Message-Trait) trait class.

## Static Methods (Module-level)

  ```python
  geoemtry_message(sender, data)
  ```
Convenience factory method for creating messages intended for geometry updates

  ```python
  ui_message(sender, data)
  ```
Convenience factory method for creating messages intended for user interface updates

## Attributes

### data
  ```python
  self.data = data
  ```
The data portion of the message.  For example, a list containing one or more tuples of world coordinates.

### message_type
  ```python
  self.message_type = message_type
  ```
The type of message, as a `MessageTypes.INTERNAL` or `MessageTypes.CUSTOM` enumerant.

### sender
  ```python
  self.sender = sender
  ```
Contains a reference to the sending Message object.

## Methods

### __init__()
  ```python
  __init__(self, sender, message_type, data)
  ```
Initializes the message data class with the provided parameters.

### MessageData()
  ```python
  class MessageData()
  ```

# Example

Please refer to the [Message](Message-Trait) documentation for an example.