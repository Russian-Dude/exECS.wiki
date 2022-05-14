# System

Systems are classes that contain logic that is applied to data in components.

There are following main types of Systems in exECS:

|  |  |
|---|---|
| [**System**](https://github.com/Russian-Dude/exECS/wiki/_new#basic-system) | The most simplistic System, superclass of all systems. Extending this class is well suited for creation of utility systems |
| **SimpleEventSystem** | Acts every time an Event of a type this system is subscribed to is fired |
| **EventSystem** | Acts every time an Event of a type this system is subscribed to is fired, iterating through the Entities in the world, that match this system aspect |
| **SimpleActingSystem** | Acts every World act call |
| **ActingSystem** | Acts every World act call, iterating through the Entities in the world, that match this system aspect |


Systems with "Simple" prefix in thier names does not iterate through an entities, instead they will be called once an event they subscribed to is called.

## Basic System
The most simplistic System type.
Since basic Systems does not subscribe to events, they will not be called during the call to the `World.act()` method.
Well suited for being utils classes.

To create your own basic System extend System class: `class MySystem : System()`

## Simple Event System

Acts every time an Event of a type this system is subscribed to is fired.

To create your own system, extend SimpleEventSystem class and pass Event type as generic parameter: `class MySystem : SimpleEventSystem<MyEvent>()` and implement `fun eventFired(event: MyEvent)` method.

Subscriptions to Events are polymorphic - Events that extend Event type this system is subscribed to will trigger this system as well.

Event type should be specified explicitly.

## Simple Acting System

Acts every World act call. In fact this is an EventSystem subscribed to ActingEvent.

To create your own system, extend SimpleActingSystem: `class MySystem : SimpleActingSystem()` and implement `fun act(delata: Double)` method.

## Event System

