# Concept

<img width="1149" alt="image" src="https://github.com/decentraland/unity-explorer/assets/118179774/94efb171-74fe-453f-9cad-9d4bffc36545">


Scene downloading is initiated from Unity's ECS systems. The downloading itself is performed via the usual `UnityWebRequest`. `ISceneFactory` is responsible for doing this in an `async` manner.
`ISceneFactory` exposes additional overloads to create scenes from files for testing purposes.

The scene itself is represented by `ISceneFacade`. It has the following capabilities:
- `StartUpdateLoop`
- `SetTargetFPS`: the update frequency of JS Scene is controlled from C#
- `DisposeAsync`

When the scene is created its life cycle is controlled by `ECS`. `ISceneFacade` is added as a component to the entity representing the scene.

The process of scene downloading is described in detail in a [separate section](#scene-downloading).

When the scene code along the modules is loaded `SceneRuntimeImpl` is responsible for creating a separate instance of the execution engine via [[ ClearSript | plugins#clearscript ]].

> ⚠️ There is no such concept as engine pooling: every scene creates a unique instance, and when it goes out of scope the instance is disposed of. It creates a considerable GC pressure but `ScriptEngine` is not reusable. `ClearScript` takes care of disposing of unmanaged resources.

Proceed to [[ Systems | systems#scene-lifecycle ]] to familiarize yourself with the ECS systems that manage the scenes' life cycle.

# Scene Downloading
TODO insert a principle scheme


# CRDT - ECS World synchronization

