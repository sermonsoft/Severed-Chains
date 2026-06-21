# Engine Layer — State Machine, Scripting, and Rendering

`legend/game/` is the largest package. It contains the decompiled game logic organized into subsystems.

---

## State Machine

### EngineState and EngineStateType

Every mode the game can be in — title screen, world map, field exploration, battle, FMV, credits — is an **engine state**. States are defined by two classes:

**`EngineStateType<T>`** — A registry key. Identifies *what* a state is. Registered into `Registries` at startup by `CoreMod` and `LodMod`.

**`EngineState<T>`** — The actual runtime instance. Contains the logic for that mode: `init()`, `tick()`, `render()`, `destroy()`, and `writeSaveData()` / `readSaveData()`.

```java
public abstract class EngineState<T extends EngineState<T>> {
    public abstract FileData writeSaveData(GameState52c gameState);
    public abstract void readSaveData(GameState52c gameState, FileData data);
    public void init() { ... }
    public void destroy() { ... }
}
```

Each state also holds a function table (`Function<RunningScript, FlowControl>[] functions`) — these are the script opcodes that are valid in that state context.

### EngineStates — Transition Logic

`EngineStates.java` manages the live state:

```java
public static EngineState<?> currentEngineState_8004dd04;
public static EngineStateType<?> engineStateOnceLoaded_8004dd24;  // pending transition
```

**Transition flow:**
1. Something calls `loadGameStateOverlay(targetStateType, saveData)`
2. `currentEngineState.destroy()` is called — cleans up objects, sounds, etc.
3. `Obj.clearObjList(false)` — destroys all render objects
4. New state is instantiated and `init()` is called
5. `EngineStateChangeEvent` fires — mods can observe state changes
6. Discord Rich Presence is updated

Some transitions are deferred: `engineStateOnceLoaded_8004dd24` is set and `loadQueuedOverlay()` picks it up on the next tick (used when a loading screen needs to display first).

### State Types (registered by LodMod)

| State | Description |
|---|---|
| Title | Title screen with new game / load / options |
| World Map | 3D overworld map, character walks between locations |
| Submap | Field exploration — indoor/outdoor areas with NPCs, puzzles |
| Battle | Turn-based combat |
| FMV | Full-motion video playback |
| Credits | End credits sequence |
| Loading | Transition overlay while next state loads assets |

---

## Game Loop

`RenderEngine.java` drives the main loop:

```
while (running) {
    platform.pollEvents()          // SDL2 input events
    currentEngineState.tick()      // game logic
    scripts.tick()                 // run active scripts
    gpu.flush()                    // submit batched primitives to OpenGL
    window.swapBuffers()
}
```

`SCRIPTS.setFramesPerTick(n)` controls how many script ticks run per frame — the original PS1 ran at 30fps with the game logic ticking once per frame.

---

## Scripting VM

### Overview

The PS1 game had a custom bytecode scripting language used for:
- NPC dialogue and events
- Cutscene choreography (moving characters, camera, triggering sounds/FMVs)
- Map logic (door triggers, chest events, puzzle state)
- Some battle logic

Scripts are stored binary in the ISO, inside DRGN files. Each script file covers one map or one specific game entity.

### ScriptManager

`ScriptManager` is the interpreter. Key responsibilities:
- **Allocating** `RunningScript` instances (up to 108 can be active simultaneously, matching the PS1 limit — `scriptLog` array is size 108)
- **Ticking** all active scripts each frame
- **Dispatching** opcodes via the function table on the current `EngineState`
- **Patching** scripts at load time via `ScriptPatcher`

### RunningScript

`RunningScript<T>` is a per-script execution context:
- `params_20[]` — parameter slots (the VM is stack-based with named parameter registers)
- `opParam_18` — the current opcode's immediate parameter
- `scriptState_04` — persistent state across ticks for this script instance
- Program counter (offset into the script byte array)

### OpTypes

`OpType` is an enum of all script opcodes. Key ones:

| OpType | Behavior |
|---|---|
| `YIELD` | Pause this script, resume next frame |
| `REWIND` | Jump back to a label and re-evaluate |
| `WAIT` | Pause for N frames |
| `WAIT_CMP` | Pause until a comparison is true |
| `CALL` | Call a sub-script or engine function |
| `JUMP` | Unconditional branch |
| `IF` / `IF_NOT` | Conditional branch |

`FlowControl` is the return type of opcode handlers — it tells the VM whether to continue executing in this tick, yield, or terminate the script.

### Script Patching

When a script file is loaded, `ScriptPatcher` checks `patches/scripts/<DRGN>/<fileId>/` for `.diff` files. These are unified diffs applied to the disassembled script text before re-assembling to binary. This lets the project fix bugs, add features, or change game behavior without redistributing original code. See [09-patches-and-scripts.md](09-patches-and-scripts.md).

---

## Rendering Pipeline

### 2D vs 3D

