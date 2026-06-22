# Community and Ecosystem

Resources, tools, and the broader modding community around Severed Chains.

---

## Official Links

| Resource | URL |
|---|---|
| Community website | https://legendofdragoon.org |
| Modding overview page | https://legendofdragoon.org/modding/ |
| GitHub organisation | https://github.com/Legend-of-Dragoon-Modding |
| Discord server | https://discord.gg/legendofdragoon |
| Mod discussion channel | #modding on the Discord |
| Modding docs (Google Drive) | https://drive.google.com/drive/u/0/folders/1V73BC8X9j_FW1lo6DiQI7FXDzhmQ77wM |
| Mod and feature wishlist | https://github.com/orgs/Legend-of-Dragoon-Modding/projects/3 |

**Lead developer:** LordMonoxide (Monoxide)
**Community director:** DrewUniverse

All public repositories are licensed **AGPL-3.0**.

---

## GitHub Organisation Repositories

The org hosts 28 repositories. The most relevant to development work:

### Core infrastructure

| Repo | Language | Description |
|---|---|---|
| [Severed-Chains](https://github.com/Legend-of-Dragoon-Modding/Severed-Chains) | Java | The main game repo (444★, 43 forks, 221 open issues) |
| [Script-Recompiler](https://github.com/Legend-of-Dragoon-Modding/Script-Recompiler) | Java | Standalone disassembler/assembler for the LoD scripting bytecode — the library used internally as `org.legendofdragoon:script-recompiler` |
| [Mod-Loader](https://github.com/Legend-of-Dragoon-Modding/Mod-Loader) | Java | The mod/event/registry framework — used as `org.legendofdragoon:mod-loader` |

### Modding tools

| Repo | Language | Description |
|---|---|---|
| [Severed-Chains-Devkit](https://github.com/Legend-of-Dragoon-Modding/Severed-Chains-Devkit) | GLSL | Dev kit for mod authors |
| [Severed-Chains-Metadata-Utility](https://github.com/Legend-of-Dragoon-Modding/Severed-Chains-Metadata-Utility) | Java | Scrapes metadata from the SC codebase to feed other tools (e.g. script debugger, disassembler) |
| [TLoD-Assets-Manager](https://github.com/Legend-of-Dragoon-Modding/TLoD-Assets-Manager) | Python | Asset management and extraction tooling |
| [Additional-Additions-Editor](https://github.com/Legend-of-Dragoon-Modding/Additional-Additions-Editor) | Java | Visual editor for creating custom additions — no programming required |

### Published mods (source)

| Repo | Language | Description |
|---|---|---|
| [Additional-Additions](https://github.com/Legend-of-Dragoon-Modding/Additional-Additions) | GLSL | Custom additions mod |
| [sc-dragoon-modifier](https://github.com/Legend-of-Dragoon-Modding/sc-dragoon-modifier) | Java | Dragoon Modifier hard mode ported to Severed Chains |
| [Dragoon-Modifier](https://github.com/Legend-of-Dragoon-Modding/Dragoon-Modifier) | C# | Legacy emulator RAM editor (no longer updated) |

### Community

| Repo | Description |
|---|---|
| [Modding-Ideas-and-Discussion](https://github.com/Legend-of-Dragoon-Modding/Modding-Ideas-and-Discussion) | GitHub Issues used as a public mod wishlist and discussion board |

---

## Current Mods

### New / Active

| Mod | Description |
|---|---|
| **Additional Additions** | Custom addition editor — build additions from existing pieces, no code. Custom additions shared as JSON files. |
| **Archipelagoon** | Multiworld randomizer — send/receive unlocks between players in LoD or other games. Sync and async modes. |
| **Altergoon** | Element reassignment — Dart=Darkness, Haschel=Wind, etc. |
| **Icon Turn Order** | Large icon turn order display on the left, similar to Expedition 33. |
| **Legend of Tides** | Fishing minigame; first mod with full 3D weapon models and crossover content. |

### Featured / Stable

| Mod | Description |
|---|---|
| **Battle Rewards** | EXP/Gold multiplier from 1/4× to 10× |
| **Dragoon Modifier** | Tougher combat, new mechanics, Hell Mode (in beta) |
| **Irongoon Randomizer** | Randomizer with configurable randomness level |
| **Rhythm Minigame** | Guitar Hero / DDR-style addition timing (requires SC 2.1 build) |
| **Stardust Indicators** | Visual hints for stardust locations on maps |
| **Reshade** | Shader mod for enhanced visuals |

---

## Installing Mods

1. Download and unzip the mod
2. Place the `.jar` and any supplementary files **directly** inside `Severed-Chains/mods/`
   - Do not place the folder itself — only the contents of the folder
3. Launch the game
4. **New Campaign screen → Mods** — enable the mod before starting
5. Check the mod's listing for any Options screen config entries

Mods can also be toggled on existing campaigns via the campaign selection screen, though mid-campaign mod changes may cause compatibility issues (a warning is shown).

**Common mistake:** Placing the entire mod folder inside `mods/` rather than the `.jar` file directly. The game will not detect the mod if the `.jar` is nested in a subfolder.

---

## Modding API Status

The public modding API is in active development and not yet officially released for public use. Scope when complete:

- Dialogue and script changes
- Playable characters and bosses
- Additions and special abilities
- 3D models and textures (backgrounds, characters, battlefields)
- Audio (music, SFX, voiceovers)
- Game modes and custom mechanics
- Multiplayer (co-op and PVP combat — planned)

To get involved or ask questions, join the #modding channel on the Discord server.

---

## Legacy Mods (Emulation Era)

These mods targeted emulators and are no longer updated, though some may be ported to Severed Chains:

| Tool | Description |
|---|---|
| **Dragoon Modifier** | Temporary RAM editor; applies changes while running alongside the emulator |
| **LODModS** | Permanent disc image patcher; full modpack available |

LODModS mods include: 64-item inventory, encounter rate fix, full script revision, EXP to all party members, half HP mod, and more. Always back up disc images before applying.

---

## Contributing to Severed Chains

- Issues and PRs: https://github.com/Legend-of-Dragoon-Modding/Severed-Chains (221 open issues as of June 2026)
- Ask in #modding on Discord to get started
- Financial support: Ko-fi for Monoxide and DrewUniverse (links on the GitHub org page)
- The `Modding-Ideas-and-Discussion` repo tracks the community mod wishlist
