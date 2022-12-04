# Overview
Components are classes that hold some data that describes an [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) they are plugged into.

To create your own Component, implement the `Component` interface.

Ideally, Components should not have any behavior and be used only for storing data or as tags.
In exECS, one Component can be shared between any number of Entities (except for the UniqueComponent).
In exECS Component is implemented as an interface to not restrict its use with other classes,
allowing this interface to be combined with classes from other libraries and frameworks if necessary.

See also: 
* [Component-related Entity methods](https://github.com/Russian-Dude/exECS/wiki/Entity#component-related-methods)
* [Subscribing to Component compositions](https://github.com/Russian-Dude/exECS/wiki/System#subscribing-to-component-composition-conditions)
* [Component-related Events](https://github.com/Russian-Dude/exECS/wiki/Event#default-events)

# Immutable Components
Components with data that is assumed to be immutable can be marked with the `ImmutableComponent` interface. Enums and Kotlin data classes are suited well to be Immutable Components. Immutable Components can be used in specifying advanced Component [conditions](https://github.com/Russian-Dude/exECS/wiki/System#subscribing-to-component-composition-conditions). Immutable Components implementing `Comparable` can be used to specify the iteration order.
```kotlin
enum class Gender : ImmutableComponent { MALE, FEMALE }

data class Age(val value: Int) : ImmutableComponent, Comparable<Age> {

   override fun compareTo(other: Age): Int = value.compareTo(other.value)
}

// System will iterate over the Entities representing females over the age of 18 in ascending order of their age
class MySystem : IterableActingSystem(
    allOf = Gender.FEMALE and Age::class { value > 18 },
    orderBy = Age::class.ascending()
)
```

# Unique Components
Unique Components are Components, that know into which [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) they are plugged.
Unlike any other Component, they can only be plugged into one [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity).
To create your own Unique Component, implement the `UniqueComponent` interface. Component must not implement `UniqueComponent` and `RichComponent` at the same time.

Unique Component methods and properties:
|||
|----------------------|-------------------------------------------------------------------------------------------|
| `entityId`           | Id of the Entity this component is plugged into. -1 if there is no Entity.                |
| `isInsideEntity`     | Is this Component plugged into any Entity.                                                |
| `getEntity()`        | Returns Entity this component is plugged into, or Entity.NO_ENTITY if there is no Entity. |
| `getEntityOrThrow()` | Returns Entity this component is plugged into, or throw if there is no Entity.            |

# Rich Components
Rich Components are Components, that know into which [Entities](https://github.com/Russian-Dude/exECS/wiki/Entity) they are plugged. To create your own Rich Component, implement the `RichComponent` interface. To get the [Entities](https://github.com/Russian-Dude/exECS/wiki/Entity) into which Rich Component is plugged use `insideEntitiesSet` property. Component must not implement `UniqueComponent` and `RichComponent` at the same time.

# Observable Components
Observable Components can notify about their data changes. When change occurs `ComponentChangedEvent` will be queued.
```kotlin
class Temperature(initial: Double) : ObservableDoubleComponent(initial)

class MySystem : EventSystem<ComponentChangedEvent<Temperature>>() {

    override fun eventFired(event: ComponentChangedEvent<Temperature>) {
        if (event.change.oldValue < event.change.newValue) println("It's getting warmer")
        else println("It's getting colder")
    }
}
```

Observable Components implementing either `UniqueComponent` or `RichComponent` can be used in specifying advanced Component [conditions](https://github.com/Russian-Dude/exECS/wiki/System#subscribing-to-component-composition-conditions). Observable Components implementing `Comparable` and either `UniqueComponent` or `RichComponent` can be used to specify the iteration order.
```kotlin
class Rating(initial: Int) : ObservableIntComponent(initial), UniqueComponent

// System will iterate over the Entities with Rating Component with its value over 18 in ascending order of their rating
class MySystem : IterableActingSystem(
    only = Rating::class { value > 50 },
    orderBy = Rating::class.ascending()
)
```

If the Component holds only one property that needs to be observed, one of the following classes can be used:
* `ObservableValueComponent`
* `ObservableByteComponent`
* `ObservableShortComponent`
* `ObservableIntComponent`
* `ObservableLongComponent`
* `ObservableFloatComponent`
* `ObservableDoubleComponent`

Otherwise, "Components should have no behavior" rule has to be broken. To create your very custom Observable Component, implement the `ObservableComponent` interface and specify the generic type of the `ComponentChange` this Component will produce. To create your own type of Component change, create a class that implements `ComponentChange` interface. `componentChanged` method should be called when it is considered that the Component was changed.

```kotlin
class NameChange(val oldName: String, val newName: String) : ComponentChange

class NameComponent(initial: String) : ObservableComponent<NameChange> {
    
    var name: String = initial
        set(value) {
            val oldValue = field
            field = value
            componentChanged(NameChange(oldValue, value))
        }
    
}
```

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
myComponent += 717 // math operators with primitives
myComponent /= myAnotherComponent // math operators with another primitive components
maxOf(myComponent, myAnotherComponent) // comparable by value
0..myComponent // creating ranges
```

# Poolable Components

Just like any other class, Components can be [Poolable](https://github.com/Russian-Dude/exECS/wiki/Poolable). There is also the `PoolableComponent` interface that combines both `Component` and `Poolable` interfaces and additionally has the `insideEntities` property which counts how many [Entities](https://github.com/Russian-Dude/exECS/wiki/Entity) a Component is currently plugged into. If the [exECS compiler plugin](https://github.com/Russian-Dude/execs-plugin) is enabled, Components implementing `Poolable` will also implement `PoolableComponent`. If the compiler plugin is not enabled exECS will still count the Entities amount.

ExECS will automatically return Poolable Components to a Pool as soon as they are removed from an Entity and not plugged into any other Entity. This behaviour can be changed by specifying `world.configuration.autoReturnPoolableComponentsToPool` property.

Poolable Component can be added to an Entity directly from the default Pool using `entity.addComponent<MyPoolableComponent>()`