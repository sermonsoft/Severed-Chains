# Boot Flow — From `main()` to Player Input

This document traces the full startup sequence: from `Main.main()` through the intro screen, FMV, and title screen state machine, to the moment a player makes a selection.

---

## Overview

```
Main.main()
  └─ GameEngine.start()
       ├─ PLATFORM.init()          SDL3 window + input
       ├─ bootMods()               registries, input bindings, events
       └─ RENDERER.run()           [blocks — drives render loop]
            └─ loadGfx()           [GL context ready]
                 └─ renderIntro()  [logo fade + asset extraction]
                      └─ transitionToGame()
                           └─ Fmv.playCurrentFmv(0, TITLE)
                                └─ EngineStates.loadGameStateOverlay(Ttle)
                                     └─ Ttle.tick()  [title screen state machine]
                                          ├─ New Game  → NewCampaignScreen → transitionToNewCampaign()
                                          └─ Load Game → CampaignSelectionScreen → transitionToLoadedGame()
```

---

## Phase 1 — `GameEngine.start()`

**File:** `legend/core/GameEngine.java`

Runs on the main thread. Key sequence:

1. Constructs `GPU`, `SPU`, `AUDIO_THREAD` (emulated PS1 hardware).
2. Calls `PLATFORM.init()` — creates the SDL3 window and registers input devices.
3. Starts a background thread that runs `bootMods()`:
   - Discovers mod JARs in `mods/` via `MOD_ACCESS.findMods()`
   - Initialises all registries: `engineStateTypes`, `campaignTypes`, `inputActions`, `items`, etc.
   - Calls `REGISTRY_ACCESS.initialize()` for each registry, which fires registry events so mods can add their content
   - Calls `InputBindings.initBindings()` to wire default key/button mappings
   - Loads lang files for UI strings
4. Initialises audio (`AUDIO_THREAD.init()`), GPU (`GPU.init()`), Discord Rich Presence.
5. Calls `RENDERER.run()` — **this call blocks** and becomes the render loop for the lifetime of the process.

---

## Phase 2 — Intro Screen (`renderIntro`)

**File:** `legend/core/GameEngine.java`, method `loadGfx()` + `renderIntro()`

When the OpenGL context is ready, `RENDERER` calls back into `loadGfx()` on the render thread:

- Loads `gfx/textures/intro/title1.png` and `title2.png` (the SCE/SCEA publisher logos).
- Loads `gfx/textures/loading.png` (the animated loading eye).
- Builds a fullscreen quad for rendering these textures.
- Switches the render callback to `renderIntro()`.
- Registers raw input handlers (keyboard, mouse, gamepad button) that call `skip()` to fast-forward past the logos.

`renderIntro()` then runs every frame, driving a time-based fade animation:

| Time window | Effect |
|---|---|
| 0–5 s | Fade logos in |
| 5–13 s | Fade logo 1 out |
| 13–17 s | Fade logo 2 out, loading eye fades in |
| > 17 s | Check if asset extraction finished; if yes, call `transitionToGame()` |

`skip()` collapses the timer to zero, causing `renderIntro()` to immediately check for extraction completion on the next frame.

> Asset extraction (`Unpacker`) runs in a background thread during Phase 1. On first launch it reads all 4 `.bin` disc images from `isos/` and writes the game files to `files/`. The intro screen acts as the loading gate.

---

## Phase 3 — FMV + Engine State Switch

**Files:** `legend/game/Fmv.java`, `legend/game/EngineStates.java`

`transitionToGame()` cleans up the intro textures and event handlers, then calls:

```java
Fmv.playCurrentFmv(0, CoreEngineStateTypes.TITLE.get());
```

This plays FMV index 0 (the Dragon Campaign opening cinematic). When playback finishes, the FMV system queues the `TITLE` engine state:

```java
engineStateOnceLoaded_8004dd24 = CoreEngineStateTypes.TITLE.get();
```

On the next tick, `EngineStates.loadQueuedOverlay()` fires:

1. Resets `menuStack`.
2. Calls `loadGameStateOverlay(CoreEngineStateTypes.TITLE.get(), null)`.
3. If a previous engine state exists, calls `currentEngineState.destroy()`.
4. Constructs a new `Ttle` via `EngineStateType.constructor_00.get()` (i.e. `Ttle::new`).
5. Calls `Ttle.init()`.
6. Posts `EngineStateChangeEvent` so mods can react to the transition.
7. Updates Discord Rich Presence.

---

## Phase 4 — Title Screen (`Ttle`)

**File:** `legend/game/title/Ttle.java`

`Ttle` extends `EngineState<Ttle>`. Its `tick()` is called every game tick and dispatches via `loadingStage`:

