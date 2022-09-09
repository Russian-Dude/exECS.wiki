This page covers the step-by-step creation of a simple exECS project. The main goal of this project is not to create a real-world useful application but to explain the basic concepts of the exECS.

We will simulate some dots flying around in 2D space, each with its own name and score. Every time a dot will cross the border of the square in which these dots are flying, it will get a score point, turn around, and a "BANG!" message will be printed. When the dot reaches 100 points, a congratulatory message will be printed.

We will start by creating Component types that will determine the properties of our points in space - position, and speed. To create a new Component type, simply implement the `Component` interface:

```kotlin
class PositionComponent(var x: Int, var y: Int) : Component

class SpeedComponent(var x: Int, var y: Int) : Component
```

Next, we need to write the logic of moving our dots in space. To simplify, we will discretely move a dot by the value of its speed. While all the data should be stored in Components, all logic should be described in Systems. There are 5 different [System types](https://github.com/Russian-Dude/exECS/wiki/System#overview) you can extend your System from. In our case, we need a System that will iterate over the Entities with specified Component types every "tick" so we will use `IterableActingSystem`. Our System must iterate over the Entities that have both position and speed, in other words, it must be subscribed to the Entities with Components composition that meets the [condition](https://github.com/Russian-Dude/exECS/wiki/System#subscribing-to-component-composition-conditions) of having both `PositionComponent` and `SpeedComponent`. To declare this condition we pass class references of these Components separated by the `and` infix function to the constructor, to the `allOf` named argument:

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