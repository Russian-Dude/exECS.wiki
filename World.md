# Overview

Worlds are the core elements of the exECS. All other elements such as [Events](https://github.com/Russian-Dude/exECS/wiki/Event), [Entities](https://github.com/Russian-Dude/exECS/wiki/Entity), [Components](https://github.com/Russian-Dude/exECS/wiki/Component), and [Systems](https://github.com/Russian-Dude/exECS/wiki/System) work and interact with each other only in the context of the World they belong to.

All data contained in the World is processed every time the `world.act` method is called. This processing consists of the following steps:
1. [Acting Event](https://github.com/Russian-Dude/exECS/wiki/Event#default-events) is queued
2. All queued Events are fired. Events that will be queued during the current execution of `world.act` will also be fired
    * 2.1. All Systems subscribed to the Event that was fired are processed. Systems subscriptions update before processing every System if necessary
3. Systems subscriptions are updated if necessary
4. The IDs of all removed Entities become available for reuse
5. [Poolable Components](https://github.com/Russian-Dude/exECS/wiki/Component#poolable-components) that were removed, are returned to the Pool

