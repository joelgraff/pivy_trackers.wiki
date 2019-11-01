# Overview

The Message trait class provides inter-object messaging services at the Python level.

Both internal (predefined) and custom (user-defined) messaging is supported.

# API

## Dependencies

The Message trait depends on the [MessageTypes](message_types) and MessageData(message_data) support classes, as well as the [Publisher](Publisher-Trait) and [Subscriber](Subscriber-Trait) trait classes.

## Attributes

### is_valid_notify
  ```python
  is_valid_notify = False
  ```
Flag indicating whether or not the notification is valid.  Used to detect self-notifications.

## Methods

### __init__()
  ```python
  __init__(self)
  ```
Initializes object.

### dispatch_geometry()
  ```python
  dispatch_geometry(self, data, verbose=False)
  ```
Convenience function to dispatch `MessageTypes.INTERNAL._GEOMETRY` messages.

* `data` - The data to pass in the message.  For example, a tuple or list of tuples of world coordinates.
* `verbose` - Flag dictating console output upon message dispatch.

### dispatch_user_interface()
  ```python
  dispatch_user_interface(self, data, verbose=False)
  ```
Convenience function to dispatch `MessageTypes.INTERNAL._USER_INTERFACE` messages.

* `data` - The data to pass in the message.  For example, a tuple or list of tuples of world coordinates.
* `verbose` - Flag dictating console output upon message dispatch.

### finish()
  ```python
  finish(self)
  ```
Destruction and cleanup.

### notify()
  ```python
  notify(self, message)
  ```
Overrideable notification callback for any received message.  Call from inheriting class to test for invalid (self) notifications and issue verbose output.

### notify_geometry()
  ```python
  notify_geometry(self, message)
  ```
Overrideable notification callback for received `MessageTypes._GEOMETRY` messages.  Call from inheriting class to test for invalid (self) notifications and issue verbose output.

### notify_user_interface()
  ```python
  notify_user_interface(self, message)
  ```
Overrideable notification callback for received `MessageTypes.INTERNAL._USER_INTERFACE` messages.  Call from inheriting class to test for invalid (self) notifications and issue verbose output.

### register_geometry()
  ```python
  register_geometry(self, who, duplex=False)
  ```
Convenience function for registering objects for notifications of `MessageTypes.INTERNAL._GEOMETRY` messages.

* `who` - An object inheriting [Message](Message-Trait).
* `duplex` - flag indicating reciprocal registration of `self` as a subscriber to `who`.

### register_user_interface()
  ```python
  register_user_interface(self, who, duplex=False)
  ```
Convenience function for registering objects for notifications of `MessageTypes.INTERNAL._USER_INTERFACE` messages.

* `who` - An object inheriting [Message](Message-Trait).
* `duplex` - flag indicating reciprocal registration of `self` as a subscriber to `who`.

### unregister_geometry()
  ```python
  unregister_geometry(self, who)
  ```
Convenience function to unregister a previously-registered object from `MessageTypes.INTERNAL._GEOMETRY` messages.

* `who` - An object inheriting [Message](Message-Trait).

### unregister_user_interface()
  ```python
  unregister_user_interface(self, who)
  ```
Convenience function to unregister a previously-registered object from `MessageTypes.INTERNAL._USER_INTERFACE` messages.

* `who` - An object inheriting [Message](Message-Trait).

# Example

  ```python

  from pivy_trackers.trait.message import Message
  from pivy_trackers.support.message_types import MessageTypes
  from pivy_trackers.support.message_data import MessageData

  class MyMessager(Message):

      def __init__(self, name):
          """
          Constructor
          """

          super().__init__()
          self.name = name

      def notify(self, event, message):
          """
          Generic notification callback
          """

          super().notify(event, message)

  _type_one = MessageTypes.create('MY_FIRST_CUSTOM_MESSAGE')
  _type_two = MessageTypes.create('MY_SECOND_CUSTOM_MESSAGE')
  _type_three = MessageTypes.create('MY_THIRD_CUSTOM_MESSAGE')

  first_messager = MyMessager('first messager')
  second_messager = MyMessager('second messager')
  third_messager = MyMessager('third messager')
  fourth_messager = MyMessager('fourth messager')

  #register the second and third messagers with the first.
  #use the MessageTypes.CUSTOM object directly

  first_messager.register(
      second_messager, MessageTypes.CUSTOM.MY_FIRST_CUSTOM_MESSAGE)

  first_messager.register(
      third_messager, MessageTypes.CUSTOM.MY_SECOND_CUSTOM_MESSAGE)

  first_messager.register(
      fourth_messager, 
      [
          MessageTypes.CUSTOM.MY_FIRST_CUSTOM_MESSAGE, 
          MessageTypes.CUSTOM.MY_SECOND_CUSTOM_MESSAGE
      ]
  )

  #create the message data objects.
  #use the _type_one and _type_two references to the CUSTOM attributes

  first_message = MessageData(first_messager, _type_one, (1,2,3))
  second_message = MessageData(first_messager, _type_two, (4,5,6))
  third_message = MessageData(first_messager, [_type_one, _type_three], (7,8,9))

  #dispatch messages using the MessageData objects
  #using the MessageType.CUSTOM references stored in the message data

  print('\n\t=====FIRST MESSAGE TEST====\n')
  first_messager.dispatch(first_message, first_message.message_type, True)

  print('\n\t=====SECOND MESSAGE TEST====\n')
  first_messager.dispatch(second_message, second_message.message_type, True)

  print('\n\t=====THIRD MESSAGE TEST====\n')
  first_messager.dispatch(third_message, third_message.message_type, True)

  ```