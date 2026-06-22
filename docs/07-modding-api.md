# Modding API

The modding API is built on the external `org.legendofdragoon:mod-loader` library and wired into the engine via `legend/game/modding/`. It has three pillars: **Events**, **Registries**, and **ModManager**.

**Mod-Loader source:** https://github.com/Legend-of-Dragoon-Modding/Mod-Loader
**Community mods and tools:** see [15-community-and-ecosystem.md](15-community-and-ecosystem.md)

---

## ModManager (`GameEngine.MODS`)

Discovers and loads mod JARs from the `mods/` directory. Each mod is a JAR with a manifest entry or descriptor declaring its mod ID, name, version, and dependencies.

Built-in mods are registered directly:
```java
GameEngine.MODS  // ModManager
// CoreMod and LodMod are registered programmatically, not as external JARs
```

Mods are loaded in dependency order. A mod can declare `depends: ["lod"]` to ensure it loads after LodMod.

`EnabledModsConfigEntry` — the in-game Mods menu reads this config to let users enable/disable installed mods.

---

## EventManager (`GameEngine.EVENTS`)

A synchronous, typed event bus.

### Firing an event

```java
EVENTS.postEvent(new ItemRegistryEvent(REGISTRIES.items));
```

### Subscribing to an event

In a mod class:
```java
EVENTS.registerListener(ItemRegistryEvent.class, this::onItemRegistry);

private void onItemRegistry(ItemRegistryEvent event) {
    event.registry().register(MY_MOD_ID, "my_sword", new MySword());
}
```

Events are fired on the main thread. Handlers must not block.

### Event categories (`legend/game/modding/events/`)

| Subpackage | Events |
|---|---|
| `battle/` | Turn start/end, damage dealt, status applied, battle start/end |
| `characters/` | Level up, stat change, element registration |
| `config/` | Config loaded, config changed |
| `engine/` | `EngineStateChangeEvent` — state transitions |
| `gamestate/` | Game loaded, game saved |
| `input/` | `InputActionRegistryEvent` — register new input actions |
| `inventory/` | `ItemRegistryEvent`, `EquipmentRegistryEvent`, `SpellRegistryEvent`, `GoodsRegistryEvent`, `ShopRegistryEvent` |
| `scripting/` | `ScriptAllocatedEvent` — a new script instance was created |
| `submap/` | Map loaded, object interacted |
| `worldmap/` | World map entered, location selected |

---

## Registries (`GameEngine.REGISTRIES`)

All extensible game concepts are stored in typed registries. A registry maps `RegistryId → T`.

### RegistryId

A `RegistryId` is a namespaced key: `namespace:name` (e.g. `"lod:dart_sword"`, `"mymod:chaos_blade"`).

### Available Registries

| Registry | Type | Registered via |
|---|---|---|
| Items | `Item` | `ItemRegistryEvent` |
| Equipment | `Equipment` | `EquipmentRegistryEvent` |
| Spells | `Spell` | `SpellRegistryEvent` |
| Goods | `Goods` | `GoodsRegistryEvent` |
| Shops | `Shop` | `ShopRegistryEvent` |
| Characters | `CharacterTemplate` | `RegisterCharacterTemplatesEvent` |
| Battle entity types | `BattleEntityType` | `BattleEntityTypeRegistryEvent` |
| Encounters | `Encounter` | `EncounterRegistryEvent` |
| Additions | `Addition` | `AdditionRegistryEvent` |
| Battle actions | `BattleAction` | `RegisterBattleActionsEvent` |
| Post-battle actions | | `RegisterPostBattleActionsEvent` |
| Engine state types | `EngineStateType` | `RegisterEngineStateTypesEvent` |
| Elements | `Element` | `ElementRegistryEvent` |
| Stat types | `StatType` | `StatTypeRegistryEvent` |
| Stat mod types | `StatModType` | `StatModTypeRegistryEvent` |
| Level-up actions | | `RegisterLevelUpActionsEvent` |
| DEFFs | | `RegisterDeffsEvent` |
| Input actions | `InputAction` | `InputActionRegistryEvent` |

### Reading from a registry

```java
Item sword = GameEngine.REGISTRIES.items.get(new RegistryId("lod", "dart_sword"));
```

---

## CoreMod (`legend/game/modding/coremod/`)

CoreMod is a built-in "mod" that is always active. It registers engine-level config and infrastructure:

### Config entries registered by CoreMod

| Config Key | Description |
|---|---|
| `RESOLUTION` | Window resolution |
| `FULLSCREEN` | Fullscreen toggle |
| `MASTER_VOLUME`, `MUSIC_VOLUME`, `SFX_VOLUME`, `FMV_VOLUME` | Audio levels |
| `ALLOW_WIDESCREEN` | Widescreen mode |
| `ADDITION_MODE` | Classic / Beginner |
| `ADDITION_TIMING_WINDOW` | Fine-tune addition timing |
| `MASH_MODE` | Auto-addition |
| `ENCOUNTER_RATE` | Normal / Reduced / None |
| `SAVE_ANYWHERE` | Save anywhere toggle |
| `CREATE_CRASH_SAVE` | Auto crash recovery save |
| `FRAME_SKIP` | Allow frame skipping |
| `REDUCE_MOTION_FLASHING` | Accessibility: reduce flashing |
| `INVENTORY_SIZE` | Expanded inventory limit |
| `SECONDARY_CHAR_XP_MULTIPLIER` | XP multiplier for bench characters |
| `RUN_BY_DEFAULT` | Run/walk swap |
| `BATTLE_TRANSITION_MODE` | Battle transition effect style |

CoreMod also registers core engine state types (loading overlay, etc.) and the physical damage formula.

### coremod/elements/

The element system (Fire, Water, Wind, Earth, Thunder, Non-elemental, Dark, Light) is registered here as part of CoreMod, since elements are an engine-level concept used in both combat formula and character definitions.

### coremod/shops/

Shop UI extension points — `GatherShopExtensionsEvent` lets mods add custom UI panels to the shop screen.

---

## Writing a Mod (Quickstart)

1. Create a Java project with Severed Chains as a dependency (via Jitpack or local Maven)
2. Implement the mod entry point interface (from `mod-loader`)
3. Register listeners in your mod's `init()` method:

```java
public class MyMod implements Mod {
    public static final String MOD_ID = "mymod";

    @Override
    public void init(ModContext ctx) {
        ctx.events().registerListener(ItemRegistryEvent.class, event -> {
            event.registry().register(MOD_ID, "chaos_blade", new ChaosBlade());
        });

        ctx.events().registerListener(GatherBattleActionsEvent.class, event -> {
            // Add a custom battle action for a specific character
            if (event.character().is(LodMod.CHARACTER_DART)) {
                event.actions().add(new MySpecialAction());
            }
        });
    }
}
```

4. Package as a JAR and drop into the `mods/` directory
5. Enable in-game via Options → Mods

---

## ConfigCollection (`GameEngine.CONFIG`)

All config values are stored in `ConfigCollection`. Reading:

```java
boolean widescreen = CONFIG.getConfig(CoreMod.ALLOW_WIDESCREEN_CONFIG.get());
int masterVolume   = CONFIG.getConfig(CoreMod.MASTER_VOLUME_CONFIG.get());
```

Config entries are themselves registry objects — `ConfigStorage` and `ConfigStorageLocation` control where values are persisted (file-based JSON).

Mods can register custom config entries and they will appear in the in-game options menu automatically.
