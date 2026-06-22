# Patches and Scripts

## ISO Unpacking (`legend/game/unpacker/`)

The first time the game runs (or after a version update), `Unpacker` extracts all game assets from the user-supplied disc images in `isos/`. Assets are cached in `files/` so subsequent launches don't re-extract.

### What gets extracted

- Script files (from every DRGN directory on the disc)
- Model files (TMD)
- Texture files (TIM)
- Audio samples (VAG)
- BGM sequences
- FMV files (MDEC streams)
- DABAS database tables

### Required Discs

| Disc | Serial | Notes |
|---|---|---|
| Disc 1 | SCUS-94491 | Main game, Disc 1 content |
| Disc 2 | SCUS-94584 | |
| Disc 3 | SCUS-94585 | |
| Disc 4 | SCUS-94586 | |

**Region:** NTSC-U (North America) only. Japanese (SCPS-10119–10122) and European (SCES-03043–03047) discs are detected and explicitly rejected. See https://psxdatacenter.com/games/U/T/SCUS-94491.html for the correct release.

**Format:** Raw `.bin` files (2352 bytes/sector, Mode 2 raw). Each disc ships as a `.bin / .cue` pair — only the `.bin` goes in `isos/`. Standard 2048-byte/sector `.iso` files will not work.

### Disc Structure

LoD spans 4 discs. Each disc's filesystem has a `DRGN` root directory. The Unpacker reads the ISO 9660 filesystem, walks the DRGN directory tree, and extracts files by their sector offset.

`DrgnFiles.java` — constants for well-known file IDs (e.g., the global data file, character data, etc.).

### File Caching

Extracted files go into `files/` with a directory structure mirroring `<disc>/<drgn>/<fileId>`. On startup, the engine checks a version hash; if the game version changed (detected from the ISO), it re-extracts.

---

## Script Format

### Binary format

Scripts are stored binary in the ISO. Each script file is a series of 32-bit words. The layout:
- Header: number of entry points, entry point offsets
- Body: opcode words

Each opcode word encodes: operation type (upper bits) + immediate parameter + parameter count + parameter type flags.

Parameters can be:
- **Immediate** — literal integer value embedded in the instruction
- **Param register** — one of 8 named param registers (`params_20[]`)
- **Storage** — a persistent named variable in the script's state
- **Pointer** — indirect through another value
- **String** — a UTF-8 string literal embedded inline in the script (e.g. `string["Hello!"]`)

**All in-game story dialogue and NPC text is stored as `string[...]` literals inside these script files.** There is no separate text/dialogue file — dialogue lives entirely within the script binary. To find or edit any spoken line, cutscene text, or NPC message, you must locate the script containing it, disassemble it, edit the string, and apply the change as a `.diff` patch (see the patching workflow below).

### Disassembly and Assembly

The external `script-recompiler` library (`org.legendofdragoon:script-recompiler`) provides:
- **Disassembler** — binary script → human-readable text
- **Assembler** — text → binary
- **Tokenizer / FateCompiler** — higher-level script language compiler

The text format looks like:

```
entry0:
  move storage[0] = param[0];
  wait 30;
  call sub_npcDialog param[0]=0x4a param[1]=string["Hello!"];
  yield;
```

For a full breakdown of the binary format, opcode table, patch pipeline internals, and FateCompiler, see **[14-script-recompiler.md](14-script-recompiler.md)**.

---

## Script Patching System

`ScriptPatcher` applies patches to scripts after extraction, before the game runs them. This is how the project fixes bugs and adds features without redistributing copyrighted script bytecode.

### Patch directory structure

```
patches/scripts/
└── <DRGN>/<fileId>/
    ├── 1.diff          ← first patch
    ├── 2.diff          ← second patch (applied after 1)
    └── 1.config.csv    ← optional config for patch 1
```

`<DRGN>` matches the disc directory name: `DRGN0`, `DRGN1`, `DRGN21`, `DRGN22`, `DRGN23`, `DRGN24`.

`<fileId>` is the file's index within that DRGN directory (integer).

Patches are applied in numerical order. Multiple patches to the same file stack.

### .diff format

Standard unified diff format, but applied to the **disassembled text** of the script. The workflow is:

1. Disassemble the binary script to text
2. Apply the `.diff` as a text patch
3. Reassemble the patched text back to binary
4. The game runs the patched binary

This means patches are readable as text diffs of script assembly — you can see exactly what changed and why.

### .config.csv

Some patches have a companion `.config.csv` file. This provides metadata about configuration changes the patch makes — used to expose patch behavior to the config system or for documentation purposes.

---

## Script Library Files (`patches/libs/`)

Reusable script code that other scripts can include. These are `.txt` files in the script assembly language.

| File | Purpose |
|---|---|
| `lookup_tables.txt` | Shared lookup tables (e.g. damage scaling, stat tables) |
| `widescreen.txt` | Widescreen camera adjustments (standard) |
| `widescreen.full.txt` | Widescreen camera adjustments (full/extended) |
| `char_utils.txt` | Character utility routines shared across scripts |
| `shadow.txt` | Character shadow rendering helpers |
| `throw_item_effects.txt` | Throwable item effect sequences |

Scripts reference these with an include directive. `ScriptManager` knows to look in `patches/libs/` for library resolution.

---

## Metadata Files (`patches/meta/`)

CSV files describing the script opcode schema. Used by the disassembler/assembler to know what parameters each opcode takes.

| File | Content |
|---|---|
| `descriptions.csv` | Human-readable descriptions of each script function ID |
| `enums.csv` | Named enum values (e.g., element IDs, animation IDs) |
| `params.csv` | Parameter types and constraints per opcode |
| `legend.game.combat.bent.BattleEntityStat.csv` | Maps stat registry names to their IDs for combat scripts |

These are the "schema" that makes the disassembled script text readable — without them, you'd see raw function indices instead of names.

---

## Binary Replacements (`patches/replacements/`)

For cases where a full file replacement is simpler than a script patch. Currently contains `chester.tim` — a replacement texture for a specific character (Chester is a dog in the game).

---

## DABAS (`legend/game/dabas/`)

DABAS (Database Access System) is the PS1 game's internal name for its tabular data format — essentially a binary database for game constants: item stats, enemy stats, equipment stats, spell effects, etc.

`DabasManager` parses DABAS files from the ISO and provides lookup by record type and ID. Much of what is now implemented in Java registries (items, spells, etc.) originally came from DABAS tables. As the project matures, DABAS data is being migrated to the typed registry system.

---

## MIDI Extraction (`unpacker/midi/`)

BGM sequences in the ISO are in a custom format. The `midi/` subpackage extracts and converts them to a form the sequencer can play. Some modding work involves replacing or modifying BGM data.

---

## Adding a New Script Patch (Workflow)

1. Identify the DRGN directory and file ID of the script you want to modify (using in-game debugger or known file maps)
2. Extract the script: it will be in `files/<disc>/DRGN<n>/<fileId>`
3. Disassemble it using the script-recompiler tool
4. Make your changes to the disassembled text
5. Generate a unified diff: `diff -u original.txt modified.txt > N.diff`
6. Place the diff in `patches/scripts/DRGN<n>/<fileId>/N.diff`
7. On next launch, `ScriptPatcher` applies your diff automatically

This workflow means all game modifications are version-controlled, human-readable text diffs — not binary blobs.
