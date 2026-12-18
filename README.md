# MaJuTiKi & Custom Engine

**Zero-GC C# 14 / .NET 10 · Vulkan 1.3 · Data-Driven Cube-Sphere Voxel Sandbox**

> **[English](#-english)** | **[Deutsch](#-deutsch)**

---

## 🇬🇧 English

**MaJuTiKi** is a post-apocalyptic multi-system sandbox game built from scratch on a fully custom **Zero-GC engine**. Instead of relying on bloated third-party engines, every subsystem—from world generation and analytical erosion to factory automation and reactive AI—is driven by deterministic memory layouts and fault-tolerant JSON registries.

### Core Architecture & Technical Highlights

- **Strict Zero-GC Hot Paths:** Built on `.NET 10 LTS` and `C# 14` (`AllowUnsafeBlocks = true`). Zero heap allocations, zero LINQ, and zero boxing inside simulation and meshing loops via `NativeMemory`, `Span<T>`, and blittable `unmanaged` structs.
- **22 Domain APIs & Explicit Constructor Injection:** Cleanly separated across 10 modular assemblies (`01_Foundation` through `10_Runtime_Server`). No hidden service locators; rendering (`08_Graphics_Vulkan`) has strictly read-only visibility of simulation state.
- **100% Data-Driven & Fault-Tolerant Registry:** Noise layers, erosion constants, biomes, blocks, machines, and recipes live in `.json` files compiled at load-time into `NativeMemory` lookup tables. Invalid mod files are quarantined and skipped without crashing, falling back safely to hardcoded **ID `0`** assets, with atomic double-buffered `F5` hot-reloading.
- **Voxel Tech & Analytical Terrain:** `0.5 m` voxels (`32³` chunks) rendered via **Vulkan 1.3** and **SDL3** using a dual-pass **MJT-Smooth** mesher (organic terrain + crisp 90° structural snapping), paired with `O(1)` analytical stream-power erosion and **Solis** shader integration.
- **20 Hz Deterministic Simulation & Gameplay:** Fixed-timestep simulation supporting factory logistics, survival mechanics, player-run shops & faction economies, reactive enemy evolution, and seamless **Cube-Sphere** space travel (`128-bit` space coordinates).

### Solution Structure

```text
MaJuTiKi/
├── src/
│   ├── 01_Foundation/          # 22 Domain APIs, NativeMemory, Math, Threading, Diagnostics
│   ├── 02_Platform/            # SDL3 windowing, input, and audio
│   ├── 03_Spatial_World/       # Voxel storage, data-driven NoiseKernel, Cube-Sphere space
│   ├── 04_Simulation_Core/     # 20 Hz deterministic physics, ECS, fluids, machines, survival
│   ├── 05_Intelligence_Agents/ # Navigation, utility AI, faction memory & mob evolution
│   ├── 06_Scripting_Modding/   # Fault-tolerant JSON compiler, schemas, JS/C# mod sandbox
│   ├── 07_Netcode_Replication/ # Binary protocol, client prediction, delta compression
│   ├── 08_Graphics_Vulkan/     # Vulkan 1.3 pipeline, ring-buffered mesh uploader, GLSL/Slang
│   ├── 09_Runtime_Client/      # EngineContext bootstrap, render loop, UI
│   └── 10_Runtime_Server/      # Headless dedicated server runtime
├── assets/                     # Data-driven blocks, biomes, machines, planets, shaders
├── mods/                       # External JSON, JS, and C# DLL mods
└── shaderpacks/                # Modular GLSL/Slang shader packs
```

### Build & Run

- **Prerequisites:** `.NET 10 SDK`, `Vulkan SDK` (`glslc`), `SDL3` runtime binaries.
- **Build:** `dotnet build MaJuTiKi.sln -c Release`
- **Run Client:** `dotnet run --project src/09_Runtime_Client -c Release`

---

## 🇩🇪 Deutsch

**MaJuTiKi** ist ein postapokalyptisches Multi-System-Sandbox-Spiel, das von Grund auf auf einer komplett eigenen **Zero-GC-Engine** entwickelt wird. Statt auf aufgeblähte Fremd-Engines zu setzen, basieren alle Subsysteme – von der Weltgenerierung und analytischen Erosion bis hin zu Fabrik-Automatisierung und reaktiver KI – auf deterministischen Speicher-Layouts und fehlertoleranten JSON-Registries.

### Architektur & Technische Highlights

- **Strikte Zero-GC Hot-Paths:** Entwickelt mit `.NET 10 LTS` und `C# 14` (`AllowUnsafeBlocks = true`). Null Heap-Allokationen, null LINQ und null Boxing in Simulations- und Meshing-Schleifen durch `NativeMemory`, `Span<T>` und blittebare `unmanaged`-Structs.
- **22 Domänen-APIs & Explicit Constructor Injection:** Sauber getrennt über 10 modulare Projekte (`01_Foundation` bis `10_Runtime_Server`). Kein versteckter Service-Locator; der Renderer (`08_Graphics_Vulkan`) hat ausschließlich lesenden Zugriff auf den Simulationszustand.
- **100 % Datengetrieben & Fehlertolerant:** Noise-Layer, Erosions-Konstanten, Biome, Blöcke, Maschinen und Rezepte liegen in `.json`-Dateien und werden beim Laden in schnelle `NativeMemory`-Tabellen kompiliert. Fehlerhafte Mod-Dateien werden isoliert und übersprungen, ohne das Spiel zum Absturz zu bringen (automatischer Fallback auf **ID `0`** + atomares `F5`-Hot-Reloading).
- **Voxel-Technologie & Analytisches Terrain:** `0,5 m`-Voxel (`32³`-Chunks), gerendert über **Vulkan 1.3** und **SDL3** mit einem Dual-Pass **MJT-Smooth-Mesher** (organisches Terrain + präzises 90°-Kanten-Snapping), kombiniert mit `O(1)` analytischer Stream-Power-Erosion und **Solis**-Shader-Integration.
- **20 Hz Deterministische Simulation & Gameplay:** Fester Simulations-Takt für Fabrik-Logistik, Survival-Mechaniken, eigene Shops & Fraktions-Wirtschaft, reaktive Mob-Evolution sowie nahtlose **Cube-Sphere**-Raumfahrt (`128-Bit`-Weltraumkoordinaten).

### Projekt-Struktur

```text
MaJuTiKi/
├── src/
│   ├── 01_Foundation/          # 22 Domänen-APIs, NativeMemory, Mathematik, Threading
│   ├── 02_Platform/            # SDL3 Fensterverwaltung, Input & Audio
│   ├── 03_Spatial_World/       # Voxel-Speicher, datengetriebener NoiseKernel, Cube-Sphere
│   ├── 04_Simulation_Core/     # 20 Hz deterministische Physik, ECS, Fluide, Maschinen
│   ├── 05_Intelligence_Agents/ # Navigation, Utility-AI, Fraktions-Gedächtnis & Evolution
│   ├── 06_Scripting_Modding/   # Fehlertoleranter JSON-Compiler, Schemas, Mod-Sandbox
│   ├── 07_Netcode_Replication/ # Binär-Protokoll, Client-Prediction, Delta-Kompression
│   ├── 08_Graphics_Vulkan/     # Vulkan 1.3 Pipeline, Ring-Buffer Mesh-Uploader, GLSL/Slang
│   ├── 09_Runtime_Client/      # EngineContext-Bootstrap, Render-Loop & UI
│   └── 10_Runtime_Server/      # Headless Dedicated Server
├── assets/                     # Datengetriebene Blöcke, Biome, Maschinen, Planeten, Shader
├── mods/                       # Externe JSON-, JS- und C#-DLL-Mods
└── shaderpacks/                # Modulare GLSL-/Slang-Shaderpacks
```

### Kompilieren & Starten

- **Voraussetzungen:** `.NET 10 SDK`, `Vulkan SDK` (`glslc`), `SDL3`-Bibliotheken.
- **Build:** `dotnet build MaJuTiKi.sln -c Release`
- **Client starten:** `dotnet run --project src/09_Runtime_Client -c Release`

---

## License / Lizenz

All rights reserved — developed by **[@Ju3060TI](https://github.com)**.
