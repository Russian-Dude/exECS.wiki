# Overview

Systems are classes that contain logic that is applied to data in components.

There are following main types of Systems in exECS:

|  |  |
|---|---|
| **System** | The most simplistic System, superclass of all systems. Extending this class is well suited for creation of utility systems |
| **SimpleEventSystem** | Subscribes to events. Acts every time an Event of a type this system is subscribed to is fired |
| **EventSystem** | Subscribes to events and component compositions. Acts every time an Event of a type this system is subscribed to is fired, iterating through the Entities in the world, that match this system aspect |
| **SimpleActingSystem** | Acts every World act call |
| **ActingSystem** | Subscribes to component compositions. Acts every World act call, iterating through the Entities in the world, that match this system aspect |

# Subscribing to events
To subscribe to event extend EventSystem or SimpleEventSystem and pass event type as a generic parameter.

Event type must be specified explicitly:
```kotlin
// Correct
class MySystem : SimpleEventSystem<MyEvent>()

// Incorrect
class MySystem<T> : SimpleEventSystem<T>()
```
Generic type arguments of event type is ignored:
```kotlin
// will be treated as SimpleEventSystem<MyEvent<*>>
class MySystem : SimpleEventSistem<MyEvent<List<String>>>() 
```
Subscription to events is polymorphic. System subscribed to superclass event, will be triggered when subclass event is fired:
```kotlin
open class ColorChangedEvent : Event

class BorderColorChangedEvent : ColorChangedEvent()

// triggered only when BorderColorChangedEvent is fired
class MySystem2 : SimpleEventSystem<BorderColorChangedEvent>()

// triggered when any of ColorChangedEvent or BorderColorChangedEvent is fired
class MySystem1 : SimpleEventSystem<ColorChangedEvent>()

// triggered when any event is fired
class MySystem3 : SimpleEventSystem<Event>()
```

# Subscribing to component compositions
To subscribe to components composition extend ActingSystem or EventSystem and specify system aspect by passing arguments to parent system class constructor. The preferred way is to pass Component classes and/or State instances separated by `and` infix function, using named arguments:
 * `allOf` - system is interested in an Entity if this Entity has Components of ALL specified Component classes and States that equals to specified State instances
* `anyOf` - system is interested in an Entity if this Entity has ANY of the specified Component classes or States that equals to specified State instances
* `exclude` - system is interested in an Entity if this Entity has NOT ANY of the specified Component classes or States that equals to specified State instances
* `only` - same as `anyOf` but accepts only one Component class or State instance. Used for more code readability, pointing that this system is interested only in one type of Component. `allOf` and `anyOf` arguments can not be passed when `only` argument is used

Alternatively: Aspect instance can be passed to parent system constructor; AspectEntry or list of component classes can be passed to every argument except `only`.

Example:
```kotlin
// Subscribing to Entities that have both position and speed, but are not colored red
class MySystem : ActingSystem(
    allOf = PositionComponent::class and SpeedComponent::class,
    exclude = Color.RED) 
```

# Communicating between systems
Most often the better way to communicate between systems is by firing events. This approach leads to less coupling, allowing systems to work independently and be interchangeable. However, if there is a real need to get an instance of another system within the same World, it is able to get it using delegate provided by `inject<System>` function: 
```kotlin
 val mySystem by inject<MySystem>()
```
