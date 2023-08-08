# ECS
Systems - TODO
Entities - TODO
Components - TODO
Worlds - TODO

The ECS concepts are very well described in the [Unity Entities documentation](https://docs.unity3d.com/Packages/com.unity.entities@1.0/manual/concepts-intro.html)


## ECS and OOP
`ECS` is an architectural pattern that does not benefit much from the traditional OOP principles.

### Abstraction
You can't operate with systems and components in an abstract way: neither instantiate systems and then reference them anyhow nor query components by a base type or an interface.

The following use cases can be considered for interfaces:
- generic constraints

### Polymorphism and Inheritance
It's not prohibited for systems to have a common behavior in a base class

### Generics
Both components and systems can be generic. There are no limitations. Though you can't specify a dependency on an open generic type. See [Systems Dependencies Section](#dependencies)

### Events/Callbacks

## ECS and asynchronous programming


## Systems Responsibilities

### Dependencies

### No Goes
- Store the state of components: everything related to the components must be stored in the ECS World

## Components
In `ECS` components may contain data only and must not contain any logic executed on components. For simplification components apart from the data itself may execute the following responsibilities:
- Encapsulate a pool solely dedicated to this component type or its fields.
- Provide a static factory method
- Provide a non-empty constructor

In `Arch` both classes (reference types) and structures (value types) can be added as components.

In order to reduce memory footprint and simplify lifecycle management it's **preferred to use structures wherever possible**. However, there are several cases when the usage of classes is favorable:
- Adding existing classes whose lifecycle is handled outside of ECS as components, e.g. `ISceneFacade` and `Protobuf` instances
- Referencing a component that can be changed outside of the current `World`