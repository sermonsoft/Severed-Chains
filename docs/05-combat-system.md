# Combat System

The battle system lives in `legend/game/combat/`. It is one of the most complex subsystems, with many interacting components. Understanding the abbreviations is essential: **BENT** = Battle ENTity, **DEFF** = visual DEFect/eFFect.

---

## Entry Point

Battle begins when a random encounter triggers on the submap, or a scripted fight starts. The engine transitions to the battle `EngineState`. `Battle.java` is the orchestrator — it manages the battle loop, turn order, and action resolution.

---

## Battle Entities (`combat/bent/`)

Every combatant in battle — player character, dragoon form, monster — is a **Battle ENTity** (`BattleEntity27c`, named for its 0x27C-byte struct size).

### BattleEntity27c

The base class. Key fields:
- Stats: HP, MP, attack, defense, magic attack/defense, speed
- Status effects (poison, stun, fear, etc.)
- Position on the battlefield
- Current action being executed
- Animation state

### Subclasses

| Class | Represents |
|---|---|
| `PlayerBattleEntity` | A playable character in human form |
| `MonsterBattleEntity` | An enemy |
| (Dragoon form) | Player in dragoon transformation |

### BattleEntityType

`BattleEntityType` is a registry key identifying a specific kind of combatant (i.e., which monster, which character). Registered via `BattleEntityTypeRegistryEvent`. `LodMod` registers all LoD characters and monsters.

### BattleEntityStat

The stat system is fully data-driven. Stats are defined by `StatType`, `UnaryStatType`, `VitalsStat`, etc. registered in `Registries`. `patches/meta/legend.game.combat.bent.BattleEntityStat.csv` maps stat names to their registry entries for script/metadata reference.

---

## Turn Order (`legend/turnorder/`)

Turn order is calculated from character speed stats. The system is in its own top-level package (`turnorder/`) because it's a pure algorithm with no dependencies on the rest of the engine — easy to test and reason about independently.

---

## Battle Actions (`combat/ui/`)

What a player can do on their turn:

| Class | Description |
|---|---|
| `BattleAction` | Base interface for a selectable action |
| `GatherBattleActionsEvent` | Engine fires this to collect available actions for the current character |
| `RegisterBattleActionsEvent` | Mods register their action types |

`LodMod` registers standard actions: Attack, Magic, Item, Guard, Run, Additions. The UI (`combat/ui/`) queries available actions and builds the battle menu dynamically.

---

## Additions (`legend/game/additions/`)

Additions are LoD's signature mechanic — timed button-press sequences during a physical attack that extend the combo and deal more damage.

Each addition is registered via `AdditionRegistryEvent`. An addition definition specifies:
- The sequence of inputs required
- Timing windows for each press
- Damage multipliers per stage
- The animation to play

`AdditionMode` config lets players switch between Classic (tight windows) and Beginner (generous windows) modes. `MashMode` config enables auto-addition for accessibility.

The `legend/game/additions/` package contains the base addition logic; `legend/lodmod/additions/` contains LoD-specific addition implementations (Shana's Blossom Storm, Dart's Double Slash, etc.).

---

## Combat Formula (`combat/formula/`)

Damage and healing calculations. `Formula` is the base interface. `PhysicalDamageFormula` implements the standard physical damage roll. These are registered in `Registries` and referenced by battle actions and spells.

The formula system is mod-extensible — a mod can register a custom formula and have items or spells reference it.

---

## Visual Effects

### DEFF (`combat/deff/`)

DEFF stands for the PS1's effect format name. DEFFs are scripted visual effect sequences — particle bursts, weapon trails, magic spell animations. They're defined as data (parsed from ISO files) and played back by the DEFF engine.

`RegisterDeffsEvent` lets mods register custom DEFF packages. `LodMod` registers the retail DEFF package via `RetailDeffPackage`.

### Particles (`combat/particles/`)

Low-level particle system for battle effects. Individual particles with position, velocity, lifetime, and sprite.

### Effects (`combat/effects/`)

Higher-level effect wrappers — references to DEFFs plus timing/attachment information (e.g., "play this effect anchored to the target's head position").

---

## Encounters (`combat/encounters/`)

An encounter defines what enemies appear in a battle and under what conditions.

`EncounterRegistryEvent` — mods register encounter definitions. Each encounter specifies:
- Enemy composition (which `BattleEntityType` instances and how many)
- Battle environment (background, music)
- Post-battle rewards

`LodMod` registers all retail LoD encounters via `LodEncounters`. The submap system picks an encounter from a zone-specific encounter table based on encounter rate and random roll.

---

## Post-Battle Actions (`combat/postbattleactions/`)

What happens after a battle ends: experience distribution, level-ups, gold reward, item drops, addition level-ups. These are registered via `RegisterPostBattleActionsEvent`. Mods can intercept or extend the post-battle flow.

---

## Battle Environment (`combat/environment/`)

Each battle has a background (sky, terrain, interior, etc.). `EnvironmentFile` holds the geometry and textures for a battle background. The environment is loaded when the battle starts and rendered as the battle's backdrop.

---

## Battle UI (`combat/ui/`)

The in-battle UI: HP/MP gauges, action menus, turn order indicators, dragoon SP bar, addition input overlay, status icons. These are pure UI rendering classes that read from the current `BattleEntity27c` state.

`AlertIndicator14` (from `submap/`) shows the encounter warning before battles start.

---

## Battle Types

| Class | Role |
|---|---|
| `Battle.java` | Main battle orchestrator: tick loop, phase management |
| `BattleTransitionMode` | Controls how the battle transition (wipe effect) plays |
| `MashMode` | Addition auto-completion mode |
| `AdditionMode` | Addition difficulty mode |
| `SBtld` | Battle loading state |
| `SEffe` | Battle effect state |
| `Monsters.java` | Monster AI and behavior utilities |

---

## Battle Data Types (`combat/types/`)

Structs that carry state through the battle:

| Type | Description |
|---|---|
| `battlestate/` | Snapshot of full battle state (used for saving mid-battle if save-anywhere is on) |
| (Various `*Struct` types) | Named after their original byte sizes, e.g. the chapter struct at `ChapterStruct08` in submap |

---

## Battle Flow Summary

```
Encounter triggered (submap random or scripted)
    → BattleTransitionMode plays transition effect
    → Battle state init: load enemies, environment, music
    → Turn order calculated
    → Loop:
        ├─ Current unit's turn:
        │   ├─ If player: show action menu → player picks action
        │   │   ├─ Attack → Addition minigame → formula → damage
        │   │   ├─ Magic → DEFF plays → formula → damage/heal
        │   │   ├─ Item → apply item effect
        │   │   └─ Dragoon → transform or use dragoon magic
        │   └─ If enemy: MonsterAI picks action → executes
        ├─ Apply status effects at end of turn
        └─ Check win/lose conditions
    → Win: post-battle actions (XP, items, gold, level-ups)
    → Lose: game over screen
    → Return to submap or world map
```