The PS1 mixed 2D and 3D rendering through the same GPU primitive pipeline. Sprites, text, and UI were flat quads with VRAM texture regions. 3D models were TMD meshes. Both went through the same primitive submission path.

In Java, the same flow is preserved:
- 3D geometry goes through GTE → transformed vertex coords → GPU primitive submission
- 2D UI/sprites go directly to GPU primitive submission with screen-space coordinates
- Everything ends up in `RenderEngine`'s batch queue, flushed to OpenGL each frame

### Texture Atlas

`TextureAtlas` / `TexturePacker` maintain a GPU-side texture that mirrors the PS1 VRAM layout. When the game writes to VRAM (uploading a TIM, for example), the atlas region is marked dirty and re-uploaded to OpenGL on the next render. This lets the same UV coordinates the original code used map directly to modern OpenGL texture coords.

### Shaders

GLSL shaders live in `gfx/shaders/`. Because the PS1 GPU had no programmable pipeline, the shaders implement fixed PS1 rendering behaviors: texture blending, translucency modes, palette lookup (for 4bpp/8bpp textures), and optional widescreen projection.

### Widescreen

The PS1 rendered at 4:3. Widescreen support (`patches/libs/widescreen.txt` and `widescreen.full.txt`) works by patching the camera/projection scripts to use wider FOV values. The engine detects when widescreen is enabled (`AllowWidescreenConfigEntry`) and applies the appropriate projection script patch.

---

## Save System (`legend/game/saves/`)

`GameState52c` is serialized to save files. The name `52c` reflects the original 0x52C-byte struct size.

`SaveManager` handles:
- Enumerating save slots
- Loading saves (versioned via `SaveVersion`)
- Generating crash recovery saves on unhandled exceptions
- The "save anywhere" feature (enabled by `SaveAnywhereConfig`)

Save versions are migrated forward by serializers in `saves/serializers/`. Current version is V9, handled by `V9Serializer`.

---

## Inventory System (`legend/game/inventory/`)

`Item`, `Equipment`, `Spell`, `Goods` are the base registry types for collectible/usable objects. All are registered via events (`ItemRegistryEvent`, etc.) at startup.

`ItemStack` represents a quantity of an item in the player's bag.

The `screens/` subpackage contains the full inventory UI — menu navigation, item descriptions, equipment comparison, spell list, shop screens — as `EngineState`-derived screen classes.

`EquipmentTypes` manages which equipment slots characters have. Characters can have different slot configurations — this is extensible via `GatherCharacterEquipmentTypesEvent`.

---

## Debugger (`legend/game/debugger/`)

Accessed with F12 at runtime. Opens a JavaFX-based debug overlay. Capabilities include:
- Inspecting active scripts and their state
- Manually triggering state transitions
- Viewing VRAM contents (Tab key → VRAM viewer)
- Killing stuck sounds (DEL key)

The debugger can cause crashes if used carelessly — it's a developer tool.

---

## I18n (`legend/game/i18n/`)

`I18n` provides string lookup via `GameEngine.LANG`. Strings are keyed by dot-separated namespaced IDs (e.g. `lod.equipment.broad_sword.name`) and resolved via `I18n.translate(key)`.

### Lang files (UI and mod text)

Each mod ships its own `.lang` file under `src/main/resources/<modId>/lang/en.lang`. These are Java properties format and cover all UI-facing text:

| File | Contents |
|---|---|
| `lod/lang/en.lang` | Item names, equipment names/descriptions, character names, spell names, addition names, shop text (775+ entries) |
| `lod_core/lang/en.lang` | Menu labels, config option labels, campaign selection UI, load/save screen copy |
| `turn_order/lang/en.lang` | Turn order mod display strings |
| `lang/unpacker/en.lang` | Disc loading messages shown during unpacking (the "wrong region" message, loading progress, etc.) |

Mods can add or override any key by providing their own lang file — the loader merges them at startup.

### In-game story dialogue and NPC text

**Dialogue is not in a lang file.** It is stored as string literals embedded inside the binary script files on the PS1 disc images. After unpacking, scripts live at:

```
files/DRGN0/    ← Disc 1 scripts
files/DRGN1/
files/DRGN21/   ← Disc 2
files/DRGN22/   ← Disc 3
files/DRGN23/   ← Disc 4
files/DRGN24/
```

To read dialogue, disassemble a script file with `script-recompiler`. Strings appear inline in the assembly text:
```
call sub_npcDialog param[0]=0x4a param[1]=string["Have you heard about the Dragon?"];
```

To modify dialogue: disassemble → edit the string → generate a `.diff` → place in `patches/scripts/DRGN<n>/<fileId>/N.diff`. See [09-patches-and-scripts.md](09-patches-and-scripts.md) for the full workflow.

---

## FMV (`legend/game/fmv/`)

`Fmv` plays back full-motion video from the ISO. PS1 FMV was stored as MDEC (Motion JPEG variant) frames. The Java implementation decodes these and renders them as texture uploads to the GPU, synchronized with XA audio from the same disc sector stream.
