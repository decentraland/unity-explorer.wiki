# Design systems
`Systems` must be the only authoring point for any logic executed on entities. **It's strictly forbidden** to initiate any manipulation with entities **outside of systems**.
Though, they can call into their dependencies and pieces of logic isolated in their own files and classes.

Systems **can't** contain any collections of components or entities that persist through multiple frames: everything should be stored in `ECS` directly.

Systems **can** contain temporary collections used for data aggregation: take a look at `DeferredLoadingSystem.cs`

## How to construct:
Systems may accept shared dependencies in the `.ctor` such as:
- Settings that apriori exist in a single instance: Quality, Partitioning, etc.
- Pool Providers
- Utility functionality (that for some reason is not `static`)
- Configuration dedicated to the given system only, strategies and factories that are injected from the upper level: e.g. `IConcurrentBudgetProvider`

## Follow Single Resposibility
Every system should execute a limited scope of responsibilities. It should be reflected in its name.
There is no strict rule of how many queries it should have but if it grows beyond **200** lines of code consider splitting it in `static` counterparts.

## How to write queries


## How to test systems


# Manipulate entities

## Common Mistakes