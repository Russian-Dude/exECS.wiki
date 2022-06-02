# Overview
Components are classes that holds some data about an [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) they plugged into.

To create your own component, implement Component interface.
```kotlin
class MyComponent : Component
```

Ideally components should not have any behaviour and be used only as data storages.
In exECS one Component can be shared between any number of Entities (except for the RichComponent).
In exECS Component is implemented as an interface in order not to restrict its use with other classes,
allowing this interface to be combined with classes from other libraries and frameworks if necessary.

See also: 
* [Component ralated Entity methods](https://github.com/Russian-Dude/exECS/wiki/Entity#component-related-methods)
* [Subscribing to Component compositions](https://github.com/Russian-Dude/exECS/wiki/System#subscribing-to-component-compositions)
* [ComponentAddedEvent and ComponentRemovedEvent](https://github.com/Russian-Dude/exECS/wiki/Event#default-events)

# State
States are components that [Systems](https://github.com/Russian-Dude/exECS/wiki/System) can subscribe to instances of.
Therefore, it is assumed that the states are immutable.
Enums are suits well to be presented as States.

To create your own State, implement State interface

```kotlin
enum class MyState : State
```

Example: having an `enum class Color : State { RED, GREEN, BLUE }`, [System](https://github.com/Russian-Dude/exECS/wiki/System) can be subscribed to `Color`, meaning [System](https://github.com/Russian-Dude/exECS/wiki/System) is interested in Entities that contains `Color` component. Or [System](https://github.com/Russian-Dude/exECS/wiki/System) can be subscribed to `Color.RED`, meaning [System](https://github.com/Russian-Dude/exECS/wiki/System) is interested in Entities that contains exactly red color.

# Rich Component
Rich components are Components, that knows to which [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) they plugged into.
Unlike any other Component, they can only be plugged into one [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity).

To create your own Rich Component, implement RichComponent interface

```kotlin
class MyRichComponent : RichComponent
```

To check if Rich Component is plugged into an [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity), call `RichComponent.isInsideEntity` property.

To get an [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity), in which Rich Component is plugged into, call `RichComponent.getEntity()`.

# Primitive Components

For every primitive number type there is a primitive Component class that wrapped this value:
* ByteComponent
* ShortComponent
* IntComponent
* LongComponent
* FloatComponent
* DoubleComponent

Those Component types are just sugar, allowing to call simple math operators directly on Components.

Example: 
```kotlin
class DistanceComponent(override var value: Int = 0) : IntComponent()

class SpeedComponent(override var value: Int = 0) : IntComponent()

/** somewhere inside system: */
entity<DistanceComponent>()!! += entity<SpeedComponent>()!! // add speed value to distance value

/** or */
entity<DistanceComponent>!!++ // increase distance by 1
```