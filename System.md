# System

Systems are classes that contain logic that is applied to data in components.

There are following main types of Systems in exECS:

|  |  |
|---|---|
| **System** | The most simplistic System, superclass of all systems. Extending this class is well suited for creation of utility systems |
| **SimpleEventSystem** | Subscribe to events. Acts every time an Event of a type this system is subscribed to is fired |
| **EventSystem** | Subscribe to events and component compositions. Acts every time an Event of a type this system is subscribed to is fired, iterating through the Entities in the world, that match this system aspect |
| **SimpleActingSystem** | Acts every World act call |
| **ActingSystem** | Subscribe to component compositions. Acts every World act call, iterating through the Entities in the world, that match this system aspect |

## Subscribing to events
To subscribe to event extend EventSystem or SimpleEventSystem and pass event type as a generic parameter.

Event type must be specified explicitly:
```
// Correct
class MySystem : SimpleEventSystem<MyEvent>()

// Incorrect
class MySystem<T> : SimpleEventSystem<T>()
```
Generic type arguments of event type is ignored:
```
class MySystem : SimpleEventSistem<MyEvent<List<String>>>() // will be treated as SimpleEventSystem<MyEvent<*>>
```
Subscription to events is polymorphic. System subscribed to superclass will be triggered when subclass event is fired:
```
open class ColorChangedEvent : Event

class BorderColorChangedEvent : ColorChangedEvent()

// triggered only when BorderColorChangedEvent is fired
class MySystem2 : SimpleEventSystem<BorderColorChangedEvent>()

// triggered when any of ColorChangedEvent or BorderColorChangedEvent is fired
class MySystem1 : SimpleEventSystem<ColorChangedEvent>()

// triggered when any event is fired
class MySystem3 : SimpleEventSystem<Event>()
```

## Subscribing to component compositions


