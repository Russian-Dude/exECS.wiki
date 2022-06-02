# Overview
At their core, Entities are containers containing [Components](https://github.com/Russian-Dude/exECS/wiki/Component). However, in exECS Entities are just integer values that represents an index of that Entity inside the [World](https://github.com/Russian-Dude/exECS/wiki/World). To operate with Entities in declarative way there is an `EntityWrapper` value class that wraps entity id. All methods of EntityWrapper are accessible only from subclasses of [System](https://github.com/Russian-Dude/exECS/wiki/System) and SingletonEntity. There are two main reasons for this: 
* Preserving entity-component-system approach. 
* If exECS compiler plugin is enabled, calls to EntityWrapper methods inside [Systems](https://github.com/Russian-Dude/exECS/wiki/System) and EntitySingletons will be replaced with significantly more performant generated calls at compile time.

However, if there is a **real** need to call those methods outside of [Systems](https://github.com/Russian-Dude/exECS/wiki/System) and EnitySingletons, analogue methods can be called from any place with the use of `EntityWrapperMethods` object. Note, that this calls will not be optimized with compiler plugin.

Do not store reference to EntityWrapper instance because wrapped ID is changed consistently. Also do not to pass EntityWrapper between [Worlds](https://github.com/Russian-Dude/exECS/wiki/World) because EntityWrapper is just an int value and represents different entities in different [Worlds](https://github.com/Russian-Dude/exECS/wiki/World).

See also:
* [EntityAddedEvent and EntityRemovedEvent](https://github.com/Russian-Dude/exECS/wiki/Event#default-events)

# Singleton Entity
Singleton Entity is an Entity that keeps its id constant so it can be referenced safely, can have its own logic or/and extra properties (prefer to keep any logic in [Systems](https://github.com/Russian-Dude/exECS/wiki/System) anyway). [Worlds](https://github.com/Russian-Dude/exECS/wiki/World) can have only one instance of each SingletonEntity subtype, and every instance of SingletonEntity can only be plugged into one [World](https://github.com/Russian-Dude/exECS/wiki/World) instance.

To create your Singleton Entity, extend SingletonEntity abstract class: `class MySingleton : SingletonEntity()`

To add your SingletonEntity to the [World](https://github.com/Russian-Dude/exECS/wiki/World) call: `World.addSingletonEntity(singletonEntity: SingletonEntity)`

To get an instance of required SingletonEntity subtype from a [World](https://github.com/Russian-Dude/exECS/wiki/World), call `World.getEntitySingleton<T : EntitySingleton>()` or `System.getEntitySingleton<T : EntitySingleton>()`

# Creating new Entity
Call `World.createEntity(vararg components: Component)` or `System.createEntity(vararg components: Component)` to create new Entity with the passed in [Components](https://github.com/Russian-Dude/exECS/wiki/Component).

Call `World.createEntities(amount: Int, vararg components: (Int) -> Component)` or `System.createEntities(amount: Int, vararg components: (Int) -> Component)` to create required amount of Entities with [Components](https://github.com/Russian-Dude/exECS/wiki/Component) received from passed in functions where Int argument is an index of created Entity by this method (starting from 0).

Call `World.createEntitiesWithSameComponents(amount: Int, vararg components: Component)` or `System.createEntitiesWithSameComponents(amount: Int, vararg components: Component)` to create required amount of Entities with the **same** [Component](https://github.com/Russian-Dude/exECS/wiki/Component) instances (in exECS [Components](https://github.com/Russian-Dude/exECS/wiki/Component) can be shared between Entities).

# Removing an entity
To remove an Entity from the [World](https://github.com/Russian-Dude/exECS/wiki/World) call `EntityWrapper.remove()`.

# Component related methods

All code examples below assume that this custom [Component](https://github.com/Russian-Dude/exECS/wiki/Component) is being used: `class PositionComponent(var x: Int = 0, var y: Int = 0) : Component, Poolable`

### Get Component

Get [Component](https://github.com/Russian-Dude/exECS/wiki/Component) of required type or null if it is not present:

* `entity.getComponent<PositionComponent>()`
* `entity<PositionComponent>()`
* `entity.getComponent(PositionComponent::class)`

Get [Component](https://github.com/Russian-Dude/exECS/wiki/Component) of required type or throw if it is not present:

* `entity[PositionComponent::class]`

### Add Component
Add [Component](https://github.com/Russian-Dude/exECS/wiki/Component) to an Entity (it will replace a [Component](https://github.com/Russian-Dude/exECS/wiki/Component) of the same type if present):
* `entity.addComponent(PositionComponent())`
* `EntityWrapper += PositionComponent()`

Obtain [Component](https://github.com/Russian-Dude/exECS/wiki/Component) from [default Pool](https://github.com/Russian-Dude/exECS/wiki/Poolable#default-pool) and add it to an Entity (it will replace a [Component](https://github.com/Russian-Dude/exECS/wiki/Component) of the same type if present):
* `entity.addComponent<PositionComponent>()`

Obtain [Component](https://github.com/Russian-Dude/exECS/wiki/Component) from [default Pool](https://github.com/Russian-Dude/exECS/wiki/Poolable#default-pool), customize it and add it to an Entity (it will replace a [Component](https://github.com/Russian-Dude/exECS/wiki/Component) of the same type if present):
* `entity.addComponent<PositionComponent> { x = 5; y = 5 }`

### Remove Component

Remove [Component](https://github.com/Russian-Dude/exECS/wiki/Component) of required type or do nothing if it is not present:
* `entity.removeComponent<PositionComponent>()`
* `entity.removeComponent(PositionComponent::class)`
* `entity -= PositionComponent::class`

### Has Component

Check if Entity contains a [Component](https://github.com/Russian-Dude/exECS/wiki/Component) of required type:
* `entity.hasComponent<PositionComponent>()`
* `entity.hasComponent(PositionComponent::class)`
* `PositionComponent::class in entity`