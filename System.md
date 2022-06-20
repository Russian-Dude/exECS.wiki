# Overview

Systems are classes that contain logic that is applied to data in [Components](https://github.com/Russian-Dude/exECS/wiki/Component).

There are following main types of Systems in exECS:

|  |  |
|---|---|
| **System** | The most simplistic System, superclass of all systems. Extending this class is well suited for creation of utility systems |
| **SimpleEventSystem** | Subscribes to [Events](https://github.com/Russian-Dude/exECS/wiki/Event). Acts every time an [Event](https://github.com/Russian-Dude/exECS/wiki/Event) of a type this system is subscribed to is fired |
| **EventSystem** | Subscribes to [Events](https://github.com/Russian-Dude/exECS/wiki/Event) and [Component](https://github.com/Russian-Dude/exECS/wiki/Component) compositions. Acts every time an [Event](https://github.com/Russian-Dude/exECS/wiki/Event) of a type this system is subscribed to is fired, iterating through the Entities in the [World](https://github.com/Russian-Dude/exECS/wiki/World), that match this system aspect |
| **SimpleActingSystem** | Acts every [World](https://github.com/Russian-Dude/exECS/wiki/World) act call |
| **ActingSystem** | Subscribes to [Component](https://github.com/Russian-Dude/exECS/wiki/Component) compositions. Acts every [World](https://github.com/Russian-Dude/exECS/wiki/World) act call, iterating through the Entities in the [World](https://github.com/Russian-Dude/exECS/wiki/World), that match this system aspect |

# Subscribing to events
To subscribe to [Event](https://github.com/Russian-Dude/exECS/wiki/Event) extend EventSystem or SimpleEventSystem and pass [Event](https://github.com/Russian-Dude/exECS/wiki/Event) type as a generic parameter.

[Event](https://github.com/Russian-Dude/exECS/wiki/Event) type must be specified explicitly:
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
Subscription to [Events](https://github.com/Russian-Dude/exECS/wiki/Event) is polymorphic. System subscribed to superclass [Event](https://github.com/Russian-Dude/exECS/wiki/Event), will be triggered when subclass [Event](https://github.com/Russian-Dude/exECS/wiki/Event) is fired:
```kotlin
open class ColorChangedEvent : Event

class BorderColorChangedEvent : ColorChangedEvent()

// triggered only when BorderColorChangedEvent is fired
class MySystem1 : SimpleEventSystem<BorderColorChangedEvent>()

// triggered when any of ColorChangedEvent or BorderColorChangedEvent is fired
class MySystem2 : SimpleEventSystem<ColorChangedEvent>()

// triggered when any event is fired
class MySystem3 : SimpleEventSystem<Event>()
```

# Subscribing to component compositions
To subscribe to [Components](https://github.com/Russian-Dude/exECS/wiki/Component) composition extend ActingSystem or EventSystem and specify system aspect by passing arguments to parent system class constructor. The preferred way is to pass [Component](https://github.com/Russian-Dude/exECS/wiki/Component) classes and/or [State](https://github.com/Russian-Dude/exECS/wiki/Component#state) instances separated by `and` infix function, using named arguments:
 * `allOf` - system is interested in an [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) if this [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) has [Components](https://github.com/Russian-Dude/exECS/wiki/Component) of ALL specified [Component](https://github.com/Russian-Dude/exECS/wiki/Component) classes and [States](https://github.com/Russian-Dude/exECS/wiki/Component#state) that equals to specified [State](https://github.com/Russian-Dude/exECS/wiki/Component#state) instances
* `anyOf` - system is interested in an [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) if this [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) has ANY of the specified [Component](https://github.com/Russian-Dude/exECS/wiki/Component) classes or [States](https://github.com/Russian-Dude/exECS/wiki/Component#state) that equals to specified [State](https://github.com/Russian-Dude/exECS/wiki/Component#state) instances
* `exclude` - system is interested in an [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) if this [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) has NOT ANY of the specified [Component](https://github.com/Russian-Dude/exECS/wiki/Component) classes or [States](https://github.com/Russian-Dude/exECS/wiki/Component#state) that equals to specified [State](https://github.com/Russian-Dude/exECS/wiki/Component#state) instances
* `only` - same as `anyOf` but accepts only one [Component](https://github.com/Russian-Dude/exECS/wiki/Component) class or [State](https://github.com/Russian-Dude/exECS/wiki/Component#state) instance. Used for more code readability, pointing that this system is interested only in one type of [Component](https://github.com/Russian-Dude/exECS/wiki/Component). `allOf` and `anyOf` arguments can not be passed when `only` argument is used

Alternatively: Aspect instance can be passed to parent system constructor; AspectEntry or list of [Component](https://github.com/Russian-Dude/exECS/wiki/Component) classes can be passed to every argument except `only`.

Example:
```kotlin
// Subscribing to Entities that have both position and speed, but are not colored red
class MySystem : ActingSystem(
    allOf = PositionComponent::class and SpeedComponent::class,
    exclude = Color.RED) 
```

# Registering Systems
Call `World.addSystem(system: System)` to register System.

Call `World.removeSystem(system: System)` to unregister System.

Call `World.getSystem<T : System>() : T?` to get registered System of the given class.

Systems are processed in the order they are registered.

# Communicating between systems
Most often the better way to communicate between systems is by firing [Events](https://github.com/Russian-Dude/exECS/wiki/Event). This approach leads to less coupling, allowing systems to work independently and be interchangeable. However, if there is a real need to get an instance of another System within the same [World](https://github.com/Russian-Dude/exECS/wiki/World), it is able to get it using delegate provided by `inject<System>` function: 
```kotlin
 val mySystem by inject<MySystem>()
```
