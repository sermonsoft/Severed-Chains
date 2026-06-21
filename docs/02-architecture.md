# Architecture

## The Four Layers

```
┌─────────────────────────────────────────────────────────┐
│                   legend/lodmod/                        │
│         Game Content (items, chars, spells…)            │
│              "Legend of Dragoon as a mod"               │
├─────────────────────────────────────────────────────────┤
│              legend/game/modding/                       │
│         Modding API — Events + Registries               │
├─────────────────────────────────────────────────────────┤
│                   legend/game/                          │
│     Game Engine — State Machine, Combat, Submap,        │
│            Scripting VM, UI, Saves, Audio               │
├─────────────────────────────────────────────────────────┤
│                   legend/core/                          │
│   Hardware Emulation — GPU, SPU, GTE, Audio, Platform   │
└─────────────────────────────────────────────────────────┘
              ↓                          ↓
         LWJGL / OpenGL             SDL2 / OpenAL
```

Each layer only depends on the one below it. `lodmod` is just a mod; the engine doesn't know about LoD specifically.

---

## Layer 1: Hardware Emulation (`legend/core/`)

Reimplements PS1 hardware subsystems in software so the decompiled game code has something to call into.

**GPU** (`Gpu.java`) — The PS1 GPU worked with a 1MB VRAM framebuffer at 320×240, drawing 2D primitives (triangles, quads, sprites) with texture pages and CLUTs (color lookup tables). The Java GPU class replicates this VRAM model but outputs through OpenGL. A texture atlas is built from the VRAM contents and updated dynamically.

**GTE** (`Gte.java`) — The PS1's Geometry Transform Engine was a fixed-point math co-processor bolted onto the MIPS CPU with custom opcodes (`RTPT`, `NCDS`, etc.). It handled perspective projection, lighting, and matrix transforms using 16.16 and 20.12 fixed-point formats. `Gte.java` replicates all GTE registers and operations in Java. Modern floating-point is used in some modernized paths but the original integer math is preserved where accuracy requires it.

**SPU** (`Spu.java`) — The Sound Processing Unit handled 24 hardware voice channels, ADSR envelopes, pitch modulation, and reverb. `Spu.java` models all 24 voices; `AudioThread.java` mixes them and sends output to OpenAL.

**Audio** (`audio/`) — Two audio paths:
- XA audio: compressed CD audio, decoded via `xa/` classes
- Sequenced BGM: a MIDI-like sequencer (`sequencer/`) drives SPU voices using instrument samples extracted from the ISO

**Platform** (`platform/`) — SDL2 (via LWJGL) owns the window and input event loop. `SdlPlatformManager` translates SDL events into the engine's `InputAction`/`InputAxis` abstraction. Over 1800 controllers are recognized via `gamecontrollerdb.txt`.

**OpenGL** (`opengl/`) — Thin wrappers over raw LWJGL/OpenGL calls. `Obj` is a VAO/VBO bundle. `QuadBuilder` builds screen-space quads. `Texture` wraps a GL texture ID.

---

## Layer 2: Game Engine (`legend/game/`)

The decompiled game logic. This is where most of the complexity lives.

### State Machine

The game runs as a finite state machine. `EngineStates.currentEngineState_8004dd04` holds the active `EngineState<?>`. States are identified by `EngineStateType<?>` registry keys.

```
Title Screen ──→ World Map ──→ Submap (Field) ──→ Battle
                                    ↑                 │
                                    └─────────────────┘
                                      (return from battle)
```

Transitions go through `EngineStates.loadGameStateOverlay()` which destroys the current state, instantiates the new one, fires `EngineStateChangeEvent`, and updates Discord Rich Presence.

### Scripting VM

The PS1 game had a custom bytecode VM for NPC dialogue, cutscenes, and map logic. `ScriptManager` is the interpreter. Scripts are stored as binary in the ISO, extracted to `files/`, patched at load time by `ScriptPatcher` (applying `.diff` files from `patches/scripts/`), then executed by `RunningScript` instances that hold per-script state (program counter, params, flags).

### Render Pipeline

Each frame: `RenderEngine` drives the loop → game state `tick()` → scripts run → primitives submitted to `Gpu` → batched and flushed to OpenGL. The GPU's VRAM texture atlas is re-uploaded to the GPU when dirty.

### Game State Object

`GameState52c` (named for its 0x52c byte size in the original binary) is the master save/restore struct. It holds party state, inventory, flags, position, etc. It's serialized to `.sav` files by the `saves/` subsystem.

---

## Layer 3: Modding API (`legend/game/modding/`)

Built on an external `mod-loader` library that provides:

**EventManager** — A synchronous event bus. The engine fires typed events at specific hook points. Mods subscribe by registering listeners. Events are plain Java objects; some are cancellable or have writable fields.

**ModManager** — Discovers and loads mod JARs from `mods/`. Each mod implements a mod interface, gets an ID, and is loaded in dependency order.

**Registries** — Typed registries for every extensible game concept: items, spells, equipment, characters, enemies, battle actions, additions, engine state types, elements, stat types, etc. Mods register new entries; the engine reads entries by `RegistryId`.

**CoreMod** — A built-in "mod" that registers all engine-level config options (resolution, fullscreen, vsync, audio volumes, widescreen, addition timing, encounter rate, etc.) and engine state types (loading screen, credits, etc.).

---

## Layer 4: Game Content (`legend/lodmod/`)

`LodMod` is itself a mod, registered as `"lod"`. It registers everything LoD-specific:

- Characters (Dart, Shana, Haschel, Rose, Meru, Kongol, Miranda, Albert)
- Items, consumables, key items
- Weapons, armors, accessories
- Spells and dragoon magic
- Additions (timed attack sequences)
- Encounters and enemy definitions
- Shops
- Engine state types (submap, world map, battle, FMV, title, credits)
- Input actions (movement, menu, combat)

The engine itself has no hardcoded LoD knowledge. LodMod fires at startup, populates registries, and the engine reads from those registries at runtime. This means a different game could theoretically be implemented as a different mod.

---

## Threading Model

| Thread | Responsibility |
|---|---|
| Main / hardware thread | Game loop, input, render, state machine |
| OpenAL thread | Audio mixing and playback |
| Audio thread | `AudioThread` — SPU mixing → OpenAL output |
| Gradle / updater | Background update check, download |

Scripts and game logic run on the main thread. Audio is fully asynchronous.

---

## Key Globals

These static fields act as the "shared memory" of the engine — a direct carry-over from the PS1's flat address space:

| Symbol | Location | Meaning |
|---|---|---|
| `gameState_800babc8` | `Scus94491BpeSegment_800b` | Master game state (party, inventory, flags) |
| `currentEngineState_8004dd04` | `EngineStates` | Currently active state |
| `submapId_800bd808` | `Scus94491BpeSegment_800b` | Current field map ID |
| `collidedPrimitiveIndex_80052c38` | `Scus94491BpeSegment_8005` | Last collision hit |
| `engineStateFunctions_8004e29c` | `Scus94491BpeSegment_8004` | Script function dispatch table |

The hexadecimal suffixes in variable and class names are the original PS1 memory addresses where those variables lived. See [10-naming-conventions.md](10-naming-conventions.md).
