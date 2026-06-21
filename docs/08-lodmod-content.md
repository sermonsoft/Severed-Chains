# LodMod — Game Content Layer

`legend/lodmod/` is the Legend of Dragoon content implementation. It is structured as a mod (registered as `"lod"`) so the engine has no hardcoded LoD knowledge. Everything game-specific lives here.

---

## LodMod.java

The entry point. On startup it:

1. Registers all `InputAction`s (movement, menu navigation, combat)
2. Registers `EngineStateType`s (submap, world map, battle, title, FMV, credits)
3. Listens to all registry events and populates them with LoD content
4. Registers LoD-specific config entries (`LodConfig`)

### Input Actions Registered

LodMod registers input actions for:
- Character movement (8 directions)
- General menu navigation (up, down, left, right, confirm, cancel)
- Battle-specific inputs (attack, guard, menu)
- Addition button sequences (mapped to shape buttons)
- Camera controls

All actions are in the `lod` namespace: `lod:move_up`, `lod:confirm`, etc.

### Engine State Types Registered

| State Type | Engine State Class |
|---|---|
| Title | Title screen |
| World Map | World map 3D navigation |
| Submap | Field exploration |
| Battle | Turn-based combat |
| FMV | Video playback |
| Credits | End credits |
| Loading | Loading overlay |

---

## Characters (`lodmod/characters/`)

Character definitions for all 8 playable party members:

| Character | Notes |
|---|---|
| Dart | Main protagonist, Fire element |
| Shana / Miranda | Archer, Light element |
| Lavitz / Albert | Lancer, Wind element |
| Rose | Dark element |
| Haschel | Thunder element |
| Meru | Water element |
| Kongol | Earth element |

Each character definition registers:
- Base stats and growth curves
- Element affiliation
- Available additions
- Dragoon spirit (unlocks dragoon transformation)
- Equipment slot configuration
- Level-up stat gain (via `RegisterLevelUpActionsEvent`)

`LodCharacterTemplates` registers all character templates.

---

## Items (`lodmod/items/`)

All consumable and key items:
- Healing items (Healing Potion, Healing Fog, Spirit Potion, etc.)
- Status cure items (Pellet, Detox Sash, etc.)
- Combat items (Burn Out, Gushing Magma, etc.)
- Key items (story-critical, not usable in battle)

Each item is a class implementing `Item` that defines:
- Use effect (what happens when consumed)
- Icon reference
- Sellable/tradeable flags
- Target type (single ally, all allies, single enemy, etc.)

---

## Equipment (`lodmod/equipment/`)

Weapons, armors, and accessories:

- **Weapons** — per-character (Dart can't equip Rose's weapons), with attack power, element, and optional special effects
- **Armors** — defense and magic defense values, element resistances
- **Accessories** — stat bonuses, status immunities, passive effects

`LodEquipment` registers all equipment. Equipment is stat-data driven: each piece defines its stats as `StatMod` entries (see the stat system in [03-core-layer.md](03-core-layer.md)).

`EquipmentTypes` — LoD's equipment type system has Weapon, Armor, Helmet, Accessory, Arm slots. Characters have different valid slot configurations registered via `GatherCharacterEquipmentTypesEvent`.

---

## Spells (`lodmod/spells/`)

Magic and Dragoon magic spells:

- **Magic** — MP-cost spells (Double Slash, Astral Drain, etc.) usable in human form
- **Dragoon Magic** — SP-cost abilities usable in Dragoon transformation (Final Burst, Rose Storm, etc.)
- **Dragoon Special** — the unique transformation ability per character

Each spell defines:
- SP or MP cost
- Effect formula reference
- DEFF (visual effect) reference
- Target type
- Element

`LodSpells` registers all spells.

---

## Additions (`lodmod/additions/`)

Each character's timed attack sequences:

| Character | Additions (examples) |
|---|---|
| Dart | Double Slash, Volcano, Burning Rush, Crush Dance, Blazing Dynamo |
| Shana | Flower Storm, Sniper Lash |
| Lavitz/Albert | Harpoon, Ray Typhoon, Gust of Wind Dance |
| Rose | Whip Smack, More and More, Hard Blade |
| Haschel | Double Punch, Flurry of Styx |
| Meru | Hammer Spin, Cool Boogie |
| Kongol | Pursuit, Inferno |

Each addition is a class that defines its input sequence and per-hit damage multipliers. The base class in `legend/game/additions/` provides the timing/input framework; lodmod subclasses implement the specific sequences.

---

## Battle Actions (`lodmod/battleactions/`)

The combat actions available in the battle menu:

- `AttackAction` — triggers addition minigame
- `MagicAction` — opens spell submenu
- `ItemAction` — opens usable item list
- `GuardAction` — reduces incoming damage for one turn
- `RunAction` — attempt to flee (success based on speed)
- `DragoonAction` — opens dragoon menu (transform, dragoon magic)

These implement the `BattleAction` interface and are registered via `RegisterBattleActionsEvent`.

---

## Encounters (`LodEncounters`)

`LodEncounters` registers all enemy encounter definitions for every area of the game. Each encounter specifies:
- Enemy types and counts (up to 6 enemies in a group)
- Battle background
- BGM track
- Drop table (items and gold)
- XP and gold reward

Encounter tables for each submap zone are referenced from the map's encounter data in the ISO.

---

## Shops (`LodShops`)

`LodShops` registers shop inventories for all merchants in the game. Each shop is a list of `ItemStack` entries with buy/sell prices. The shop UI reads from these registries dynamically.

---

## Post-Battle Actions (`LodPostBattleActions`)

Handles the flow after a battle:
- Distribute XP to active party members
- Distribute partial XP to bench members (modified by `SECONDARY_CHAR_XP_MULTIPLIER` config)
- Process level-ups (call `RegisterLevelUpActionsEvent` handlers)
- Distribute gold
- Roll item drops
- Increment addition experience

---

## Retail Campaign Type (`RetailCampaignType`)

`RetailCampaignType` defines the structure of a "campaign" — essentially the full LoD playthrough. It holds:
- Starting state (new game → intro FMV → first submap)
- Save/load semantics
- Disc management (4-disc game, tracks which disc is needed)

This abstraction means a mod could theoretically define an entirely different campaign with its own progression.

---

## Legacy (`Legacy.java`)

Compatibility code for loading older save formats. As the project evolves and save format versions increment, `Legacy` provides migration shims so old saves remain loadable.

---

## Key Constants in LodMod

LodMod exposes its registered `RegistryId`s as public static fields for other code to reference:

```java
LodMod.CHARACTER_DART          // RegistryId for Dart
LodMod.CHARACTER_SHANA         // etc.
LodMod.INPUT_ACTION_GENERAL_MOVE_UP
LodMod.INPUT_ACTION_GENERAL_MOVE_DOWN
// ... etc.
```

This allows other mods to check `if (entity.is(LodMod.CHARACTER_DART))` without hardcoding strings.
