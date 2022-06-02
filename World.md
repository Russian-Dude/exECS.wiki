# Overview

Worlds are the core elements of exECS. Every World instance stores [Systems](https://github.com/Russian-Dude/exECS/wiki/System) and [Components](https://github.com/Russian-Dude/exECS/wiki/Component), maintains relations between [Entities](https://github.com/Russian-Dude/exECS/wiki/Entity) and [Components](https://github.com/Russian-Dude/exECS/wiki/Component), updates [Systems](https://github.com/Russian-Dude/exECS/wiki/System) subscriptions to [Components](https://github.com/Russian-Dude/exECS/wiki/Component) and [Events](https://github.com/Russian-Dude/exECS/wiki/Event), fires queued [Events](https://github.com/Russian-Dude/exECS/wiki/Event) and process through the registered [Systems](https://github.com/Russian-Dude/exECS/wiki/System).

# Registering Systems
Call `World.addSystem(system: System)` to register [System](https://github.com/Russian-Dude/exECS/wiki/System).

Call `World.removeSystem(system: System)` to unregister [System](https://github.com/Russian-Dude/exECS/wiki/System).

Call `World.getSystem<T : System>() : T?` to get registered [System](https://github.com/Russian-Dude/exECS/wiki/System) of the given class.

[Systems](https://github.com/Russian-Dude/exECS/wiki/System) are processed in the order they are registered.

# Processing

Call `World.act(delta: Double)` every time you need to process your world.

Each time the `act` is called, the following happens:
1) If needed, [Systems](https://github.com/Russian-Dude/exECS/wiki/System) updates the list of [Entities](https://github.com/Russian-Dude/exECS/wiki/Entity) they interested in based on changes in the composition of their [Components](https://github.com/Russian-Dude/exECS/wiki/Component) and changes in the presence of [Entities](https://github.com/Russian-Dude/exECS/wiki/Entity) in the World. This also happens before processing every [System](https://github.com/Russian-Dude/exECS/wiki/System) if needed;
2) For every [Component](https://github.com/Russian-Dude/exECS/wiki/Component) or [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) that was added or removed during the previous act call, the corresponding [Events](https://github.com/Russian-Dude/exECS/wiki/Event#default-events) fired;
3) [Poolable](https://github.com/Russian-Dude/exECS/wiki/Poolable) [Components](https://github.com/Russian-Dude/exECS/wiki/Component) that are no longer connected to any [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) are returned to the [Pool](https://github.com/Russian-Dude/exECS/wiki/Poolable);
4) Acting [Event](https://github.com/Russian-Dude/exECS/wiki/Event) fired;
5) Custom [Events](https://github.com/Russian-Dude/exECS/wiki/Event) fired in the order in which they were queued;
6) Actions from points 1 and 2 if necessary.
