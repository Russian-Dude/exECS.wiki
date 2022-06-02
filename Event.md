# Overview

Events are preffered way to communicate between [Systems](https://github.com/Russian-Dude/exECS/wiki/System). To create your own Event implement `Event` interface.

# Queue an event

Queue event methods can be called on [World](https://github.com/Russian-Dude/exECS/wiki/World) instances and on [System](https://github.com/Russian-Dude/exECS/wiki/System) instances. Queue Event from [System](https://github.com/Russian-Dude/exECS/wiki/System) will queue Event to the [World](https://github.com/Russian-Dude/exECS/wiki/World) this [System](https://github.com/Russian-Dude/exECS/wiki/System) is registered into.

* `queueEvent(event: Event)` - queue an instance of Event
* `queueEvent<T>()` - obtain [Poolable](https://github.com/Russian-Dude/exECS/wiki/Poolable) Event from [default Pool](https://github.com/Russian-Dude/exECS/wiki/Poolable#default-pool) and queue it
* `queueEvent<T>((T) -> Unit)` - obtain [Poolable](https://github.com/Russian-Dude/exECS/wiki/Poolable) Event from [default Pool](https://github.com/Russian-Dude/exECS/wiki/Poolable#default-pool), customize it and queue it

[Poolable](https://github.com/Russian-Dude/exECS/wiki/Poolable) Events will be returned to the [Pool](https://github.com/Russian-Dude/exECS/wiki/Poolable) from which they were obtained, after they fired.

# Default events

This Events will be fired by the exECS. Note, that they are maintained by different queue in the EventBus (see: [world processing](https://github.com/Russian-Dude/exECS/wiki/World#processing))

* ComponentAddedEvent - queued when a [Component](https://github.com/Russian-Dude/exECS/wiki/Component) is added to an [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity). Contains information about the added [Component](https://github.com/Russian-Dude/exECS/wiki/Component), the [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) to which it was added, and the replaced [Component](https://github.com/Russian-Dude/exECS/wiki/Component) if the added [Component](https://github.com/Russian-Dude/exECS/wiki/Component) replaced it
* ComponentRemovedEvent - queued when a [Component](https://github.com/Russian-Dude/exECS/wiki/Component) is removed from an [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity). Contains information about the removed [Component](https://github.com/Russian-Dude/exECS/wiki/Component) and the [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) from which it was removed
* EntityAddedEvent - queued when an [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) is entered the [World](https://github.com/Russian-Dude/exECS/wiki/World). Contains information about the added [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity)
* EntityRemovedEvent - queued when an [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) is removed from the [World](https://github.com/Russian-Dude/exECS/wiki/World). Contains information about the removed [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity)