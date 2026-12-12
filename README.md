# RedDead2‑Trainer

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-db2777?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-dc2626?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-0284c7?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-7c3aed?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-0369a1?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
</div>

*An open‑source, customizable trainer for Red Dead Redemption 2 that empowers players to tailor their single‑player experience.*

---

## Overview

RedDead2‑Trainer is a community‑driven project that provides a flexible, in‑game overlay allowing users to modify a wide range of gameplay parameters while preserving the integrity of the original game files. Built on a modern, modular architecture, the trainer supports Windows 10/11 and integrates seamlessly with the latest official updates of **Red Dead Redemption 2** (both the story mode and the online mode, where permitted by the game's terms of service).

The primary goal of this repository is to give players a reliable, well‑documented tool for personal experimentation, learning, and accessibility. All features are implemented in C++ with a clean, extensible codebase that encourages contributions, testing, and educational use.

---

## Key Features

- **Dynamic In‑Game Overlay** – Real‑time graphical UI that can be toggled on or off without leaving the game.
- **Comprehensive Stat Modification** – Adjust health, stamina, dead‑eye, horse attributes, and more with precise sliders and numeric entry fields.
- **World Manipulation**
 - Spawn vehicles, horses, and NPCs at the player’s location.
 - Teleport to any discovered waypoint or custom coordinate set.
 - Control weather, time‑of‑day, and ambient lighting.
- **Mission & Event Controls**
 - Skip or restart missions instantly.
 - Enable or disable random encounters and side‑quests.
- **Inventory Management**
 - Add or remove weapons, ammunition, consumables, and clothing items.
 - Unlock all outfits and accessories with a single click.
- **Performance Tweaks**
 - Toggle frame‑rate caps, V‑Sync, and resolution scaling on the fly.
 - Enable “low‑latency” mode for smoother input response.
- **Save‑Game Utilities**
 - Create, load, and delete save slots directly from the overlay.
 **-** Export and import save snapshots for backup or sharing.
- **Scripting Engine**
 - Write Lua scripts to automate repetitive actions or create custom scenarios.
 - Built‑in script editor with syntax highlighting.
- **Modular Plugin System**
 - Load third‑party plugins without recompiling the core trainer.
 - API documentation provided for developers who wish to extend functionality.
- **Accessibility Options**
 - High‑contrast UI theme, scalable fonts, and screen‑reader friendly navigation.
 - Adjustable key bindings to accommodate diverse input devices.

---

## Configuration

### Prerequisites

| Component | Minimum Version | Notes |
|-----------|----------------|-------|
| Windows OS | 10 (1809) or later | 64‑bit only |
| DirectX | 11 | Required for overlay rendering |
| Visual C++ Redistributable | 2019 (x64) | Installer bundled in `runtime/` |
| .NET Framework | 4.7.2 | Used by the optional UI helper tools |
| Game Installation Path | `C:\Program Files\Rockstar Games\Red Dead Redemption 2` (default) | Can be overridden in `config.ini` |

### Directory Layout

```
RedDead2-Trainer/
│
├─ bin/ ← Compiled binaries (trainer.exe, plugins/)
├─ config/ ← Default configuration files (config.ini, keybinds.json)
├─ scripts/ ← Example Lua scripts
├─ docs/ ← Additional documentation, API reference
├─ runtime/ ← Required redistributables
└─ src/ ← Source code (C++, Lua bindings)
```

### Core Configuration (`config/config.ini`)

```ini
[General]
# Enable or disable the overlay at startup
OverlayEnabled = true

# Default hotkey to toggle the overlay (Virtual-Key codes)
OverlayToggleKey = 0x5A ; 'Z' key

# Language for UI text (en, fr, de, es, zh)
Language = en

[Performance]
# Target FPS (0 = unlimited)
TargetFPS = 60
LowLatencyMode = false

[Accessibility]
HighContrast = false
FontScale = 1.0
```

> **Tip:** After editing `config.ini`, restart the trainer to apply changes.

### Plugin Management

Plugins are simple DLLs placed in `bin/plugins/`. Each plugin must expose a `PluginEntry` function that follows the official API contract. The trainer scans the folder at launch and loads all valid plugins automatically.

---

## Usage Steps

1. **Install Prerequisites**
 - Verify that the Visual C++ 2019 Redistributable (x64) is installed.
 - Ensure DirectX 11 runtime is up‑to‑date via the Windows Update service.

2. **Clone the Repository**
   ```bash
 git clone https://github.com/your‑org/RedDead2-Trainer.git
 cd RedDead2-Trainer
   ```

3. **Build the Project (Optional)**
 - Open `RedDead2-Trainer.sln` in Visual Studio 2022.
 - Select **Release | x64** configuration.
 - Build the solution (`Ctrl+Shift+B`). The compiled binaries appear in `bin/Release/`.

4. **Run the Trainer**
 - Double‑click `trainer.exe`.
 - If the game is already running, the trainer will attach automatically; otherwise, launch the game from the trainer’s **Launch Game** button.

5. **Open the Overlay**
 - Press the default toggle key (**Z**) to display the overlay.
 - Navigate the menu using mouse or assigned keyboard shortcuts.

6. **Adjust Settings**
 - **Stats** – Move sliders for health, stamina, etc., or type exact values.
 - **World** – Choose a weather preset, set the time, or click **Teleport** to a saved location.
 - **Inventory** – Click **Add Item**, search the catalogue, and confirm.

7. **Save Your Profile**
 - After configuring your preferred setup, click **Save Profile** and give it a descriptive name.
 - Profiles can be loaded later, allowing you to switch between different gameplay styles instantly.

8. **Use Scripts (Advanced)**
 - Place a Lua file in the `scripts/` folder.
 - Open the **Script Manager** from the overlay, select the script, and click **Run**.
 - Scripts can interact with any exposed trainer function, enabling automation of complex sequences.

9. **Exit Cleanly**
 - Close the overlay, then press **Ctrl+Shift+Q** (default) to gracefully detach the trainer and return to the game.

---

## Troubleshooting

| Symptom | Possible Cause | Resolution |
|---------|----------------|------------|
| Trainer fails to attach to the game | Game not started as administrator | Run both the game and `trainer.exe` with **Run as administrator**. |
| Overlay is invisible or flickering | Incompatible graphics driver version | Update GPU driver to the latest stable release from NVIDIA/AMD/Intel. |
| Hotkeys do not respond | Conflict with another program (e.g., Discord overlay) | Change the conflicting hotkey in `config/keybinds.json` or disable the other overlay. |
| Saved profiles disappear after restart | `profiles/` directory missing write permission | Ensure the user account has write access to the repository folder. |
| Lua script crashes the trainer | Script error (nil reference, infinite loop) | Open the **Log** tab, locate the error message, and correct the script. Use `print()` statements for debugging. |
| Performance drop when overlay is active | High UI refresh rate on low‑end hardware | Reduce `TargetFPS` in `[Performance]` section or enable **LowLatencyMode = true**. |
| Trainer crashes on startup (access violation) | Missing Visual C++ runtime | Reinstall the redistributable from `runtime/vc_redist.x64.exe`. |
| No sound after enabling “Low‑Latency Mode” | Audio driver incompatibility | Disable **LowLatencyMode** or update the audio driver. |

**General Debugging Steps**

1. Open the **Log** window from the overlay (`F12`).
2. Look for lines prefixed with `[ERROR]` or `[WARN]`.
3. Copy the relevant snippet and search the repository’s **Issues** page for similar reports.
4. If the issue is new, open a new issue providing:
 - OS version and GPU model.
 - Trainer version (`trainer.exe --version`).
 - Steps to reproduce.
 - Log excerpt.

---
