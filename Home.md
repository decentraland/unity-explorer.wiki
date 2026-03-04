# Unity Explorer

> **Note:** The documentation has been migrated to the main repository. The canonical and most up-to-date version can be found at [docs/README.md](https://github.com/decentraland/unity-explorer/blob/dev/docs/README.md).

Welcome to the official documentation for Unity Explorer — the Decentraland client built on Unity. This wiki covers architecture, development standards, feature guides, and tooling.

---

## Getting Started
- **[[Setup]]** — SSH, GPG, LODs, and environment setup
- **[[Getting Started|Getting-Started]]** — Scene loaders and Unity project entry points
- **[[Working with Explorer Packages|Working-with-Unity-Explorer-Packages]]** — Managing private UPM packages

## Contributing
- **[[Branch & PR Standards|Branch-and-PR-standards]]** — Branches, PRs, commits, and merge policy
- **[[Code Style Guidelines|Code-Style-Guidelines]]** — Naming, formatting, and ordering conventions
- **[[Standards]]** — Memory, GC, performance, tests, and error handling

## Architecture
- **[[Architecture Overview|Architecture-Overview]]** — ECS concepts, dependency management, containers, and abstractions
- **[[Directories & Assemblies|Directories-and-Assemblies-Structure]]** — Project folder structure and assembly rules
- **[[Systems]]** — ECS system lifecycle, streamables, and scene bounds
- **[[Scene Runtime|Scene-Runtime]]** — SDK7 scene execution, CRDT bridge, and JS modules
- **[[MVC]]** — UI architecture: controllers, views, and the MVC manager
- **[[Third-Party Libraries|Third-Party-Libraries]]** — ArchECS, ClearScript, and Sentry

## Development Guides
- **[[Development Guide|Development-Guide]]** — ECS system/component design patterns, queries, cleanup, and singletons
- **[[Async Programming|Async-Programming]]** — Detached flows, cancellation, and exception-free async
- **[[Implement SDK Components|How-to-implement-new-SDK-Components]]** — Step-by-step guide for new SDK7 components
- **[[Feature Flags|Feature-flags]]** — Fetching and checking feature flags at runtime
- **[[Features Registry|Features-Registry]]** — Centralized feature state registry
- **[[App Arguments|App-arguments]]** — Command-line flags and launch parameters

## Core Systems
- **[[Asset Promises|Asset-Promises]]** — Asynchronous asset loading with ECS promises
- **[[Asset Bundles Conversion|Asset-Bundles-Conversion]]** — GLTF to Asset Bundle conversion pipeline
- **[[Web Requests Framework|Web-Requests-Framework]]** — Allocation-free web requests with retry policies
- **[[Memory & Resource Unloading|Memory-Budgeting-&-Resource-Unloading]]** — Memory budgeting and cache unloading strategies
- **[[Network Synchronization|Network-synchronization-intricacies]]** — Entity sync via LiveKit in worlds and Genesis City
- **[[Diagnostics]]** — ReportHub logging system and Sentry integration

## Avatar System
- **[[Avatar Rendering|Avatar-Rendering]]** — GPU skinning, compute shaders, and cel-shading
- **[[Emotes]]** — Emote loading, animation controllers, and pooling
- **[[Skeleton Loading Animation|Skeleton-loading-animation]]** — Bone animations for loading states
- **[[Avatar Animation for Demos|Avatar-animation-for-demos-using-Timeline]]** — Using Unity Timeline for demo recordings

## Chat & Social
- **[[Chat]]** — Chat system architecture, state machine, and MVP structure
- **[[Chat Emojis|Chat-Emojis]]** — Emoji atlas creation and TextMesh Pro integration
- **[[Chat History Storage|Chat-history-local-storage]]** — Local encrypted chat history persistence

## Features & UI
- **[[Locomotion]]** — Character movement, jumping, sprinting, and IK
- **[[Landscape]]** — Procedural terrain generation
- **[[Notifications]]** — Remote notification polling and display
- **[[Generic Context Menu|Generic-context-menu]]** — Dynamic context menu components
- **[[Quality Settings|Quality-Settings]]** — Graphics quality levels and renderer configuration
- **[[Settings Panel|Settings-panel]]** — Modular settings panel architecture
- **[[Shared Space Manager|Shared-Space-Manager]]** — Coordinated UI panel visibility management
- **[[Visibility Component Propagation|Visibility-Component-Propagation-Handling]]** — SDK visibility component inheritance rules

## Authentication & Web3
- **[[Web3 & Authentication|Web3,-Authentication,-Web3Identity-&-Signatures]]** — Wallet signing, ephemeral addresses, and auth chains
- **[[IPFS Realms|IPFS-Realms]]** — Publishing entities to IPFS catalysts

## Testing & Debugging
- **[[Connect to Local Scene|How-to-connect-to-a-local-scene-(Unity-Editor---Custom-Build---Latest-Released-Build)]]** — Running and connecting to local SDK7 scenes
- **[[Master of Bots|Master-Of-Bots]]** — Simulating multiple bot users for load testing
- **[[Override Debug Log Matrix|Override-the-Debug-Log-Matrix-on-Build]]** — Runtime log severity overrides
- **[[Performance Benchmark|Performance-Benchmark]]** — Generating PDF benchmark reports

## Build & CI
- **[[Build & CI|Build-and-CI]]** — GitHub workflows, Python build handler, and Unity Cloud
- **[[Unity Upgrades|Unity-Upgrades]]** — Handling Unity version upgrades and CI images
- **[[Troubleshooting Missing Docker Images|Troubleshooting-Missing-UnityCI-Docker-Images]]** — Fixing missing UnityCI Docker images
