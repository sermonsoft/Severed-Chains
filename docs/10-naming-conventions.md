# Naming Conventions and Legacy Code

Understanding the naming conventions is critical to navigating this codebase. Much of it carries the fingerprints of its origin as a MIPS disassembly.

---

## The Decompilation History

The original Legend of Dragoon binary (`SCUS_944.91`) was a MIPS executable for the PS1. Decompilation tools produced Java source where:
- **Functions** were named by their address: `sub_800128c4`
- **Variables** were named by their memory address: `DAT_800babc8`
- **Structs** were named by their size: `struct_52c`
- **Files** were named by the EXE segment they were from: `SCUS94491BPE_8004.c`

The Java port preserved much of this naming as a reference layer. Over time, things get renamed as their purpose is understood — but this is a multi-year effort and much legacy naming remains.

---

## `@Method` Annotation

```java
@Method(0x800128c4L)
public static void loadQueuedOverlay() { ... }
```

Every method decompiled directly from a PS1 function carries `@Method` with the original MIPS address. This lets you:
- Cross-reference with PS1 modding resources and disassembly databases
- Trace execution paths between Java and original assembly
- Verify the decompilation against reference disassemblies

The annotation is defined in `legend/core/memory/Method.java` with `@Retention(RUNTIME)` so it's visible via reflection.

---

## Scus Files

```java
Scus94491BpeSegment.java
Scus94491BpeSegment_8004.java
Scus94491BpeSegment_8005.java
Scus94491BpeSegment_8006.java
Scus94491BpeSegment_800b.java
```

`SCUS_944.91` is the filename of the PS1 executable. `BPE` refers to the executable format. The hex suffix (`_8004`, `_8005`, `_800b`) is the memory segment address — different segments of the executable loaded at different addresses in the PS1's 2MB RAM.

These files are essentially **namespace containers** — static method and field dumps from large C source files the decompiler produced. As the project matures, code is pulled out of these files into properly named classes.

In practice:
- `Scus94491BpeSegment_800b` holds the most important global game state (`gameState_800babc8`, `submapId_800bd808`, etc.)
- `Scus94491BpeSegment_8004` holds the engine state function dispatch tables
- `Scus94491BpeSegment_8005` holds submap and collision globals

---

## Address-Named Variables

```java
public static GameState52c gameState_800babc8;
public static int submapId_800bd808;
public static boolean submapFullyLoaded_800bd7b4;
public static int collidedPrimitiveIndex_80052c38;
```

The hex suffix is the PS1 RAM address where this variable lived. This naming is deliberately preserved:
- Makes it easy to map Java code back to assembly listings
- Disambiguates variables with similar purpose (there could be multiple "current map" variables)
- Serves as a breadcrumb trail for verifying correctness

When a variable's purpose is fully understood and it's been moved to an appropriate class, it often gets renamed. But the address suffix remains in the original locations as a reference.

---

## Struct-Named Classes

```java
GameState52c          // 0x52C bytes in original
BattleEntity27c       // 0x27C bytes
SubmapObject210       // 0x210 bytes
MapTransitionData4c   // 0x4C bytes
SavePointRenderData44 // 0x44 bytes
ChapterStruct08       // 0x08 bytes
```

The hex suffix is the original struct size in bytes. This helps when cross-referencing with PS1 memory dumps or other decompilation tools — you can search for a struct of a known size to find the right class.

As fields are understood and typed, the struct size suffix may remain even after the class is otherwise clean, because removing it could break cross-references.

---

## SItem, SMap, SEffe, SBtld

These are named after the original PS1 source file prefixes recovered from debugging symbols in the binary:

| Name | Meaning |
|---|---|
| `SItem` | "Scus Item" — shared item/menu state |
| `SMap` | "Scus Map" — submap data |
| `SEffe` | "Scus Effect" — battle effects state |
| `SBtld` | "Scus Battle Data" — battle loading/data |

The `S` prefix was a convention in the original Japanese development code.

---

## DRGN File IDs

File IDs in `patches/scripts/` are integers corresponding to a file's position in the DRGN directory on the ISO disc. There is no human-readable mapping shipped in the repo — the mapping has to be known or discovered by extracting the ISO and examining the file positions.

`DrgnFiles.java` defines constants for the well-known file IDs (global data, specific maps, etc.).

---

## DAT_ Variables

Occasionally you see:
```java
static int _800bd7ac;
static int _800bd7b0;
```

These are variables whose purpose hasn't been fully determined yet — the address is the only identifier. The underscore prefix flags them as "not yet named." When a developer figures out what one does, they rename it.

This is active decompilation work — spotting these and figuring out their purpose is one way to contribute.

---

## Practical Guide: Reading a Scus Method

If you encounter something like:

```java
@Method(0x80012a84L)
public static void loadGameStateOverlay(final EngineStateType<?> engineState, @Nullable final FileData saveData) {
```

To understand it:
1. The `@Method` address `0x80012a84` is the PS1 RAM address of this function
2. The function name `loadGameStateOverlay` has been reverse-engineered from what it does
3. If you need to verify its behavior, search for `0x80012a84` in PS1 disassembly resources for LoD
4. Parameters and return values are Java translations of the original MIPS calling convention

---

## Modernization Status

The codebase exists on a spectrum from "raw decompilation" to "clean Java":

| Status | Example |
|---|---|
| Raw — address names, no docs | `_800bd7ac` |
| Partially named — purpose known, still in Scus file | `submapFullyLoaded_800bd7b4` |
| Named and moved — own class, idiomatic Java | `EngineStates.currentEngineState` |
| Fully refactored — typed, documented, uses modern APIs | `GameEngine.EVENTS`, registry system |

When reading the code, expect all four levels mixed together. The game loop, combat, and submap are the areas with the most remaining raw-decompilation code. The modding API, save system, and audio are the most modernized.
