# Dev Environment Setup Guide

Full instructions for getting Severed Chains building and running in IntelliJ IDEA, with platform-specific notes.

---

## Step 1 — Install JDK 25

The project uses **Java 25** (Amazon Corretto 25). The `launch-*` scripts and `download-java` script pull Corretto automatically for end users, but for development you need it installed locally.

> The README says Java 21 — this is outdated. The `build.gradle` and all launch scripts use JDK 25.

**Current Homebrew version:** `corretto@25 (25.0.3.9.1)` — verified June 2026.

### macOS

```bash
brew install --cask corretto@25
```

Or download the `.pkg` directly:
https://docs.aws.amazon.com/corretto/latest/corretto-25-ug/macos-install.html

After install, JDK home is:
```
/Library/Java/JavaVirtualMachines/amazon-corretto-25.jdk/Contents/Home
```

Verify the install:
```bash
/Library/Java/JavaVirtualMachines/amazon-corretto-25.jdk/Contents/Home/bin/java -version
# Expected: openjdk version "25" ...
```

### Windows

Download the `.msi` installer:
https://docs.aws.amazon.com/corretto/latest/corretto-25-ug/windows-7-install.html

After install, JDK home is typically:
```
C:\Program Files\Amazon Corretto\jdk25.0.3_9
```

### Linux / Steam Deck

```bash
# Debian/Ubuntu
sudo apt install java-25-amazon-corretto-jdk

# Or via SDKMAN
sdk install java 25.0.3-amzn
```

---

## Step 2 — Place Your ISO Files

The unpacker scans the `isos/` folder at the project root. Filenames don't matter — it identifies each disc by reading the PS1 serial number from the ISO header (sector 16 of the disc image).

```
Severed-Chains/
└── isos/
    ├── (any name).bin    ← Disc 1  SCUS-94491
    ├── (any name).bin    ← Disc 2  SCUS-94584
    ├── (any name).bin    ← Disc 3  SCUS-94585
    └── (any name).bin    ← Disc 4  SCUS-94586
```

**All 4 discs required.** The unpacker loops indefinitely waiting for all 4 before extraction begins.

### Region

**NTSC-U (North America) only.** The correct version is:
- Title: The Legend of Dragoon
- Publisher: Sony
- Region: NTSC-U
- Released: June 11, 2000
- Serials: SCUS-94491 / SCUS-94584 / SCUS-94585 / SCUS-94586
- Reference: https://psxdatacenter.com/games/U/T/SCUS-94491.html

Other regions are detected but rejected at runtime with a "wrong region" error:
- **Japanese** (SCPS-10119 through SCPS-10122) — will not work
- **European** (SCES-03043 through SCES-03047) — will not work

### File Format

Each disc is a single-track `.bin / .cue` pair. **Only the `.bin` file goes in `isos/`** — the `.cue` file is not read and can be left out.

The `.bin` must be a raw PS1 disc image at **2352 bytes/sector** (Mode 2, raw). Standard `.iso` files (2048 bytes/sector, cooked) will not work — the sector sync headers required to identify the disc and read XA audio are stripped in that format.

---

## Step 3 — Open in IntelliJ

1. **File → Open** → select the `Severed-Chains/` folder (the one containing `build.gradle`)
2. When prompted, choose **Open as Gradle project**
3. Gradle syncs automatically — wait for it to finish (watch the bottom status bar)
   - It downloads all dependencies including LWJGL natives for your platform
   - If sync fails, check that command-line `git` is installed and on your `PATH` — Gradle uses it

---

## Step 4 — Set the JDK in IntelliJ

1. **File → Project Structure → Project**
2. Under **SDK**, click the dropdown → **Add SDK → JDK...**
3. Paste the path to your JDK 25 home:
   - macOS: `/Library/Java/JavaVirtualMachines/amazon-corretto-25.jdk/Contents/Home`
   - Windows: `C:\Program Files\Amazon Corretto\jdk25.0.3_9`
   - Linux: `/usr/lib/jvm/java-25-amazon-corretto`
4. Set **Language level** to **25**
5. Click **Apply → OK**

---

## Step 5 — Run Configurations

The repo ships IntelliJ run configs in `.run/` — they appear automatically in the toolbar dropdown. No manual setup needed.

| Config | Use when |
|---|---|
| **game** | Normal development — full compile check before run, assertions on |
| **game (no error check)** | Fast iteration — skips compile step, run immediately |
| **game (lwjgl debug)** | Debugging render issues — enables LWJGL debug agent |

The `game` config uses these VM flags (pre-configured, do not need to change):

```
-Xms1g -Xmx2g
-ea
-Djoml.fastmath -Djoml.sinLookup -Djoml.useMathFma
--add-opens java.base/java.util=ALL-UNNAMED
--add-exports java.base/jdk.internal.misc=ALL-UNNAMED
--enable-native-access=ALL-UNNAMED
```

The `-ea` flag (assertions enabled) is important — the codebase uses assertions defensively and many bugs surface as assertion errors before becoming silent corruption.

