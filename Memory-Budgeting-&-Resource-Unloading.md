# Memory Budgeting
Memory budgeting in Unity is essential for maintaining system stability and preventing memory overflow and crashes by keeping memory usage within set limits. It ensures smooth application performance across various platforms with different hardware capacities. This approach also aids in efficient resource management, allowing for strategic asset loading and unloading decisions.

In the project, central component of the memory budgeting system is `MemoryBudgetProvider`. It provides information about relation of currently used memory to the total system memory. It has following dependecies:
1. `IProfilingProvider` provides information about current memory usage by reading it from respective Unity built-in `ProfilerRecorder`
2. `ISystemMemory` provides information about total available system memory. Polymorphism should be used to access data on different devices.
3. `MemoryBudgetProvider` implements `IConcurrentBudgetProvider` and uses data from `IProfilingProvider` to understand its relation to the total system memory from `ISystemMemory` and relates it to the respective threshold. It will return false for `TrySpendBudget()` call if the memory usage is in the Full threshold (defined by settings as a certain percentage of total system memory).

### Usage in Loading scenario
Similarly to other budget providers, this `MemoryBudgetProvider` then is used by different systems that are potentially can lead to memory consumption. Such systems prevent loading flow when the budget cannot be spend. Examples could be found in `CreateGltfAssetFromAssetBundleSystem ` and `DeferredLoadingSystem`. 

```mermaid
---
title: Memory Budgeting for Loading
---
classDiagram

class ClientSystem["System that utilize memory budget"]
class IConcurrentBudgetProvider {+TrySpendBudget() bool }    

ClientSystem --> IConcurrentBudgetProvider : Uses TrySpendBudget() in its own loading logic
IConcurrentBudgetProvider <|-- MemoryBudgetProvider  : implements
MemoryBudgetProvider --> IProfilingProvider : get currently used memory
MemoryBudgetProvider --> ISystemMomery : get total available memory
```

# Resources Unloading
In scenarios where memory consumption approaches or exceeds critical levels, it becomes imperative to alleviate this pressure by strategically unloading resources that are no longer necessary. The objective of resource unloading is to free up memory space, making it available for new or more relevant resources required for the current user experience. This is achieved by several components:

1. **`ReleaseMemorySystem`** continuously monitors memory usage (provided by `MemoryBudgetProvider`). When the threshold, defined in the settings, is reached or exceeded, it triggers the resource unloading mechanism. This mechanism should be intelligent and selective, focusing on resources that have minimal impact on user experience or those that are easily reloadable when needed again. Currently, it focuses on cleaning most resource expensive caches and pools based on the strategy of prioritizing the unloading of least recently used (LRU) entries. This is achieved by calling `CacheCleaner` class. 
2. **`CacheCleaner`**: This class encapsulates the logic for resource clearance. It employs a visitor pattern, wherein various caches and pools are registered. Upon being triggered by the `ReleaseMemorySystem`, the `CacheCleaner` executes the unloading of registered pools and caches in a predefined sequence and chunk sizes. While this simple and straightforward manner is effective for now, there's potential for future enhancements. These improvements could involve more advanced unloading strategies or dynamic adjustments to better suit changing system demands, as well as providing different clearance strategies for different memory usage thresholds.
3. **Disposal in Pools and Caches**: Each pool and cache is designed with unloading functionalities. Caches follow an LRU-based approach, leveraging priority queues to identify and unload less needed items. Pools, derived from Unity's standard pools, incorporate a unique chunk-based clearance method.  All unloading operations are conducted within the constraints of FrameTime budgeting, ensuring that these unloading activities are performed efficiently, maintaining the system's optimal performance.

## Chains of Referencing and Dereferencing 

# Debug and Profiling
## Profiling Counters and Markers
## Debug view
## Tests