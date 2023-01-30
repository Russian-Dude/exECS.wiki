# Overview

Systems are classes responsible for processing data of [Components](https://github.com/Russian-Dude/exECS/wiki/Component) in [Entities](https://github.com/Russian-Dude/exECS/wiki/Entity) and [Events](https://github.com/Russian-Dude/exECS/wiki/Event).

There are five main System types you can extend from:

* **`System`** -
The most basic System type. Can be used as a utility class.

* **`EventSystem`** -
Subscribes to the specified [Event](https://github.com/Russian-Dude/exECS/wiki/Event) type. Acts every time an [Event](https://github.com/Russian-Dude/exECS/wiki/Event) of this type is fired.

* **`ActingSystem`** -
Acts every "tick", which means that it will act every `World.act` method execution. Same as an `EventSystem` subscribed to the `ActingEvent`.

* **`IterableEventSystem`** -
Subscribes to the specified [Event](https://github.com/Russian-Dude/exECS/wiki/Event) type as the `EventSystem` does, but also iterates through the [Entities](https://github.com/Russian-Dude/exECS/wiki/Entity) that have a [Component](https://github.com/Russian-Dude/exECS/wiki/Component) composition that matches the specified condition.

* **`IterableActingSystem`** -
Iterates through the [Entities](https://github.com/Russian-Dude/exECS/wiki/Entity) that have a [Component](https://github.com/Russian-Dude/exECS/wiki/Component) composition that matches the specified condition every "tick". Same as `IterableEventSystem` subscribed to the `ActingEvent`.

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
class MySystem : EventSystem<MyEvent<List<String>>>() 

// ok
class MySystem : EventSystem<ComponentAddedEvent<MyComponent>>()
```
Subscription to [Events](https://github.com/Russian-Dude/exECS/wiki/Event) is polymorphic. System subscribed to superclass [Event](https://github.com/Russian-Dude/exECS/wiki/Event), will be triggered when subclass [Event](https://github.com/Russian-Dude/exECS/wiki/Event) is fired:
```kotlin
open class WeatherChangedEvent : Event

class RainStartedEvent : WeatherChangedEvent()

class SnowStartedEvent : WeatherChangedEvent()

// triggered only by RainStartedEvent
class MySystem1 : EventSystem<RainStartedEvent>()

// triggered by WeatherChangedEvent and its inheritors.
// both RainStartedEvent and SnowStartedEvent will trigger this System
class MySystem2 : EventSystem<WeatherChangedEvent>()

// triggered when ANY event is fired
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
* **Component type** - Checks if Entity has a Component of the exact type. To specify this type simply pass a class reference: `MyComponent::class`
* **Immutable Component equality** - Checks if Entity has a Component that equals to the specified [ImmutableComponent](https://github.com/Russian-Dude/exECS/wiki/Component#immutable-components) instance
* **Custom Component condition** - Checks if Entity has a Component that meets the specified condition. To specify this condition pass a class reference followed by the required condition in the curly brackets: `MyComponent::class { someValue > 717 }`. Only [ObservableComponents](https://github.com/Russian-Dude/exECS/wiki/Component#observable-components) and [ImmutableComponents](https://github.com/Russian-Dude/exECS/wiki/Component#immutable-components) can be used. Observable Component must also implement either [UniqueComponent](https://github.com/Russian-Dude/exECS/wiki/Component#unique-components) or [RichComponent](https://github.com/Russian-Dude/exECS/wiki/Component#rich-components).

Example:
```kotlin
// Subscribing to Entities that have both position and speed, but are not colored red
class MySystem : ActingSystem(
    allOf = PositionComponent::class and SpeedComponent::class,
    exclude = Color.RED) 

// Subscribing to Entities that have either a score of more than 100 or any privilege
class MySystem : ActingSystem(anyOf = ScoreComponent::class { value > 100 } and PrivilegeComponent::class)
```

The advantage of using **Immutable Component equality** and **Custom Component condition** is that the check will be performed only when the component of the required type is added, removed, or changed, without the need to iterate over Entities each time the System is processed.

```kotlin
// Let's assume that we have 10000 Entities with GenderComponent and AgeComponent.
// And only 100 of them are Males with the age of more or equals than 18.


// Iteration and filtering with if statement over ALL 10000 Entities with Gender and Age Components.
class SlowSystem : IterableActingSystem(allOf = GenderComponent::class and AgeComponent::class) {

    override fun act(entity: Entity) {
        if (entity<GenderComponent>() != GenderComponent.MALE || entity<AgeComponent>()!!.value < 18) {
            return
        }
        /* ... */
    }
}


// Iteration only over 100 Entities that match the specified conditions.
class FastSystem : IterableActingSystem(allOf = GenderComponent.MALE and AgeComponent::class { value >= 18 }) {

    override fun act(entity: Entity) {
        /* ... */
    }
}
```

# Iteration order

By default, Iterable Systems iterate over Entities in no particular order.

To specify the iteration order that depends on one Component type, pass the order definition to the `orderBy` named constructor argument.
```kotlin
MyComponent::class.ascending()
MyComponent::class.descending()
MyComponent::class.having()
```
Component must be comparable. Only [ObservableComponents](https://github.com/Russian-Dude/exECS/wiki/Component#observable-components) and [ImmutableComponents](https://github.com/Russian-Dude/exECS/wiki/Component#immutable-components) can be used. Observable Component must also implement either [UniqueComponent](https://github.com/Russian-Dude/exECS/wiki/Component#unique-components) or [RichComponent](https://github.com/Russian-Dude/exECS/wiki/Component#rich-components)

Alternatively, the `entityOrder` property can be overridden if a more complex comparison is needed.

# Additional info

Systems subscribed to the same [Event](https://github.com/Russian-Dude/exECS/wiki/Event) type will act in the order they are registered. Component-related Events such as `ComponentAddedEvent`, `ComponentRemovedEvent`, and `ComponentChangedEvent` with different Component types are considered as different types. 

System can be disabled without being removed from the [World](https://github.com/Russian-Dude/exECS/wiki/World) by setting the `enabled` property.

In Systems that iterate through the Entities `beforeIteration` and `afterIteration` methods can be overridden. `beforeIteration` returns a boolean value that indicates if iteration should be executed.

If [exECS compiler plugin](https://github.com/Russian-Dude/execs-plugin) is enabled, [optimizations](https://github.com/Russian-Dude/execs-plugin/wiki/WorldAccessor-optimizations) will be applied.

