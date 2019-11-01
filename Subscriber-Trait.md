# Overview

The Subscriber trait is used in conjunction with the [Publisher](Publisher-Trait) to provide inter-object messaging for Python objects.

# API

## Dependencies
The publisher / subscriber pattern implemented here is generic.  Though it used with the [Message](Message-Trait), [MessageTypes](message_types) and [MessageData](message_data) classes, it does not depend on them.

Loose dependency on the [Base](Base-Trait) trait class.

## Prototypes

### name
  ```python
  name = 'Subscriber'
  ```
Overridden by objects inheriting the [Base](Base-Trait) trait.

## Static Attributes

### counter
  ```python
  counter = 0
  ```
Class-level object creation counter.

## Attributes

### sub_id
  ```python
  sub_id = Subscriber.counter
  ```
Default subscriber id.

## Methods

### finish()
  ```python
  finish(self)
  ```
Destruction and cleanup.

### notify()
  ```python
  notify(self, event_type, message, verbose)
  ```
Base implementation for output to console only.  Must be overrode in inheriting class.

* `event_type` - The event type, typically expressed as an integer.
* `message` - The message data.
* `verbose` - Print parameters to console when notification occurs

# Example

Refer to the [Publisher](Publisher-Trait) documentation.