**Working directory** — if you need to check it: Edit Configurations → game → Working directory should be `$PROJECT_DIR$`. This is what makes `./isos/` and `./files/` resolve correctly.

---

## Step 6 — First Run

Select **game** from the dropdown and click Run. On first launch:

1. A loading screen appears: "Loading discs..."
2. The unpacker reads all 4 discs, decompresses files, converts XA audio, applies patches
3. Everything writes to `files/` — this takes **2–5 minutes** depending on disk speed
4. Once done, `files/version` is written (currently `5`) — future launches skip extraction

If extraction is interrupted, delete the entire `files/` directory and rerun.

---

## Platform-Specific Notes

### macOS Tahoe (26.x)

There are known IntelliJ issues on macOS Tahoe where the IDE freezes or becomes unresponsive after launch. The root cause is the Metal renderer deadlocking on Tahoe's updated window compositor.

**Affected versions:** IntelliJ 2025.1.x and earlier — confirmed broken on:
- `2025.1.3 Community / build IC-251.26927.53 / macOS 26.3.1`

**Fixed in:** IntelliJ 2025.2.2+. Confirmed working on:
- `2026.1.3 Ultimate / build IU-261.25134.95 / macOS 26.3.1` — Metal Rendering ON, no freezes.

You can confirm the issue is present if **Help → About** shows `Metal Rendering is ON` **and** you're on a version earlier than 2025.2.2. On 2025.2.2+ Metal ON is fine and expected.

**If you are stuck on 2025.1.x — disable Metal renderer:**
1. **Help → Edit Custom VM Options**
2. Add at the bottom:
   ```
   -Dsun.java2d.metal=false
   ```
3. Restart IntelliJ

**Recommended path:** Upgrade to 2026.1.x. No workaround needed, better Gradle tooling, and the IDE itself now runs on JDK 25 (`25.0.3+9-b329.124 aarch64` on Apple Silicon in 2026.1.3).

**IDE runtime vs project JDK:**
- IntelliJ 2025.1.x: bundled runtime is JDK 21 (`21.0.7+9-b895.130 aarch64`). Project SDK must be set to Corretto 25 separately.
- IntelliJ 2026.1.x: bundled runtime is JDK 25 (`25.0.3+9-b329.124 aarch64`). You can use the JetBrains JDK 25 listed in the SDK dropdown directly, or point to Corretto 25 — both work.

**Corretto 25 on Tahoe:** Corretto 25.0.3.9.1 (current Homebrew cask) is fully compatible with macOS Tahoe 26.x. A beta-era JDK bug misreported `os.version` as `16.0` instead of `26.0`, but this was resolved in production releases.

### Windows

If the game window opens but immediately crashes with a native error, check your GPU drivers are up to date — LWJGL's OpenGL context creation can fail with very old drivers.

For systems with both integrated and discrete GPUs (most laptops), run `gpu-optional-setup.bat` once after first launch to register the correct GPU preference. Alternatively: Windows Settings → Display → Graphics → add `jdk25\bin\java.exe` manually.

### Linux / Steam Deck

GPU preference is set in `launch.conf` at the project root:
- `GPU_PREFERENCE=0` — auto
- `GPU_PREFERENCE=1` — discrete (NVIDIA/AMD dedicated)
- `GPU_PREFERENCE=2` — integrated

For Steam Deck, use the `launch-steamdeck` script (or the steamdeck Gradle build target) instead of `launch-linux`.

---

## Troubleshooting

**Gradle sync fails with "git not found"**
Install Git and ensure it's on your system `PATH`. IntelliJ bundles Git but Gradle uses the system one.

**"Disk not found" for one or more discs**
The file is probably a 2048-byte/sector ISO, not a raw 2352-byte PS1 image. Re-rip the disc with ImgBurn in "Read Disc to Image File" → "Device" → set Read Speed to minimum and ensure "Raw" mode is used.

**`UnsupportedClassVersionError` at runtime**
IntelliJ is using the wrong JDK. Go to File → Project Structure → confirm SDK is JDK 25.

**Game starts but crashes within seconds**
Most likely `-ea` (assertions) is exposing a state corruption early. Check the log output — assertion errors include the file and line number pointing directly at the problem.

**IntelliJ doesn't show the run configs**
The `.run/` directory needs to be at the project root. If you opened a subdirectory instead of the project root, close and reopen correctly.

**`files/` is partially extracted and game won't start**
Delete the entire `files/` directory and rerun. A partial extraction leaves no `files/version` file and the unpacker will re-extract everything cleanly.

**`Unable to initialize SDL3` / `No available video device` (macOS)**
`-XstartOnFirstThread` is missing from the run config. This flag is required on macOS for SDL3/OpenGL to access the display. It can be silently lost if a run config is reset, duplicated, or if you switch to a different config that doesn't include it.

Check: **Run → Edit Configurations → game → VM options**. The first entry must be `-XstartOnFirstThread`. If missing, add it and re-run.

> This is the most common recurring crash on macOS. Any time you see `No available video device`, check this flag first.
