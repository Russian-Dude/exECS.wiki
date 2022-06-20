# Overview

Poolables can be reused after they are no longer needed, resulting in fewer object instantiations and GC calls. To make your class Poolable, implement `Poolable` interface. To use Poolable properly do not create it manually, obtain it from Pool instead. When Poolable is no longer needed you can return it to the Pool, calling `Poolable.returnToPool()`.

Poolable [Components](https://github.com/Russian-Dude/exECS/wiki/Component) will be returned to the Pool automatically as soon as they will not be plugged to any [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity).

Poolable [Events](https://github.com/Russian-Dude/exECS/wiki/Event) will be returned to the Pool automatically after they are fired.

**_Do not manually return Poolable [Components](https://github.com/Russian-Dude/exECS/wiki/Component) and [Events](https://github.com/Russian-Dude/exECS/wiki/Event) if they are already used in the [World](https://github.com/Russian-Dude/exECS/wiki/World)_**.

# Default Pool

ExEcs will attempt to create a default Pool for every Poolable class in the project. In order for the default Pool to be created, at least one constructor of Poolable class should have no arguments or all arguments must be optional. Priority of constructors default Pool will look for is as follows:

1. Constructor annotated with @ConstructorForDefaultPool. If annotated constructor has non optional arguments, or more than one constructor is annotated, an exception will be thrown
2. Primary constructor
3. Other constructors

To obtain Poolable from the default Pool, call one of this top level functions:
* `fromPool<T>()`
* `fromPool(cl: KClass<T>)`
* `fromPool(cl: KClass<T>, apply: T.() -> Unit)` - obtain and configure
* `fromPool<T>(apply: T.() -> Unit)` - obtain and configure

See also: 
* [add component from default Pool](https://github.com/Russian-Dude/exECS/wiki/Entity#add-component)
* [queue event from default Pool](https://github.com/Russian-Dude/exECS/wiki/Event#queue-an-event).