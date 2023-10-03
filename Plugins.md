# ArchECS

For maximum performance we utilise [ArchECS](https://github.com/genaray/Arch) which is a high-performance C# based Archetype & Chunks [Entity Component System](https://www.wikiwand.com/en/Entity_component_system) (ECS) for game development and data-oriented programming.

# ClearScript

Decentraland relies on JavaScript as part of the SDK to [create scenes](https://docs.decentraland.org/creator/development-guide/coding-scenes/). So we can embed these scenes and execute them we use [ClearScript](https://github.com/microsoft/ClearScript). 

We have a [forked version](https://github.com/decentraland/ClearScript) which includes some memory allocation improvements. 
## How to upgrade ClearScript
- Merge changes from the vanilla repo to our own. Likely you will have conflict so this process should be paid attention to
- Build from our repo [following the official instruction](https://microsoft.github.io/ClearScript/Details/Build.html). Currently, this process is not automated and should be done locally
- Replace DLLs in `Plugins/ClearScript` folder
  - Native libraries for each platform can be taken from the official Nuget as we don't make any changes to them
  - Managed libraries are produced by building from the fork
