# World

Worlds are the core elements of exECS. Every World instance stores Systems and Components, maintains relations between Entities and Components, updates Systems subscriptions to Components and Events, fires queued Events and process through the registered Systems.

### Registering Systems
Call `World.addSystem(system: System)` to register System.

Call `World.removeSystem(system: System)` to unregister System.

Call `World.getSystem<T : System>() : T?` to get registered System of the given class.

Systems are processed in the order they are registered.

### Processing

Call `World.act(delta: Double)` every time you need to process your world.

Each time the `act` is called, the following happens:
1) If needed, Systems updates the list of entities they interested in based on changes in the composition of their Components and changes in the presence of Entities in the World. This also happens before processing every System if needed;
2) For every Component or Entity that was added or removed during the previous act call, the corresponding events fired;
3) Poolable components that are no longer connected to any entity are returned to the pool;
4) Acting event fired;
5) Custom Events fired in the order in which they were queued;
6) Actions from points 1 and 2 if necessary.
