# ECS

The common ECS concepts are very well described in the [Unity Entities documentation](https://docs.unity3d.com/Packages/com.unity.entities@1.0/manual/concepts-intro.html). Here, the description of the concepts tailored to the project's needs is given.

## Entities
An `entity` represents an instance of something discrete:
- everything in ECS is represented by `entities`: there are no other means to express one's intentions
- `Entity` is a compound of one or more components: `entity` can't exist without components
- `Entity` is just an `integer` representation
- `Entity` exists only in the context of the `world` it was created in; in order to save an `entity` for "later" `EntityReference` should be used.
- `Entity` does not contain a reference to the `world` it was created in

### No Goes
- It's a bad practice to store `Entities` outside of ECS

## Components
`Components` contain data that systems can read or write.

In `ECS` components may contain data only and must not contain any logic executed on components. For simplification components apart from the data itself may execute the following responsibilities:
- Encapsulate a pool solely dedicated to this component type or its fields.
- Provide a static factory method
- Provide a non-empty constructor

In `Arch` both classes (reference types) and structures (value types) can be added as components.

In order to reduce memory footprint and simplify lifecycle management it's **preferred to use structures wherever possible**. However, there are several cases when the usage of classes is favorable:
- Adding `MonoBehaviors` directly: we follow a hybrid `ECS` approach so it is allowed to store Unity objects in `ECS` and access them from systems
- Adding existing classes whose lifecycle is handled outside of ECS as components, e.g. `ISceneFacade` and `Protobuf` instances
- Referencing a component that can be changed outside of the current `World`

Refer to [[ Design guidelines | how-to#design-components ]] for development practices.

## Systems
A system provides the logic that transforms [component](#components) data from its current state to its next state. For example, a system might update the positions of all moving entities by their velocity multiplied by the time interval since the previous update.

A system runs **on the main thread once per frame**. Systems are organized into a hierarchy of system groups that you can use to organize the order that systems should update in.

Systems in their group of responsibility (feature) rely on data produced in a certain order: by design, systems should have dependencies on each other in the form of `components` (data) produced and modified by them. This is the only allowed and needed type of communication between different systems.

Refer to [[ Design guidelines | how-to#design-systems ]] for development practices.

### Creation and Update Order
We are using a [separate library](https://github.com/mikhail-dcl/Arch.SystemGroups) that automates systems creation and their dependencies resolution.

## Worlds
A **world** is a collection of systems and entities. All worlds:
- are fully independent of each other, can't reference entities from other worlds
- can be disposed in separation
- may have a unique set of systems

 Currently, we have the following worlds:
- The global world. Exists in a single entity, instantiated in the very beginning:
   - Handles realm and scenes lifecycle
   - Handles Player and Camera entities
   - Handles Avatars received from comms
- Scene world. Each JavaScript scene is reflected onto an individual ECS World:
   - Peer communication and dependencies between worlds are strictly forbidden

## ECS and OOP
`ECS` is an architectural pattern that does not benefit much from the traditional OOP principles.

### Abstraction
You can't operate with systems and components in an abstract way: neither instantiate systems and then reference them anyhow nor query components by a base type or an interface.

The following use cases can be considered for interfaces:
- generic constraints

### Polymorphism and Inheritance
It's not prohibited for systems to have a common behavior in a base class

### Generics
Both components and systems can be generic. There are no limitations. Though you can't specify a dependency on an open generic type.

### Events/Callbacks
The callbacks mechanism is in contradiction with `ECS`: you should never create, subscribe to or store any `delegate`-like data.

It is also forbidden to propagate data from Unity objects to `Systems` via `events`.

The main reason for that is the lifecycle of the subscriptions: they can be invoked at any moment, while `Systems` should execute logic in their `Update` function only.

## ECS and asynchronous programming

`async/await` is a nice pattern, however, it does not fit `ECS` at all: still, it is possible to marry it with `systems`, though it's very hard to maintain. There is only one implementation of `gluing` two worlds together: `LoadSystemBase<TAsset, TIntention>`.

We should be very cautious in trying to implement more of them as the logic to keep everything intact is perplexed and hardly approachable.

In order to benefit from an asynchronous resolution there is a concept of `Promises`:
- It is represented by `AssetPromise<TAsset, TLoadingIntention>`
- Each `Promise` is an entity
- `Promise` is polled by a system each frame to check if it is resolved
- Once `Promise` is consumed by the system that originated it, the `entity` is destroyed

