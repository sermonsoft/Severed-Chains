# Controls Reference

Default input bindings sourced from `CoreMod.java` (menu/global actions) and `LodMod.java` (gameplay actions). All bindings marked `editable` can be remapped in the in-game controls menu. Bindings marked `fixed` cannot be rebound.

---

## Menu Navigation (fixed)

| Action | Keyboard | Gamepad |
|---|---|---|
| Navigate up / down / left / right | W/A/S/D or Arrow keys | D-pad / Left stick |
| Confirm | Space or Enter | A |
| Back / Cancel | Escape | B |
| Page Up | Page Up | LB |
| Page Down | Page Down | RB |
| Jump to top (Home) | Home | LT |
| Jump to bottom (End) | End | RT |
| Delete | Q | X |
| Sort | X | Y |
| Advanced options | V | Select |
| Help | H | Start |
| Mods list | M | Y |
| Textbox confirm | Enter | A |

---

## Field Exploration — Submap

| Action | Keyboard | Gamepad | Remappable |
|---|---|---|---|
| Move | W/A/S/D or Arrow keys | D-pad / Left stick | Yes |
| Run (hold) | Left Shift | B | Yes |
| Interact | Space or Enter | A | Yes |
| Open inventory | E | Y | Yes |
| Toggle object indicators | Q | RB | Yes |

---

## World Map

| Action | Keyboard | Gamepad | Remappable |
|---|---|---|---|
| Move | W/A/S/D or Arrow keys | D-pad / Left stick | Yes |
| Rotate camera left | R | LB | Yes |
| Rotate camera right | T | RB | Yes |
| Zoom out | Z | LT | Yes |
| Zoom in | X | RT | Yes |
| Show destinations / map | L | Start | Yes |
| Services / summon Queen Fury or Coolon | Q | X | Yes |

---

## Battle

| Action | Keyboard | Gamepad | Remappable |
|---|---|---|---|
| Attack / confirm addition hit | Space | A | Yes |
| Counter / cancel addition | Left Shift | B | Yes |
| Additions menu | E | Y | Yes |
| Rotate camera | Q | RB | Yes |
| Guard | G | — | Yes |
| Options / pause battle menu | Escape | Start | Yes |

Items, Spells, Transform, Escape, and Special actions are accessed through the battle menu (Options). The `bttl_items`, `bttl_spells`, `bttl_transform`, `bttl_escape`, and `bttl_special` actions are registered but their default key bindings resolve through the menu system.

---

## Global / System

| Action | Keyboard | Gamepad | Remappable |
|---|---|---|---|
| Toggle fullscreen | F1 | — | Yes |
| Speed up game | = or Numpad+ | — | Yes |
| Slow down game | - or Numpad- | — | Yes |
| Toggle speed (cycle presets) | — | — | Yes |
| Turbo (hold) | — | — | Yes |
| Skip FMV | Enter | Y | Fixed |
| Title screen — check for update | U | Y | Fixed |
| Title screen — convert memory card | C | X | Fixed |

---

## Developer / Debug

These bindings are always active when running from source. They are hidden from the in-game controls UI.

| Action | Keyboard |
|---|---|
| Open debugger panel | F12 |
| Pause / unpause game | F11 |
| Frame advance (hold) | F10 |
| Frame advance (single step) | F9 |
| Toggle wireframe render | F2 |
| Reload shaders | F5 |
| Toggle free camera | Ctrl+M |
| Free cam — forward / back | I / K |
| Free cam — left / right | J / L |
| Free cam — up / down | O / U |

---

## Source Reference

All bindings are registered in `registerDefaultInputBindings()`:

| File | Covers |
|---|---|
| `legend/game/modding/coremod/CoreMod.java` | Menu navigation, system actions, debug, free cam, FMV, title screen |
| `legend/lodmod/LodMod.java` | Field movement, world map, battle, inventory |

To add or change a binding in code, find the relevant `INPUT_ACTION_*` constant and add an `.add(action, new ScancodeInputActivation(InputKey.X))` or `ButtonInputActivation(InputButton.X)` call in the `registerDefaultInputBindings` event handler.
