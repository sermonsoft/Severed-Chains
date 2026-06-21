# Localisation Guide

How to add a new language to Severed Chains. There are three independent layers: the font atlas, the UI string files, and the in-game dialogue. All three must be addressed for a complete translation.

---

## Overview

| Layer | What it covers | Difficulty |
|---|---|---|
| Font atlas | Which characters can be rendered at all | Medium (Latin/Cyrillic) → High (CJK) |
| `.lang` files | UI text: menus, item names, config labels | Easy |
| Script `.diff` patches | All in-game dialogue and NPC text | High (volume) |

---

## Layer 1 — Font Atlas

### How the font system works

The font is a bitmap texture atlas. Two fonts ship with the project:

```
gfx/fonts/default.png   ← pixel-art font matching the PS1 original
gfx/fonts/default.json  ← glyph map: char → UV rect in the atlas
gfx/fonts/smooth.png    ← smoother alternative font
gfx/fonts/smooth.json
```

`FontManager` loads a font by reading the JSON, then for each character looks up its UV coordinates in the PNG. The active font is controlled by the `RETAIL_FONT_CONFIG` config entry (`CoreMod.java`), which defaults to `default.json`.

The JSON glyph format supports Unicode via hex codepoints:

```json
{
  "name": "Original",
  "glyphs": {
    "A":      { "texU": 0,  "texV": 0,  "texW": 8, "texH": 16, "x": 0, "y": 0, "w": 8,  "h": 16, "colour": false },
    "0x0410": { "texU": 16, "texV": 32, "texW": 8, "texH": 16, "x": 0, "y": 0, "w": 10, "h": 16, "colour": false }
  }
}
```

Any Unicode character can be registered by adding its hex codepoint as a key. The renderer calls `font.queueChar(c)` for each character — if the glyph is missing, nothing is drawn (silent fallback to blank).

### Current glyph coverage

The default font has **125 glyphs**: printable ASCII (0x20–0x7E) plus a handful of symbols (·, ×, and private-use controller button icons at `0xE0xx`–`0xE2xx`). No Cyrillic, no CJK.

### Adding Cyrillic (Russian)

Russian requires ~66 Cyrillic characters (U+0410–U+044F, plus Ё/ё at U+0401/U+0451).

Steps:
1. Draw the Cyrillic glyphs in the same pixel-art style as the existing Latin characters and add them to `default.png` (or a new `ru.png`)
2. Add an entry to `default.json` (or a new `ru.json`) for each codepoint, with its UV position and width
3. If using a separate JSON, add a config option or locale-switching logic to load it when the locale is Russian

### Adding Japanese

Japanese requires hiragana (U+3041–U+3096), katakana (U+30A0–U+30FF), and a kanji subset (common-use kanji easily exceed 2,000 characters). This is too large for a single small atlas.

Recommended approach:
1. Create a dedicated `ja.png` atlas at a larger resolution (e.g. 1024×1024 or multi-page)
2. Create `ja.json` mapping all required codepoints
3. Register a new font via `GameEngine.FONTS.get(Path.of("gfx/fonts/ja.json"))` and set it as `DEFAULT_FONT` when the locale is Japanese

CJK characters are typically square (16×16 px at the same scale as the existing 8×16 Latin glyphs), so the `w` field for each glyph would be 16 rather than 8. This affects text layout — see Layer 4 below.

---

## Layer 2 — UI String Files (`.lang`)

### How locale resolution works

At startup, `Main.java` captures the OS locale:

```java
public static final Locale ORIGINAL_LOCALE = Locale.getDefault();
```

`LangManager.initialize()` uses this locale to find the right lang file for each mod. The resolution path is:

```
src/main/resources/<modId>/lang/<language>_<COUNTRY>.lang   ← exact match
src/main/resources/<modId>/lang/<language>.lang             ← language fallback
src/main/resources/<modId>/lang/en.lang                     ← English fallback
```

So a user running a Japanese OS (`ja_JP`) will automatically load `ja.lang` if it exists, falling back to `en.lang` if not.

### Files to translate

