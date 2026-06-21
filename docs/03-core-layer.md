# Core Layer — Hardware Emulation

`legend/core/` contains Java reimplementations of PS1 hardware subsystems. Game code calls into these exactly as the original MIPS code called into hardware registers.

---

## GPU (`legend/core/gpu/`)

### What the PS1 GPU did

The PS1 had a dedicated 2D GPU with a 1MB VRAM framebuffer (1024×512 pixels, 16bpp). It drew triangles, quads, lines, and sprites using:
- **Texture pages** — 64×256-pixel regions of VRAM used as texture atlases
- **CLUTs** (Color Lookup Tables) — palette data also stored in VRAM, used for 4bpp and 8bpp textures
- **Translucency modes** — four blending modes hardcoded in hardware

### How it works in Java

`Gpu.java` maintains a software VRAM buffer and exposes methods matching PS1 GPU command packets:
- `GP0` commands: draw primitives, copy VRAM
- `GP1` commands: display settings, texture page/window config

When primitives are submitted, the GPU maps PS1 VRAM coordinates to a dynamically built OpenGL texture atlas (`TextureAtlas`). The `RenderEngine` batches primitives per frame and flushes them as OpenGL draw calls.

**Bit depths** (`Bpp.java`):
- `BPP_4` — 4 bits per pixel, 16-color palette
- `BPP_8` — 8 bits per pixel, 256-color palette  
- `BPP_15` — 15bpp direct color (the PS1's native "true color")

### TIM files

PS1 textures are stored as `.TIM` files — a simple format with an optional CLUT block followed by pixel data. `legend/game/tim/` parses TIMs and uploads them into the VRAM model.

### TMD files

PS1 3D models are `.TMD` files — lists of primitives (triangles/quads) with vertex coordinates, normals, and texture UVs mapped to VRAM texture pages. `legend/game/tmd/` parses TMDs and `TmdObjLoader` builds renderable `Obj` instances from them.

---

## GTE (`legend/core/gte/`)

### What the PS1 GTE did

The GTE (Geometry Transform Engine) was a co-processor accessed via special MIPS opcodes (`COP2`). It provided:
- **Matrix multiply** — 3×3 × 3-vector, used for rotation/scaling
- **Perspective transform** — projecting 3D points to 2D screen coordinates
- **Lighting calculations** — dot products between surface normals and light vectors
- **Fixed-point arithmetic** — all values in 16.16 or 20.12 fixed-point format

The GTE had 32 data registers and 32 control registers, all 32-bit.

### Java implementation

`Gte.java` maintains all 64 registers as `int` fields and implements every GTE opcode:

| Opcode | Meaning |
|---|---|
| `RTPS` / `RTPT` | Rotate, translate, perspective transform (1 or 3 vertices) |
| `NCDS` / `NCDT` | Normal color depth cue (lighting) for 1 or 3 vertices |
| `MVMVA` | Matrix-vector multiply-add |
| `INTPL` | Interpolate between color and far color |
| `DPCS` / `DPCT` | Depth cue (fog) for 1 or 3 vertices |
| `SQR` | Square of vector |
| `AVSZ3` / `AVSZ4` | Average Z for 3 or 4 vertices (Z-sorting) |

`MV.java` provides matrix and vector types that match the GTE's register layout.

### Why this matters

Because the original code called GTE opcodes directly, the Java decompilation calls `GTE.rtps(...)`, `GTE.ncds(...)` etc. Tracing a rendering path means following those calls to understand what transform/lighting is being applied.

---

## SPU (`legend/core/spu/`)

### What the PS1 SPU did

The Sound Processing Unit provided 24 hardware voice channels. Each voice had:
- A sample address in SPU RAM
- Pitch (sample rate)
- ADSR envelope (Attack, Decay, Sustain, Release)
- Volume (left/right)
- Loop point

The SPU also had hardware reverb (8 reverb algorithms).

### Java implementation

`Spu.java` models all 24 voices and SPU RAM. `AudioThread.java` runs on a dedicated thread, mixes the active voices at the target sample rate, and outputs to OpenAL.

Two audio subsystems feed into this:

**Sequencer** (`audio/sequencer/`) — A MIDI-like engine that reads BGM sequence data from the ISO. The sequence data specifies note-on/note-off events, instruments (VAG samples in SPU RAM), and timing. The sequencer maps these to SPU voice commands.

**XA Audio** (`audio/xa/`) — PS1 CD-XA is 4-bit ADPCM compressed audio interleaved on the CD. The `xa/` classes decode XA sectors and feed PCM data to OpenAL directly, bypassing the SPU for FMV audio.

**Opus** (`audio/opus/`) — An upgraded audio path for higher-quality music playback using Opus-encoded audio (if provided by mods).

---

## Platform (`legend/core/platform/`)

### Window and events

`SdlPlatformManager` uses LWJGL's SDL2 bindings to:
- Create and manage the game window
- Poll SDL events (keyboard, controller, window resize/close)
- Handle fullscreen toggling
- Manage display mode / monitor selection

### Input system (`platform/input/`)

Input is abstracted into **actions** (digital: pressed/released) and **axes** (analogue: -1.0 to 1.0).

`InputBindings` maps physical inputs to logical `InputAction`/`InputAxis` instances. Mods and `LodMod` register their own actions via `InputActionRegistryEvent` at startup.

Activation types:
- `ButtonInputActivation` — gamepad button
- `KeyInputActivation` — keyboard key by name
- `ScancodeInputActivation` — keyboard key by hardware scancode
- `AxisInputActivation` — analogue stick axis

`gamecontrollerdb.txt` is the SDL2 community controller database. SDL2 uses it to map physical HID reports to a standard gamepad layout.

---

## OpenGL Abstraction (`legend/core/opengl/`)

Thin wrappers that hide raw GL calls:

| Class | Purpose |
|---|---|
| `Obj` | A VAO + VBO pair representing a renderable object. `Obj.clearObjList()` destroys all objects on state transition. |
| `QuadBuilder` | Builds a screen-space textured quad (used for 2D sprites and UI) |
| `Texture` | Wraps a GL texture ID with upload/bind helpers |

The `RenderEngine` (`legend/core/RenderEngine.java`) drives the frame loop: clear, tick state, flush GPU primitives to OpenGL, swap buffers.

---

## Memory Model (`legend/core/memory/`)

### @Method annotation

```java
@Method(0x800128c4L)
public static void loadQueuedOverlay() { ... }
```

Every method that was directly decompiled from a specific PS1 assembly function carries a `@Method` annotation with the original MIPS address. This lets you cross-reference with disassembly tools, PS1 modding resources, or other decompilation projects. See [10-naming-conventions.md](10-naming-conventions.md).

### Memory types (`memory/types/`)

The PS1 had a flat 32-bit address space. The original code used raw pointers constantly. The Java reimplementation uses typed wrapper classes in `memory/types/` (e.g. `Value`, `Pointer`) to represent memory cells where the original code passed raw addresses. Most of these are being gradually replaced with idiomatic Java fields.

---

## Key Singletons in GameEngine

`GameEngine` exposes all subsystems as public static finals — they are initialized once at startup and shared across the entire codebase:

```java
GameEngine.GPU          // Gpu instance
GameEngine.SPU          // Spu instance
GameEngine.GTE          // Gte instance
GameEngine.AUDIO_THREAD // AudioThread
GameEngine.PLATFORM     // SdlPlatformManager
GameEngine.RENDERER     // RenderEngine
GameEngine.SCRIPTS      // ScriptManager
GameEngine.SEQUENCER    // Sequencer
GameEngine.MODS         // ModManager
GameEngine.EVENTS       // EventManager
GameEngine.REGISTRIES   // Registries
GameEngine.CONFIG       // ConfigCollection
GameEngine.SAVES        // SaveManager
GameEngine.FONTS        // FontManager
GameEngine.LANG         // LangManager
GameEngine.DISCORD      // DiscordRichPresence
```
