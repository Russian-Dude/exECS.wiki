This page covers the step-by-step creation of a simple exECS project. The main goal of this project is not to create a real-world useful application but to explain the basic concepts of the exECS.

We will simulate some dots flying around in 2D space, each with its own name and score. Every time a dot will cross the border of the square in which these dots are flying, it will get a score point, turn around, and a "BANG!" message will be printed. When the dot reaches 100 points, a congratulatory message will be printed.

We will start by creating Component types that will determine the properties of our points in space - position, and speed. To create a new Component type, simply implement the `Component` interface:

```kotlin
class PositionComponent(var x: Int, var y: Int) : Component

class SpeedComponent(var x: Int, var y: Int) : Component
```

Next, we need to write the logic of moving our dots in space. To simplify, we will discretely move a dot by the value of its speed. While all the data should be stored in Components, all logic should be described in Systems. There are 5 different [System types](https://github.com/Russian-Dude/exECS/wiki/System#overview) you can extend your System from. In our case, we need a System that will iterate over the Entities with specified Component types every "tick" so we will use `IterableActingSystem`. Our System must iterate over the Entities that have both position and speed, in other words, it must be subscribed to the Entities with Components composition that meets the [condition](https://github.com/Russian-Dude/exECS/wiki/System#subscribing-to-component-composition-conditions) of having both `PositionComponent` and `SpeedComponent`. To declare this condition we pass class references of these Components separated by the `and` infix function to the super constructor, to the `allOf` named argument:

```kotlin
class MovingSystem : IterableActingSystem(allOf = PositionComponent::class and SpeedComponent::class) {

    override fun act(entity: Entity) {

        val speedComponent = entity.getComponent<SpeedComponent>()!!
        val positionComponent = entity<PositionComponent>()!! // a shorter form of writing getComponent

        positionComponent.x += speedComponent.x
        positionComponent.y += speedComponent.y
    }
}
```

Now we need to actually create our dots (Entities with position and speed Components) and register `MovingSystem`. Everything that happens with exECS elements must happen in the context of the World.

```kotlin
fun main() {

    val world = World()

    // Auto-registration of Systems will create and register all Systems available in the classpath.
    // Auto-registration can be configured, but we will stick to the default implementation.
    // Alternatively, Systems can be registered one by one
    world.autoRegisterSystems()

    world.createEntities(
        amount = 100,
        { PositionComponent(Random.nextInt(1, 99), Random.nextInt(1, 99)) },
        { SpeedComponent(Random.nextInt(1, 15), Random.nextInt(1, 15)) },
    )
    
    // world.act method starts a new "tick"
    for (i in 0..10000) {
        world.act()
    }

}
```

Now we need to check if our Entities crossed the border. There are three actions we need to perform on this event - turn the dot around, print the "BANG!" message, and increase the score. We will start with the first two. Surely, we can create two Systems that will iterate over the Entities, check if the dot is crossed the border, and perform some action. However, this means that we will need to iterate over the Entities twice. Plus, our Systems will be responsible both for their main action and for checking crossing the border. To solve both of these issues we will use an Event. To create a new Event type simply implement the `Event` interface. We will also make our Event [Poolable](https://github.com/Russian-Dude/exECS/wiki/Poolable) to avoid the creation of new instances every time we need to queue a new one.

```kotlin
class CrossBorderEvent(var entity: Entity = Entity.NO_ENTITY) : Event, Poolable
```

Now we will create a System that will detect if some dot is crossed the border and if so, queue our `CrossBorderEvent`.

```kotlin
class BorderDetectionSystem : IterableActingSystem(only = PositionComponent::class) {

    // We will describe border length here, in the System, to simplify
    private val borderLength = 1000

    override fun act(entity: Entity) {
        val position = entity<PositionComponent>()!!
        if (position.x > borderLength || position.x < 0 || position.y > borderLength || position.y < 0) {
            queueEvent<CrossBorderEvent> { this.entity = entity } // queue event directly from the default pool
        }
    }
}
```

Now, our new Systems should not iterate between Entities, instead, they must subscribe to our Event. To implement such behavior both of them will extend the `EventSystem`. To specify to which Event System must be subscribed, simply declare the Event type in the generic.

```kotlin
class TurnSystem : EventSystem<CrossBorderEvent>() {

    override fun eventFired(event: CrossBorderEvent) {
        val speedComponent = event.entity<SpeedComponent>() ?: return
        speedComponent.x *= -1
        speedComponent.y *= -1
    }
}

class PrintBangSystem : EventSystem<CrossBorderEvent>() {

    override fun eventFired(event: CrossBorderEvent) {
        println("BANG")
    }
}
```

Next, we need to increase the score of the dot that crossed the border. However, we also want to print a congratulatory message when the score reaches 100. It can be done by using the `ObservableComponent`. The very essence of a Component that reports its changes is contrary to using Components only as data storages. At the same time, such an opportunity seems convenient and useful. Therefore, exECS provides a set of classes that allow you to leave all the notification logic to the exECS and continue using ObservableComponents as data classes (see [wiki](https://github.com/Russian-Dude/exECS/wiki/Component#observable-components) for details).

```kotlin
class ScoreComponent : ObservableIntComponent(), UniqueComponent
```

Also, we will define the names of our dots as Component implementing `ImmutableComponent`. This not only explicitly shows that data in our Component is immutable but also allows us to use not only type while creating a System subscription (see [wiki](https://github.com/Russian-Dude/exECS/wiki/Component#immutable-components) for details). We will not use this feature in this example but marking a Component with immutable data as `ImmutableComponent` is a good practice.

```kotlin
class NameComponent(val name: String) : ImmutableComponent
```

By this point, all we have left to do is to create our Systems for increasing the score and congratulations. Do not forget that we will need to create our dot Entities with `NameComponent` and `ScoreComponent`.

```kotlin
class ScoreSystem : EventSystem<CrossBorderEvent>() {

    override fun eventFired(event: CrossBorderEvent) {
        val scoreComponent = event.entity<ScoreComponent>() ?: return
        scoreComponent += 1
    }
}


class CongratsSystem : EventSystem<ComponentChangedEvent<ScoreComponent>>() {

    override fun eventFired(event: ComponentChangedEvent<ScoreComponent>) {

        // type of event.change resolved as IntChange because ScoreComponent implements ObservableIntComponent
        val score = event.change.newValue

        if (score != 100) return

        // we can get entity from the component because ScoreComponent implements UniqueComponent
        val entity = event.component.getEntity()

        val name = entity<NameComponent>()?.name ?: "Unnamed"
        println("Congratulations to $name for reaching 100 points!")
    }
}
```

Thats it! Check other wiki pages for further information and features explanations.