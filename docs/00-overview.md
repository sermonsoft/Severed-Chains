# Severed Chains — Project Overview

## What Is This?

Severed Chains is a **decompilation of Legend of Dragoon (PS1, 1999) into Java**. It is not an emulator. The original MIPS assembly binary was disassembled instruction-by-instruction and rewritten as equivalent Java code, then progressively refactored into clean, high-level, modifiable code.

The result is a fully playable port of the game that:
- Runs natively on Windows, macOS, Linux, and Steam Deck
- Supports widescreen, higher resolutions, and modern controller databases
- Exposes a modding API so community members can alter gameplay, data, and content
- Requires the user to supply their own disc images (no copyrighted assets are redistributed)

## Prerequisites

| Requirement | Version |
|---|---|
| Java | **JDK 25** (Amazon Corretto 25 recommended) |
| Build tool | Gradle (wrapper included — no manual install needed) |
| Game assets | Legend of Dragoon BIN disc images, NTSC-U, all 4 discs |
| IDE | IntelliJ IDEA 2025.2.2+ minimum; 2026.1.x recommended (2025.1.x broken on macOS Tahoe) |

> **Note:** The README says Java 21 but the build and launch scripts use JDK 25 (Amazon Corretto 25). Use JDK 25.

Run with assertions enabled (`-ea` JVM flag). The codebase uses `assert` defensively throughout.

## Getting Started

1. Clone the repo
2. Copy your `.bin` disc images into the `isos/` directory (all 4 discs, any filenames)
3. Open the project in IntelliJ — Gradle will auto-configure and download dependencies
4. Set the Project SDK to JDK 25 (File → Project Structure → Project → SDK)
5. Select the **game** run configuration and hit Run — assets extract automatically on first launch

See **[11-setup-guide.md](11-setup-guide.md)** for full platform-specific instructions including macOS Tahoe workarounds.

## Current Version

Defined in `legend/core/Version.java`:

| Field | Value |
|---|---|
| Version | **3.0.0** |
| Build status | SNAPSHOT (pre-release, in active development) |

When running from source in IntelliJ, the crash log and about screen show `3.0.0-SNAPSHOT-CHANNEL commit COMMIT built null`. The `SNAPSHOT`, `CHANNEL`, and `COMMIT` tokens are placeholder strings replaced at CI build time via Gradle's `ReplaceTokens` filter. They are never substituted during a local development run — this is expected and not an error.

---

## Project Goals

1. **Playability** — fully playable with no known crashes
2. **Moddability** — clean event/registry API for community mods
3. **Readability** — disassembled code progressively renamed and refactored into idiomatic Java
4. **No copyright violation** — zero original assets shipped; everything extracted at runtime from user-owned discs

## Key External Dependencies

| Library | Purpose |
|---|---|
| LWJGL 3 | Java bindings for OpenGL, OpenAL, SDL2, Opus, STB, Assimp |
| JOML | Math library (vectors, matrices) replacing PS1 fixed-point GTE math |
| mod-loader | External mod/event/registry framework (org.legendofdragoon) |
| script-recompiler | Assembles/disassembles the game's custom scripting bytecode |
| JavaFX | Debug tooling UI |
| Log4j2 | Logging |
| Gson / opencsv | Config and metadata parsing |
| java-diff-utils | Applies script `.diff` patches at runtime |
| discord-game-sdk4j | Discord Rich Presence |

## High-Level Flow

```
Main.main()
  └─ GameEngine.start()
       ├─ Initialize hardware emulation (GPU, SPU, GTE, Audio)
       ├─ Initialize platform (SDL3 window, input)
       ├─ bootMods() — registries, input bindings, events
       ├─ RENDERER.run() [blocks]
       │    └─ loadGfx() [GL ready] → renderIntro() [logos + asset extraction]
       │         └─ transitionToGame()
       │              └─ Fmv.playCurrentFmv(0, TITLE)
       │                   └─ EngineStates.loadGameStateOverlay(Ttle)
       │                        └─ Ttle.tick() [title screen state machine]
       │                             ├─ New Game  → NewCampaignScreen → transitionToNewCampaign()
       │                             └─ Load Game → CampaignSelectionScreen → transitionToLoadedGame()
       └─ (RENDERER.run returns) → cleanup
```

See **[16-boot-flow.md](16-boot-flow.md)** for the full detailed walkthrough.

## Where to Go Next

- **[01-directory-structure.md](01-directory-structure.md)** — annotated file/package tree
- **[02-architecture.md](02-architecture.md)** — how the layers fit together
- **[03-core-layer.md](03-core-layer.md)** — hardware emulation internals
- **[04-engine-layer.md](04-engine-layer.md)** — state machine, scripting VM, render pipeline
- **[05-combat-system.md](05-combat-system.md)** — battle system deep dive
- **[06-submap-and-worldmap.md](06-submap-and-worldmap.md)** — field and world map systems
- **[07-modding-api.md](07-modding-api.md)** — event bus, registries, writing a mod
- **[08-lodmod-content.md](08-lodmod-content.md)** — LoD game content as a first-party mod
- **[09-patches-and-scripts.md](09-patches-and-scripts.md)** — script patching system and ISO unpacking
- **[10-naming-conventions.md](10-naming-conventions.md)** — legacy naming, `@Method`, `Scus` files
- **[11-setup-guide.md](11-setup-guide.md)** — full dev environment setup (JDK, IntelliJ, ISOs, platform notes)
- **[12-controls.md](12-controls.md)** — default keyboard and gamepad bindings for all game contexts
- **[13-localisation.md](13-localisation.md)** — how to add new languages (font atlas, lang files, dialogue patches, text layout)
- **[14-script-recompiler.md](14-script-recompiler.md)** — binary format, disassembler, patch pipeline, assembler, FateCompiler, MetaManager
- **[15-community-and-ecosystem.md](15-community-and-ecosystem.md)** — GitHub org, current mods, install instructions, community links, contributing
- **[16-boot-flow.md](16-boot-flow.md)** — full startup sequence: `main()` → intro screen → FMV → title screen state machine → New Game / Load Game
