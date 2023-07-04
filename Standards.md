# Memory Allocations

### Minimize Garbage Collection (GC) Pressure

Reduce the frequency and size of memory allocations to minimize the impact on garbage collection.
Reuse objects and data structures whenever possible instead of creating new ones.
Avoid creating temporary objects within frequently called methods or update loops.
Use Object Pooling:

### Implement object pooling to reuse frequently created and destroyed objects.

Pooling allows you to recycle objects instead of allocating and deallocating them, reducing GC overhead. We have some custom pooling classes available under Utility:

[Pools](https://github.com/decentraland/unity-explorer/tree/main/Explorer/Assets/Scripts/Utility/Pool)

[Thread Safe Pools](https://github.com/decentraland/unity-explorer/tree/main/Explorer/Assets/Scripts/Utility/ThreadSafePool)

### Optimize Data Structures:

Choose data structures that are efficient in terms of memory usage and access patterns.
For example, use lists or arrays instead of dictionaries or hash sets when a key-value mapping is not required.

### Be Mindful of Boxing and Unboxing
Minimize the use of boxing and unboxing operations, which can create unnecessary memory allocations.
Use generic collections and data structures to avoid boxing of value types.

### Use Structs for Small Data
For small, simple data structures, consider using structs instead of classes.
Structs are value types and are allocated on the stack, reducing memory overhead and GC pressure.

### Avoid String Concatenation

String concatenation using the "+" operator can create multiple intermediate string objects.
Instead, use StringBuilder or string.Format for efficient string concatenation and formatting. Avoid any string manipulation in hot paths.

### Dispose of Resources Properly:

If your code uses objects that implement the IDisposable interface (e.g., FileStream, Texture2D), ensure proper disposal.
Call Dispose() or use the "using" statement to release unmanaged resources promptly.


### Profile and Optimize

Always profile your code to identify memory allocation hotspots and optimize them.

Unity provides profiling tools like the Unity Profiler to help you identify performance bottlenecks and memory issues.

###  Use the Unity Memory Profiler:
Utilize the Unity Memory Profiler to analyze and optimize memory allocations.

###   Do not use LINQ, it allocates too much memory.

See: [https://www.jacksondunstan.com/articles/4840](https://www.jacksondunstan.com/articles/4840)

# Performance

# Tests

Newly written code should always utilise a reasonably high test coverage, we use the [NUnit](https://nunit.org/)and [NSubstitute](https://nsubstitute.github.io/) testing framework.

# Error Handling & Reporting