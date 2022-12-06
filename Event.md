# Overview

In order to notify about an event of any kind, and communicate between Systems, classes implementing the `Event` interface can be used. Ideally, Event classes should not have any behavior and be used only for storing data or as tags. In the exECS `Event` is implemented as an interface in order not to restrict its use with other classes, allowing this interface to be combined with classes from other libraries and frameworks if necessary.

# Events priority

Event priority is represented by the `EventPriority` enum. Events with a higher priority will be fired first. Events with the same priority will be fired in the order they were queued. Priority can be specified when the event is queued, and if the priority argument has not been passed, the default priority of the Event will be used. To specify the default priority for the Event type, override the `Event.defaultPriority` method. Default implementation of `Event.defaultPriority` returns `EventPriority.MEDIUM`.

# Queue an Event

Each of the [World](https://github.com/Russian-Dude/exECS/wiki/World) instances has its own independent event bus.

Events queued during the execution of the `World.act` method will be fired during the same execution of this method.

Queue event methods can be called in the contexts of [World](https://github.com/Russian-Dude/exECS/wiki/World) and classes that extend from `WorldAccessor` (such as [System](https://github.com/Russian-Dude/exECS/wiki/System) and [SingletonEntity](https://github.com/Russian-Dude/exECS/wiki/Entity#singleton-entity)). 
Use one of the following methods to queue an Event:
* `queueEvent(MyEvent())` - queue Event
* `queueEvent(MyEvent(), EventPriority.CRITICAL)` - queue Event with custom priority
* `queueEvent<MyEvent>()` - obtain [Poolable](https://github.com/Russian-Dude/exECS/wiki/Poolable) Event from the [default Pool](https://github.com/Russian-Dude/exECS/wiki/Poolable#default-pool) and queue it
* `queueEvent<MyEvent>(EventPriority.CRITICAL)` - obtain [Poolable](https://github.com/Russian-Dude/exECS/wiki/Poolable) Event from the [default Pool](https://github.com/Russian-Dude/exECS/wiki/Poolable#default-pool) and queue it with custom priority
* `queueEvent<MyEvent> { value = 717 }` - obtain [Poolable](https://github.com/Russian-Dude/exECS/wiki/Poolable) Event from the [default Pool](https://github.com/Russian-Dude/exECS/wiki/Poolable#default-pool), customize it and queue it
* `queueEvent<MyEvent>(EventPriority.CRITICAL) { value = 717 }` - obtain [Poolable](https://github.com/Russian-Dude/exECS/wiki/Poolable) Event from the [default Pool](https://github.com/Russian-Dude/exECS/wiki/Poolable#default-pool), customize it and queue it with custom priority

# Poolable Events

Just like any other class, Events can be [Poolable](https://github.com/Russian-Dude/exECS/wiki/Poolable). By default, Poolable Events will be automatically returned to the [Pool](https://github.com/Russian-Dude/exECS/wiki/Poolable) from which they were obtained, after being fired. This behavior can be changed separately for any [World](https://github.com/Russian-Dude/exECS/wiki/World) instance by specifying the `world.configuration.autoReturnPoolableEventsToPool` property.

# Default events

There are some Events that will be fired by the exECS itself in certain circumstances:

* `ActingEvent` - the main Event of the exECS. Queued at the start of every `World.act` method execution. Has custom priority of `EventPriority.HIGH` (it can be changed separately for any [World](https://github.com/Russian-Dude/exECS/wiki/World) instance by specifying the `world.configuration.actingEventPriority` property).
* `ComponentAddedEvent` - queued when a [Component](https://github.com/Russian-Dude/exECS/wiki/Component) is added to an [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity). Contains information about the added [Component](https://github.com/Russian-Dude/exECS/wiki/Component), the [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) to which it was added, and the replaced [Component](https://github.com/Russian-Dude/exECS/wiki/Component) if the added [Component](https://github.com/Russian-Dude/exECS/wiki/Component) replaced it.
* `ComponentRemovedEvent` - queued when a [Component](https://github.com/Russian-Dude/exECS/wiki/Component) is removed from an [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity). Contains information about the removed [Component](https://github.com/Russian-Dude/exECS/wiki/Component) and the [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) from which it was removed
* `ComponentChangedEvent` - queued when a [ObservableComponent](https://github.com/Russian-Dude/exECS/wiki/Component#observable-components) is changed. Contains `ComponentChange`, specified by changed Component.
* `EntityAddedEvent` - queued when an [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) is entered the [World](https://github.com/Russian-Dude/exECS/wiki/World). Contains information about the added [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity)
* `EntityRemovedEvent` - queued when an [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) is removed from the [World](https://github.com/Russian-Dude/exECS/wiki/World). Contains information about the removed [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity)
* `ChildEntityAddedEvent` - queued when an [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) is added as a child to another Entity
* `ChildEntityRemovedEvent` - queued when a child [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) is removed from a parent Entity

All default Events described above, except for the `ActingEvent` will be queued only when there is at least one EventSystem that is subscribed to it. Component type of the component-related events specified in the Event subscription affects whether these events will be queued.