| File | Mod ID | Contents |
|---|---|---|
| `src/main/resources/lod/lang/en.lang` | `lod` | Item names, equipment names/descriptions, character names, spell names, addition names |
| `src/main/resources/lod_core/lang/en.lang` | `lod_core` | Menus, config labels, campaign selection, load/save UI |
| `src/main/resources/turn_order/lang/en.lang` | `turn_order` | Turn order mod strings |
| `lang/unpacker/en.lang` | unpacker | Disc loading and unpacking messages |

To add Russian: create `ru.lang` (or `ru_RU.lang`) alongside each `en.lang`, using the same keys, with Russian values.

### Lang file format

Standard Java properties format, UTF-8 encoded:

```properties
lod.character_templates.dart.name=Dart
lod.equipment.broad_sword.name=Broad Sword
lod.equipment.broad_sword.description=
```

String formatting uses Java's `String.format` syntax — `%s`, `%d`, `%%` for a literal percent sign.

---

## Layer 3 — In-Game Dialogue (Script Patches)

All NPC dialogue and story text is embedded as `string["..."]` literals inside binary script files extracted from the PS1 disc images. After unpacking, scripts live in:

```
files/DRGN0/     ← Disc 1 scripts
files/DRGN1/
files/DRGN21/    ← Disc 2
files/DRGN22/    ← Disc 3
files/DRGN23/    ← Disc 4
files/DRGN24/
```

To translate dialogue for a single script:

1. **Identify the script** by file ID (use the in-game debugger or `DrgnFiles.java` constants)
2. **Disassemble**: use the `script-recompiler` tool to convert the binary to text
3. **Translate**: edit the `string["..."]` values in the disassembled text
4. **Generate a diff**: `diff -u original.txt translated.txt > 1.diff`
5. **Place the patch**: `patches/scripts/DRGN<n>/<fileId>/1.diff`

The engine applies all patches automatically on startup. See [09-patches-and-scripts.md](09-patches-and-scripts.md) for the full workflow.

This is the largest part of a translation project — Legend of Dragoon has thousands of lines of dialogue across 4 discs. A complete translation requires patching a large number of script files.

---

## Layer 4 — Text Layout Considerations

### Character width

Each glyph has its own `w` field in the JSON, so variable-width characters work natively. The `font.charWidth(c)` method reads this at render time. Latin glyphs are typically 5–8px wide; Cyrillic glyphs are similar. CJK characters are typically 16px wide (double-width) at the same text size.

### Text wrapping

The current textbox renderer breaks lines on spaces. Japanese text has no spaces between words — you would need to add Unicode line-breaking rules (e.g. break on CJK punctuation, or after any CJK character up to a column limit) in `Text.java`.

### Textbox width

In-game dialogue boxes have fixed pixel widths inherited from the PS1 layout. Dense languages may require either smaller text scale or wider boxes. The `renderTextboxText` method in `Text.java` controls layout.

### Right-to-left scripts

Arabic and Hebrew are not supported. The renderer draws strictly left-to-right with no bidirectional text support. Adding RTL would require significant changes to `Text.java`.

---

## Summary: What to build per language

### Russian

1. Add ~66 Cyrillic glyphs to `default.png` and `default.json`
2. Create `ru.lang` for `lod`, `lod_core`, `turn_order`, and `unpacker`
3. Create `.diff` patches for all script files containing dialogue

### Japanese

1. Create a new font atlas (`ja.png` + `ja.json`) with hiragana, katakana, and required kanji
2. Wire in a locale-aware font loader in `GameEngine.java`
3. Add CJK line-breaking logic in `Text.java`
4. Create `ja.lang` for all four lang directories
5. Create `.diff` patches for all dialogue scripts
6. Review textbox widths for double-width character layout

---

## Source Reference

| File | Role |
|---|---|
| `legend/core/font/FontManager.java` | Loads font JSON and PNG atlas |
| `legend/core/font/Font.java` | Per-character glyph lookup and width calculation |
| `legend/game/Text.java` | Text rendering and textbox layout |
| `legend/core/GameEngine.java` | `DEFAULT_FONT` init; `LANG` manager init with OS locale |
| `legend/game/Main.java` | `ORIGINAL_LOCALE = Locale.getDefault()` |
| `gfx/fonts/default.json` | Current glyph map (125 Latin glyphs) |
| `src/main/resources/lod/lang/en.lang` | English UI strings (reference for translation) |