| Stage | Method | What happens |
|---|---|---|
| 0 | `initializeMainMenu()` | Loads music package 1; starts async scan for existing saves/memcards; begins loading DRGN texture files (5718, 5719); resets all state; advances to stage 1 |
| 1 | `loadTextures()` | Waits for DRGN files to arrive; builds OpenGL quads for background, logo, trademark, and menu text atlas; advances to stage 2 |
| 2 | `waitForFilesToLoad()` | Waits for the async save scan Future to complete; advances to stage 3 |
| 3 | `renderMainMenu()` | Active title screen — runs the logo/fire animation sub-state and renders the menu |
| 4 | `fadeOutForNewGame()` | Fade-out then push `NewCampaignScreen` |
| 5 | `waitForSaveSelection()` | Fade-out then push `CampaignSelectionScreen` |
| 7 | `fadeOutForOptions()` | Fade-out then push `OptionsCategoryScreen` |
| 8 | `fadeOutForQuit()` | Fade-out then close window |
| 9 | `fadeOutForCategorizeSave()` | Prompt to name uncategorized legacy saves |
| 10 | `fadeOutForMemcard()` | Prompt to convert PS1 memory card files |
| 11 | `fadeOutForLinks()` | Fade-out then push `AboutScreen` |

### Menu animation sub-state (`menuLoadingStage`)

Within stage 3, a second state machine controls the visual sequence:

| menuLoadingStage | Effect |
|---|---|
| 0 | Background scrolls in from off-screen |
| 1 | Logo fades in |
| 2 | Logo flash effect plays |
| 3 | Menu options are live and accept input |
| 4 | Idle reset (returns to 3) |

---

## Phase 5 — Menu Options and Input

The 5 menu options correspond to `selectedMenuOption` indices 0–4:

| Index | Label | loadingStage set |
|---|---|---|
| 0 | New Game | 4 |
| 1 | Load Game | 5 (hidden/disabled if no saves exist) |
| 2 | Options | 7 |
| 3 | About / Links | 11 |
| 4 | Quit | 8 |

### Input handling

`addInputHandlers()` (called in stage 0) registers listeners on `RENDERER.events()`:

- **D-pad / arrow keys:** increment or decrement `selectedMenuOption`, wrapping around; skips index 1 if `hasCampaigns == false`.
- **Confirm (cross / Enter):** sets `menuState_800c672c = 3`, which `renderMenuOptions()` catches to set `loadingStage`.
- **Mouse move:** each frame checks whether the cursor overlaps a menu quad and updates `selectedMenuOption`.
- **Mouse click:** same as confirm once an option is hovered.

The `menuState_800c672c` inner switch in `renderMenuOptions()` drives per-frame transparency animation for the option labels (idle dim vs. selected bright vs. fade-out-others-on-confirm).

---

## Phase 6 — New Game Flow

`fadeOutForNewGame()` calls `fadeOutToMenu(NewCampaignScreen::new, callback)`:

1. Starts a 16-frame fade-out (`startFadeEffect`).
2. After 16 frames, pushes `NewCampaignScreen` onto `menuStack` via `initMenu(RENDER_NEW_MENU, ...)`.
3. Removes title screen input handlers; calls `deallocate()` to free title screen GPU resources.

`NewCampaignScreen` presents:
- Campaign name text field
- Campaign type dropdown (populated from `REGISTRIES.campaignTypes`)
- Mods checkbox list (from `MODS.getAllModIds()`)
- Start button

When Start is confirmed, the screen sets `loadingNewGameState_800bdc34 = true`. The callback in `Ttle` detects this and calls:

```java
campaignType.get().transitionToNewCampaign(gameState_800babc8);
```

For the default retail campaign (`RetailCampaignType`), this plays FMV 2 and then transitions to the `SUBMAP` engine state, dropping the player into the first scene of the game.

---

## Phase 7 — Load Game Flow

`waitForSaveSelection()` calls `fadeOutToMenuAsync`:

1. Async: calls `SAVES.loadAllCampaigns()` to read all save files from `saves/`.
2. Pushes `CampaignSelectionScreen` once loading completes.

When the user picks a save:

```java
engineStateOnceLoaded_8004dd24 = REGISTRIES.engineStateTypes
    .getEntry(screen.getSelectedSave().engineState).get();
campaignType.get().transitionToLoadedGame(gameState_800babc8);
```

`loadQueuedOverlay()` then switches to the saved engine state on the next tick, restoring the player to wherever they last saved.

---

## Key Classes Summary

| Class / File | Role |
|---|---|
| `legend/core/GameEngine.java` | Bootstrap, intro screen, `transitionToGame()` |
| `legend/game/EngineStates.java` | Engine state machine: `loadQueuedOverlay()`, `loadGameStateOverlay()` |
| `legend/game/modding/coremod/CoreEngineStateTypes.java` | Registers `TITLE` and `CREDITS` engine state types |
| `legend/game/title/Ttle.java` | Title screen: loading stages, menu rendering, input, option dispatch |
| `legend/game/inventory/screens/NewCampaignScreen.java` | New game form (name, campaign type, mods) |
| `legend/game/inventory/screens/CampaignSelectionScreen.java` | Load game save picker |
| `legend/game/saves/CampaignType.java` | Abstract base for campaign transitions |
| `legend/lodmod/RetailCampaignType.java` | Retail LoD campaign: sets up characters, plays FMV, enters SUBMAP |
| `legend/game/Fmv.java` | FMV playback; queues next engine state when done |
