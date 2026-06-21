# Directory Structure

## Root

```
Severed-Chains/
├── src/                        # All Java source code
├── patches/                    # Script diffs and data patches applied at runtime
├── gfx/                        # Engine graphics assets (shaders, fonts, UI textures)
├── lang/                       # Localization / string tables
├── isos/                       # (gitignored) User-supplied disc images go here
├── saves/                      # (gitignored) Save files
├── mods/                       # (gitignored) User mod JARs
├── files/                      # (gitignored) Unpacked/cached ISO assets (generated at runtime)
├── pdns/                       # Platform DNS / network config
├── build.gradle                # Gradle build — dependencies, native platform detection
├── settings.gradle
├── gradlew / gradlew.bat
├── launch.bat / launch-linux / launch-macos / launch-steamdeck
├── launch.conf                 # GPU preference config (Linux/SteamDeck)
├── gpu-optional-setup.bat      # Windows GPU selection helper
├── log4j2.xml                  # Logging config
├── gamecontrollerdb.txt        # SDL2 controller database (1800+ controllers)
└── jitpack.yml
```

## gfx/

```
gfx/
├── fonts/          # JSON font descriptor files (e.g. default.json)
├── shaders/        # GLSL vertex and fragment shaders
├── textures/       # Engine-owned textures (not game assets)
└── ui/             # UI sprite sheets and atlases
```

## patches/

```
patches/
├── libs/           # Reusable script library files (.txt, included by scripts)
│   ├── lookup_tables.txt
│   ├── widescreen.txt / widescreen.full.txt
│   ├── char_utils.txt
│   ├── shadow.txt
│   └── throw_item_effects.txt
├── meta/           # Metadata CSVs describing script opcodes, enums, params
│   ├── descriptions.csv
│   ├── enums.csv
│   ├── params.csv
│   └── legend.game.combat.bent.BattleEntityStat.csv
├── replacements/   # Binary file replacements (e.g. chester.tim — texture)
└── scripts/        # Per-file script patches, organized by disc and file ID
    ├── DRGN0/      # Disc 1 shared data files
    │   └── <fileId>/   # e.g. 4172/, 4204/ ...
    │       └── N.diff  # Numbered patch files applied in order
    ├── DRGN1/      # Disc 1 map/script files
    ├── DRGN21/     # Disc 2 data
    ├── DRGN22/     # Disc 2 map scripts
    ├── DRGN23/     # Disc 3
    ├── DRGN24/     # Disc 4
    ├── player_combat_script.txt   # Standalone script (player battle AI)
    └── throw_item.txt
```

> **DRGN naming**: `DRGN` is the internal directory name used on the PS1 disc filesystem. The number suffix maps to disc number / data category. File IDs within each DRGN folder correspond to sector offsets in the original ISO.

## lang/

```
lang/
└── unpacker/       # Strings used during ISO extraction UI
```

## src/main/java/legend/

The entire Java codebase lives under `legend/`. Four top-level packages:

```
legend/
├── core/           # Hardware emulation & engine infrastructure
├── game/           # Game engine: state machine, combat, submap, scripting, UI
├── lodmod/         # Legend of Dragoon content (items, characters, spells, etc.)
└── turnorder/      # Turn order utilities
```

---

## legend/core/ — Hardware Emulation

```
legend/core/
├── GameEngine.java             # Central singleton: owns all subsystems, starts the game
├── RenderEngine.java           # Frame loop, batched OpenGL draw calls
├── Registries.java             # Registry container (items, spells, enemies, etc.)
├── SelfUpdater.java / Updater.java / UpdaterMain.java  # Auto-update system
├── Version.java
├── MathHelper.java             # Fixed-point / integer math utilities
├── Random.java                 # PRNG (matches original PS1 RNG behaviour)
├── IoHelper.java               # Byte/int conversion utilities
├── DebugHelper.java
│
├── audio/                      # Audio subsystem
│   ├── AudioThread.java        # Dedicated audio render thread
│   ├── sequencer/              # MIDI-like music sequencer (BGM playback)
│   │   └── assets/sequence/bgm/  # BGM sequence data wrappers
│   ├── xa/                     # XA audio (PS1 CD audio format)
│   └── opus/                   # Opus codec integration
│
├── font/                       # Font rendering
│   └── FontManager.java
│
├── gpu/                        # PS1 GPU emulation → OpenGL
│   ├── Gpu.java                # Core GPU: VRAM management, primitive submission
│   └── Bpp.java                # Bits-per-pixel enum (4bpp, 8bpp, 16bpp)
│
├── gte/                        # Geometry Transform Engine (PS1 3D math co-processor)
│   ├── Gte.java                # GTE register file and all GTE opcodes
│   └── MV.java                 # Matrix/vector types used by GTE
│
├── memory/                     # Memory model utilities
│   ├── Method.java             # @Method(0xADDRESS) annotation — marks original address
│   └── types/                  # Primitive wrapper types (Value, Pointer, etc.)
│
├── opengl/                     # OpenGL abstraction layer
│   ├── Obj.java                # Renderable 3D object wrapper
│   ├── QuadBuilder.java        # 2D quad geometry builder
│   └── Texture.java            # OpenGL texture wrapper
│
├── platform/                   # Window management and input
│   ├── PlatformManager.java    # Interface
│   ├── SdlPlatformManager.java # SDL2 implementation (window, events)
│   ├── WindowEvents.java
│   └── input/                  # Input binding system
│       ├── InputBindings.java
│       ├── InputAction.java
│       ├── InputAxis.java
│       └── (Button/Key/Axis activations)
│
└── spu/
    └── Spu.java                # Sound Processing Unit emulation
```

