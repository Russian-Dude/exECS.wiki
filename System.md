# Overview

Systems are classes that contain logic that is applied to data in [Components](https://github.com/Russian-Dude/exECS/wiki/Component).

There are five main System types you can extend from:

* **`System`** -
The most basic System type. It does not subscribe to [Events](https://github.com/Russian-Dude/exECS/wiki/Event) or [Components](https://github.com/Russian-Dude/exECS/wiki/Component) and can be used as a utility class.

* **`EventSystem`** -
Subscribes to the specified [Event](https://github.com/Russian-Dude/exECS/wiki/Event) type. Acts every time an [Event](https://github.com/Russian-Dude/exECS/wiki/Event) of this type is fired.

* **`ActingSystem`** -
`EventSystem` that subscribes to the `ActingEvent`, which means that it will act every `World.act` method execution.

* **`IterableEventSystem`** -
Subscribes to the specified [Event](https://github.com/Russian-Dude/exECS/wiki/Event) type as the `EventSystem` does, but also iterates through the [Entities](https://github.com/Russian-Dude/exECS/wiki/Entity) that have a [Component](https://github.com/Russian-Dude/exECS/wiki/Component) composition that matches the specified condition.

* **`IterableActingSystem`** -
`IterableEventSystem` that subscribes to the `ActingEvent`, which means that it will act every `World.act` method execution.

# Subscribing to events
To subscribe to [Event](https://github.com/Russian-Dude/exECS/wiki/Event) extend `EventSystem` or `IterableEventSystem` and pass [Event](https://github.com/Russian-Dude/exECS/wiki/Event) type as a generic parameter.

[Event](https://github.com/Russian-Dude/exECS/wiki/Event) type must be specified explicitly in the class declaration:
```kotlin
// Correct
class MySystem : EventSystem<MyEvent>()

// Correct as long as a final class that will extend your System will specify Event type explicitly
abstract class MyOpenSystem<T : Event> : EventSystem<T>()
class MySystem : MyOpenSystem<MyEvent>()

// Incorrect
class MySystem<T : Event> : EventSystem<T>()
val mySystem = MySystem<MyEvent>()
```
Generic type arguments of the Event type will be ignored. Except for the `ComponentAddedEvent`, `ComponentRemovedEvent` and `ComponentChangedEvent`:
```kotlin
// will be treated as EventSystem<MyEvent<*>>
class MySystem : EventSistem<MyEvent<List<String>>>() 

// ok
class MySystem : EventSystem<ComponentAddedEvent<MyEvent>>()
```
Subscription to [Events](https://github.com/Russian-Dude/exECS/wiki/Event) is polymorphic. System subscribed to superclass [Event](https://github.com/Russian-Dude/exECS/wiki/Event), will be triggered when subclass [Event](https://github.com/Russian-Dude/exECS/wiki/Event) is fired:
```kotlin
open class ColorChangedEvent : Event

class BorderColorChangedEvent : ColorChangedEvent()

// triggered only when BorderColorChangedEvent is fired
class MySystem1 : EventSystem<BorderColorChangedEvent>()

// triggered when any of ColorChangedEvent or BorderColorChangedEvent is fired
class MySystem2 : EventSystem<ColorChangedEvent>()

// triggered when any event is fired
class MySystem3 : EventSystem<Event>()
```

# Subscribing to component composition conditions

To specify which [Entities](https://github.com/Russian-Dude/exECS/wiki/Entity) `IterableEventSystem` or `IterableActingSystem` will iterate through, the composition of [Components](https://github.com/Russian-Dude/exECS/wiki/Component) conditions must be passed to the constructor of the superclass. This composition is described by the `Aspect` class, and an instance of `Aspect` can be passed to the constructor but a more visual and convenient way is to pass conditions separated by the `and` infix function to the named arguments.

Named arguments:
* **`allOf`** - all specified conditions must be met
* **`anyOf`** - at least one specified condition must be met
* **`exclude`** - none of the specified conditions must be met
* **`only`** - same as `anyOf` but only one condition can be specified

Condition types:
* **Component type** - Component of the exact type must be presented. To specify this type simply pass a class reference: `MyComponent::class`
* **Immutable Component equality** - Component that equals to the specified [ImmutableComponent](https://github.com/Russian-Dude/exECS/wiki/Component#immutable-components) instance must be presented
* **Observable Component condition** - Component of the exact type which is meet the specified condition must be presented. To specify this condition pass a class reference with the required condition in the curly brackets: `MyComponent::class { someValue > 717 }`. Component must implement [ObservableComponent](https://github.com/Russian-Dude/exECS/wiki/Component#observable-components) and either [UniqueComponent](https://github.com/Russian-Dude/exECS/wiki/Component#unique-components) or [RichComponent](https://github.com/Russian-Dude/exECS/wiki/Component#rich-components).

Example:
```kotlin
// Subscribing to Entities that have both position and speed, but are not colored red
class MySystem : ActingSystem(
    allOf = PositionComponent::class and SpeedComponent::class,
    exclude = Color.RED) 

// Subscribing to Entities that have either a score of more than 100 or any privilege
class MySystem : ActingSystem(anyOf = ScoreComponent::class { value > 100 } and Privilege::class)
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
