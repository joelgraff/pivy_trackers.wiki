# Overview

The Publisher class is used in tandem with the [Subscriber class](subscriber_events) to provide object-level event notification and handling.  This level of communication happens strictly within Python, apart from Coin3D and enables interaction between tracker objects, as well as UI elements.

Object-level events make it possible to update UI controls (like text boxes) based on changes which occur in a tracker, or vice-versa.

# API

## Dependencies
The publisher / subscriber pattern implemented here is generic.  Though it used with the [Message](Message-Trait), [MessageTypes](message_types) and [MessageData](message_data) classes, it does not depend on them.

## Attributes

### counter (Static)
    Publisher.counter = 0
Class-level counter provided for unique ID naming

### event_callbacks
    self.event_callbacks = {}
Dictionary containing references to callbacks to which the object may dispatch event notifications.
The dictionary consists of nested dictionaries of callbacks.  Each sub-dictionary is keyed to the event type as defined in PublisherEvents.  Each callback is keyed to it's own reference in the sub-dictionary.

### pub_id
    self.pub_id = Publisher.counter
Default id value for each Publisher instance

## Methods

### __init__()
    Publisher.__init__(self):
Initializes the publisher class attributes, incrementing the class counter.

### get_subscribers()
    self.get_subscribers(self, events = 0)
Returns a list all callbacks registered for the specified events.  Events can be compounded by bit-wise AND operations.

### register()
    self.register(self, who, events, callback=None)
Registers `who` for notification of `events` by triggering `callback`.
`events` may be a list of events.
`callback` may be None, in which case, it is assumed `who` has a method named `notify()`

### unregister()
   self.unregister(self, who, events)
Unregisters `who` from `events`.

### dispatch()
    self.dispatch(self, event, message, verbose=False)
Dispatches `message` to the events indicated by `event`.  If `verbose`, dispatch outputs who is sending what on which events.

# Example
**self-sufficient**

  ```python
  import types

  from pivy_trackers.trait.publisher import Publisher
  from pivy_trackers.trait.subscriber import Subscriber

  MESSAGES = [1, 2, 4, 8]

  def create_message(message_type, data, sender):
      """
      Generate a SimpleNameSpace object for messaging
      """

      _result = types.SimpleNamespace()

      _result.message_type = message_type
      _result.data = data
      _result.sender = sender

      return _result

  class MyPublisher(Publisher):

      def __init__(self):
          """
          Constructor
          """

          super().__init__()

  class MySubscriber(Subscriber):

      def __init__(self):
          """
          Constructor
          """

          super().__init__()

      def notify(self, event_type, message, verbose=True):
          """
          Notify callback
          """

          super().notify(event_type, message, verbose)

  my_pub = MyPublisher()
  my_subs = []

  for _i in range(0, 7):
      my_subs.append(MySubscriber())

  for _i in range(0, 4):
      my_pub.register(my_subs[_i], MESSAGES[_i])

  my_pub.register(my_subs[4], [MESSAGES[0], MESSAGES[2]])
  my_pub.register(my_subs[5], [MESSAGES[1], MESSAGES[2], MESSAGES[3]])

  my_pub.register(
      my_subs[6], [MESSAGES[0], MESSAGES[1], MESSAGES[2], MESSAGES[3]]
  )

  test_messages = [
      MESSAGES[0],
      MESSAGES[1],
      [MESSAGES[0], MESSAGES[3]]
  ]

  for _msg in test_messages:
      data = 'TEST_MESSAGE_' + str(_msg)
      my_pub.dispatch(create_message(_msg, data, my_pub), _msg, True)

```