---

## legend/game/ — Game Engine

```
legend/game/
│
├── Main.java                   # Entry point — calls GameEngine.start()
├── GameEngine.java             # (in core/) — referenced heavily from here
├── EngineState.java            # Abstract base for all engine states
├── EngineStateType.java        # Registry key for a state type
├── EngineStateTypeRegistry.java
├── EngineStates.java           # State machine: currentState, transitions, loading
├── EngineStateConfig.java
│
│  ── Legacy PS1 segment files (see naming-conventions.md) ──
├── Scus94491BpeSegment.java        # Misc rendering/initialization routines
├── Scus94491BpeSegment_8004.java   # Engine state function tables
├── Scus94491BpeSegment_8005.java   # Submap/collision globals
├── Scus94491BpeSegment_8006.java
├── Scus94491BpeSegment_800b.java   # Global game state (gameState_800babc8, etc.)
│
├── Graphics.java               # Render mode, vsync, screen setup
├── Text.java                   # Text rendering utilities
├── Models.java                 # 3D model loading helpers
├── Menus.java                  # Menu system utilities
├── SItem.java                  # Menu/UI shared state and rendering
├── Rumble.java                 # Controller rumble
├── FullScreenEffects.java      # Screen flash/fade effects
├── DabasManager.java           # DABAS database access (game data tables)
├── DrgnFiles.java              # DRGN file ID constants
├── PoolList.java               # Object pool list
│
├── additions/                  # "Additions" — the timed button-press attack system
├── characters/                 # Character stat types, elements, level-up actions
├── combat/                     # Full battle system (see 05-combat-system.md)
├── credits/                    # Credits sequence
├── dabas/                      # DABAS data parsing (game database tables)
├── debugger/                   # In-game debug tools (F12)
├── fmv/                        # FMV (full-motion video) playback
├── i18n/                       # Internationalization
├── inventory/                  # Inventory, items, equipment, shops, spell list
│   └── screens/                # Inventory UI screens and controls
├── modding/                    # Modding API (see 07-modding-api.md)
│   ├── coremod/                # CoreMod: engine-level config and registrations
│   └── events/                 # All event types fired by the engine
├── saves/                      # Save/load system, serializers
├── scripting/                  # Script VM: ScriptManager, RunningScript, OpType
├── sound/                      # Audio coordination (Sequencer, Audio helpers)
├── submap/                     # Field exploration maps (see 06-submap-and-worldmap.md)
├── textures/                   # Texture atlas, image loading, TIM format
├── tim/                        # PS1 TIM image format parser
├── title/                      # Title screen
├── tmd/                        # PS1 TMD 3D model format parser
├── types/                      # Shared game data types (GameState, CContainer, etc.)
├── ui/                         # Shared UI components
├── unpacker/                   # ISO asset extraction
│   ├── Unpacker.java
│   ├── scripts/ScriptPatcher.java  # Applies .diff patches to scripts
│   └── midi/                   # MIDI extraction from XA
└── wmap/                       # World map
```

---

## legend/lodmod/ — Game Content

```
legend/lodmod/
├── LodMod.java                 # Main mod class: registers all LoD content
├── LodEngineStateTypes.java    # LoD-specific state types (submap, battle, etc.)
├── LodConfig.java              # LoD-specific config entries
├── RetailCampaignType.java     # The standard retail game campaign
├── RetailDeffPackage.java      # Default visual effect packages
├── Legacy.java                 # Compatibility shims for old save formats
│
├── additions/                  # Addition move implementations (Shana's Blossom Storm, etc.)
├── battleactions/              # Battle action implementations (attack, magic, items in combat)
├── characters/                 # Character definitions (Dart, Shana, Rose, etc.)
├── config/                     # LoD-specific config entry types
├── equipment/                  # Armor and accessory definitions
├── items/                      # Consumable item definitions
└── spells/                     # Magic/dragoon spell definitions
```

---

## legend/turnorder/

```
legend/turnorder/
└── (turn order calculation utilities for battle)
```
