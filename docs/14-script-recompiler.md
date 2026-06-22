# Script Recompiler — Deep Dive

The `script-recompiler` is an external library (`org.legendofdragoon:script-recompiler`, version `0.7.6`) that provides the full toolchain for working with the PS1 game's custom scripting bytecode: disassembly, text diffing, reassembly, and a higher-level compiler.

**Source:** https://github.com/Legend-of-Dragoon-Modding/Script-Recompiler

It is used in two contexts:
- **At startup** — `ScriptPatcher` uses it to apply `.diff` patches to extracted script files before the game runs them
- **At runtime** — `ScriptManager` exposes it to the in-game script debugger and any mod code that needs to compile or inspect scripts

---

## The Binary Format

Each script file is a flat sequence of 32-bit words (big-endian integers). The layout:

```
[entry_count]           ← number of entry points
[entry0_offset]         ← word offset to entry point 0
[entry1_offset]         ← word offset to entry point 1
...
[opcodes...]            ← instruction words
```

### Instruction encoding

Each opcode is one header word, optionally followed by parameter words:

```
bits 31–24  opcode type  (maps to OpType enum)
bits 23–16  immediate parameter (opParam_18)
bits 15–12  number of parameters that follow
bits 11–0   type flags for each parameter (2 bits per param)
```

Parameter type flags (2 bits each):
- `00` — **Immediate**: literal integer value encoded inline
- `01` — **Param register**: one of 8 named param registers (`params_20[0]`–`params_20[7]`)
- `10` — **Storage**: a named persistent variable slot in the script's state
- `11` — **Pointer**: indirect — dereferences through another value

String literals (`string["..."]`) are a special case: they are stored as a length-prefixed UTF-8 byte sequence immediately following the opcode word.

---

## Opcode Table (`OpType.java`)

The 60+ opcodes map directly to the original PS1 interpreter's opcode table:

| Category | Opcodes |
|---|---|
| Flow control | `YIELD`, `REWIND`, `WAIT`, `WAIT_CMP`, `WAIT_CMP_0` |
| Data movement | `MOV`, `MOV_0`, `MEMCPY`, `SWAP_BROKEN` |
| Bitwise | `AND`, `OR`, `XOR`, `ANDOR`, `NOT`, `SHL`, `SHR` |
| Arithmetic | `ADD`, `SUB`, `MUL`, `DIV`, `MOD`, `INCR`, `DECR`, `NEG`, `ABS` |
| Fixed-point math | `MUL_12`, `DIV_12`, `SIN_12`, `COS_12`, `ATAN2_12`, `SQRT` |
| Branching | `JMP`, `JMP_CMP`, `JMP_CMP_0`, `WHILE`, `JMP_TABLE` |
| Subroutines | `GOSUB`, `RETURN`, `GOSUB_TABLE`, `CALL` |
| Script lifecycle | `FORK`, `FORK_REENTER`, `CONSUME`, `DEALLOCATE`, `DEALLOCATE_OTHER` |
| Stack | `PUSH`, `POP`, `CMP` |
| Debug / misc | `RAND`, `DEPTH`, `NOOP_96`–`NOOP_98` |

`CALL` is the most important opcode — it calls a named game function (e.g. `sub_npcDialog`, `sub_playAnimation`) by integer ID. The metadata files give these IDs human-readable names.

---

## Metadata (`patches/meta/`)

The metadata files are loaded by `MetaManager` and used by all tools to annotate raw function IDs and enum values:

| File | Purpose |
|---|---|
| `descriptions.csv` | Maps function IDs to human-readable names (e.g. `0x4a` → `sub_npcDialog`) |
| `params.csv` | Parameter types and constraints per function ID |
| `enums.csv` | Named enum values (element IDs, animation IDs, etc.) used as parameter values |
| `legend.game.combat.bent.BattleEntityStat.csv` | Stat registry names used in combat scripts |

Without metadata, disassembly shows raw integers. With it, you see:
```
call sub_npcDialog param[0]=0x4a param[1]=string["Have you heard about the Dragon?"];
```
instead of:
```
call 0x4a 0x4a 0x[raw bytes];
```

`ScriptManager.meta()` initialises `MetaManager` lazily on first use.

---

## Disassembler

`Disassembler.disassemble(name, bytes, branches, tableLengths)` parses the binary into a `Script` token tree. The `Translator` then renders the token tree to human-readable text.

**Extra hints via `.config.csv`**: Some scripts have jump tables or non-obvious branch targets that the disassembler can't infer from the binary alone. A companion `.config.csv` file in `patches/scripts/DRGN<n>/<fileId>/` provides these hints:

```csv
branch,0x1a4
table_length,0x2c0,8
```

