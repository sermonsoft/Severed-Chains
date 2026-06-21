# Submap and World Map

## Submap (`legend/game/submap/`)

The submap is the "field" mode — indoor and outdoor areas where the player explores, talks to NPCs, opens chests, and triggers story events. It is the most script-heavy part of the game.

### Key Classes

| Class | Role |
|---|---|
| `Submap.java` | Main submap engine state — init, tick, destroy |
| `RetailSubmap.java` | The retail LoD submap type (extends `Submap`) |
| `SMap.java` | Low-level submap data access (the parsed map file) |
| `SubmapState.java` | Live runtime state for the current map |
| `SubmapCut.java` | A "cut" — one camera/scene segment within a map |
| `SubmapCutInfo.java` | Metadata about a cut |
| `SubmapObject.java` | A game object on the map (NPC, door, chest, trigger) |
| `SubmapObject210.java` | Extended object data (0x210 byte struct) |
| `SubmapSavable.java` | Interface for objects that need state in saves |

### Maps and Cuts

LoD maps are divided into **cuts** — discrete sections with their own camera angle and background. When the player walks from one cut to another, the camera snaps to the new cut's perspective. Each cut has:
- Background geometry (rendered as a TMD or pre-rendered image)
- Foreground objects
- Collision geometry
- Collision primitives (triangles/quads the player walks on)

`SubmapCutInfo` tracks which cut is active (`submapCut_80052c30`).

### Collision (`CollisionGeometry`, `CollisionPrimitiveInfo0c`)

The PS1 used a simple collision model: the player walks on a mesh of triangles/quads, each with a Y-height function. `CollisionGeometry` holds this mesh. `CollisionPrimitiveInfo0c` is the per-primitive data (surface type, walkability flags).

`collidedPrimitiveIndex_80052c38` tracks which polygon the player is currently standing on. This is also stored in crash recovery saves to restore position.

### Submap Objects (`SubmapObject`)

Everything interactive on a map is a submap object: NPCs, treasure chests, doors, save points, trigger zones. Each has:
- A position and rotation
- A script ID (which script runs when the player interacts)
- Model reference
- `SubmapEnvState` — environment flags (visible, collidable, enabled)

The object list is iterated each tick to run their scripts and render their models.

### Chapter System

Progress is tracked by **chapter** and **scene** flags in `GameState52c`. `ChapterStruct08` is a small struct holding chapter metadata. Story-critical NPC behavior, available items in shops, and which events have fired are all gated on these flags — all checked inside scripts.

### Encounter System (on submap)

Random encounters are triggered while walking. `SubmapEncounterData_04` holds the encounter rate and encounter table for the current zone. The encounter rate is modified by `EncounterRateConfigEntry` (the config option to reduce random fights). `EncounterRateMode` is the mode enum (Normal, Reduced, None).

### Environmental Effects

| Class | Effect |
|---|---|
| `SmokeParticleEffect` / `SmokeParticleInstance3c` | Smoke/dust ambient effects |
| `SnowEffect` | Falling snow |
| `SobjPos14` | Static object position info |
| `TheEndEffectDatab0` | The ending sequence effect |

### Save Points

`SavePointRenderData44` contains the visual/animation data for the glowing save point orbs. The save point script triggers the save menu when the player interacts.

### Map Transitions

`MapTransitionData4c` holds the data for walking between maps — target map ID, target position, transition type (instant, fade, door animation). `SubmapWorldMapExits` tracks which map edges lead to the world map.

---

## World Map (`legend/game/wmap/`)

The world map is a simplified 3D environment where the player navigates between named locations. Unlike the submap, it uses a full 3D camera with the character model walking on a textured terrain mesh.

### Key Features

- **3D terrain** — rendered as a TMD model representing the game world
- **Location markers** — named points that trigger submap entry
- **Camera** — follows the player character with clamped rotation
- **Encounters** — random battles also occur on the world map (different encounter tables per continent)
- **Continent tracking** — `continentIndex_800bf0b0` tracks which continent the player is on (there are multiple world map regions)

### World Map Names

`SItem.worldMapNames_8011c1ec` holds the localized names of world map locations displayed on screen.

---

## Submap Script Integration

The submap is where scripts do the most work. Every interactable and cutscene is driven by scripts. Key script actions available on the submap:

- Move character to position (with pathfinding)
- Play animation on object
- Trigger FMV
- Change map / cut
- Open/close doors
- Show dialogue
- Modify game state flags
- Trigger battle
- Play sound effect / music

Scripts are loaded per map-file from the ISO and patched at load time. The active script set changes every time the map changes.

---

## Submap Media State (`SubmapMediaState`)

Tracks what music and ambient sounds are playing on the current submap. Music changes when entering a new area or when a story event modifies the BGM.

`SubmapMusic08` is a small struct with the BGM track ID and transition behavior.

---

## Map Loading Flow

```
Transition to new submap (target map ID set)
    → Load map file from ISO/files/ cache
    → Apply script patches
    → Parse SubmapCuts, objects, collision geometry
    → Load environment (backgrounds, foreground textures)
    → Initialize submap objects (run their init scripts)
    → Restore player position
    → Begin ticking
```

`submapFullyLoaded_800bd7b4` flag is set once all async loads complete. Scripts wait for this before running.

---

## Post-Battle Return

`transitioningFromCombatToSubmap_800bd7b8` is the flag set when returning from battle to the submap. The engine uses it to play the battle-exit transition effect and restore the submap state.
