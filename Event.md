# Overview

Events are preffered way to communicate between Systems. To create your own Event implement `Event` interface.

# Queue an event

Queue event methods can be called on World instances and on System instances. Queue Event from System will queue Event to the world this system is registered into.

* `queueEvent(event: Event)` - queue an instance of Event
* `queueEvent<T>()` - obtain poolable Event from default Pool and queue it
* `queueEvent<T>((T) -> Unit)` - obtain poolable Event from defaul Pool, customize it and queue it

Poolable Events will be returned to the Pool from which they were obtained, after they fired.

# Default events

This Events will be fired by the exECS. Note, that they are maintained by different queue in the EventBus (see: [world processing](https://github.com/Russian-Dude/exECS/wiki/World#processing))

* ComponentAddedEvent - queued when a Component is added to an Entity. Contains information about the added Component, the Entity to which it was added, and the replaced component if the added component replaced it
* ComponentRemovedEvent - queued when a Component is removed from an Entity. Contains information about the removed Component and the Entity from which it was removed
* EntityAddedEvent - queued when an Entity is entered the World. Contains information about the added Entity
* EntityRemovedEvent - queued when an Entity is removed from the World. Contains information about the removed Entity