- `branch` — marks an additional branch target offset
- `table_length` — tells the disassembler how many entries a jump table at a given offset has

`ScriptPatcher.getPatchConfigs()` reads these before calling the disassembler.

---

## Patch Pipeline

`ScriptPatcher.patchFile()` implements the full round-trip applied at startup:

```
files/<script>  ──►  disassemble  ──►  text lines
                                            │
                                    apply unified .diff
                                    (java-diff-utils)
                                            │
                                       text lines  ──►  assemble  ──►  files/<script>
```

Step by step:

1. **Read** the binary from `files/DRGN<n>/<fileId>` (already extracted from ISO)
2. **Back up** the original to `backups/DRGN<n>/<fileId>` (once, on first patch)
3. **Disassemble** the backup to a list of text lines
4. **Apply** the unified diff from `patches/scripts/DRGN<n>/<fileId>/N.diff`
5. **Assemble** the patched text back to binary
6. **Write** the patched binary back to `files/DRGN<n>/<fileId>`

Multiple `.diff` files (numbered `1.diff`, `2.diff`, etc.) are applied in order — they stack.

### Caching

CRC32 checksums of all `.diff` files (and their `#include`d library files) are stored in `files/patches/cache/scripts.csv`. On subsequent startups, `ScriptPatcher` only re-applies patches whose checksums have changed. This makes startup fast after the first extraction.

If a patch is removed from `patches/scripts/`, the patcher detects the missing entry and restores the original from `backups/` automatically.

---

## Assembler

`Assembler.assemble(Script)` encodes a `Script` token tree back to 32-bit words.

The full text → binary path is:
```
text  ──►  Tokenizer.tokenize()  ──►  Script token tree  ──►  Assembler.assemble()  ──►  byte[]
```

`Tokenizer` handles `#include` directives, resolving them from `patches/libs/` and `patches/scripts/`. This is how shared library scripts (e.g. `widescreen.txt`, `char_utils.txt`) are composed into multiple scripts without duplication.

---

## FateCompiler

`FateCompiler` is a higher-level compiler that takes a more readable "Fate" language and compiles it down to the assembler text format. It is used when writing new scripts from scratch rather than patching existing disassembled scripts.

```
Fate source  ──►  FateCompiler.compile()  ──►  assembly text  ──►  Assembler  ──►  byte[]
```

`ScriptManager.compile(name, source)` exposes this path.

---

## ScriptManager Integration

`ScriptManager` (`legend/game/scripting/ScriptManager.java`) holds live instances of all tools:

```java
private FateCompiler compiler;
private final Assembler assembler = new Assembler();
private Tokenizer tokenizer;
private Disassembler disassembler;
```

All are initialised lazily via `ScriptManager.meta()` on first use. Public API:

| Method | What it does |
|---|---|
| `disassemble(name, bytes)` | Binary → Script token tree |
| `assemble(name, text)` | Text → binary (via Tokenizer + Assembler) |
| `assemble(Script)` | Token tree → binary (Assembler only) |
| `compile(name, source)` | Fate source → binary (FateCompiler + Assembler) |
| `meta()` | Returns loaded Meta (initialises lazily) |

---

## Working with Scripts (Practical Workflow)

### Reading a script

1. Find the script in `files/DRGN<n>/<fileId>`
2. Call `SCRIPTS.disassemble(name, Files.readAllBytes(path))` or use the in-game script debugger
3. Pass optional branch/table hints if the disassembler misses jumps

### Writing a patch

1. Disassemble the original (from `backups/` to avoid reading a previously-patched version)
2. Edit the disassembled text
3. `diff -u original.txt modified.txt > N.diff`
4. Place the diff in `patches/scripts/DRGN<n>/<fileId>/N.diff`
5. Restart — `ScriptPatcher` applies it automatically

### Writing a new script from scratch

Use `SCRIPTS.compile(name, fateSource)` to compile Fate language directly to bytes, or `SCRIPTS.assemble(name, asmText)` for the lower-level assembly format.

---

## Source Reference

| File | Role |
|---|---|
| `legend/game/scripting/ScriptManager.java` | Holds tool instances; public API for compile/assemble/disassemble |
| `legend/game/scripting/OpType.java` | Enum of all 60+ opcodes with their integer codes |
| `legend/game/unpacker/scripts/ScriptPatcher.java` | Startup patch pipeline: diff → disassemble → patch → assemble |
| `patches/meta/descriptions.csv` | Function ID → name mapping |
| `patches/meta/params.csv` | Parameter schema per function |
| `patches/meta/enums.csv` | Named enum values for parameters |
| `patches/scripts/` | `.diff` patch files, organised by DRGN directory and file ID |
| `patches/libs/` | Shared script library files (`#include`-able) |
