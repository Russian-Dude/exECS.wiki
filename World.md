# Overview

Worlds are the core elements of the exECS. All other elements such as [Events](https://github.com/Russian-Dude/exECS/wiki/Event), [Entities](https://github.com/Russian-Dude/exECS/wiki/Entity), [Components](https://github.com/Russian-Dude/exECS/wiki/Component), and [Systems](https://github.com/Russian-Dude/exECS/wiki/System) work and interact with each other only in the context of the World they belong to.

All data contained in the World is processed every time the `world.act` method is called.

By default, new World instances will be created with the configuration specified by the `ExEcsGlobalConfiguration.worldDefaultConfiguration`. Configuration can be changed during the creation with the builder, or later, by using `world.configuration` property.

