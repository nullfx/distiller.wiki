# The recipe workshop

The **recipe workshop** is where you change a game's recipe and look after its bottle. Open it with **Edit Recipe…** in a game's menu (or **Finish Setup…** on a game that isn't ready). It has three tabs, **Settings**, **Recipe File** and **Bottle**, and a bar along the bottom with **Play** (or **Stop**), **Submit to Community…**, **Save** and **Done**.

Changes to the Windows version, registry, graphics layer or winetricks are applied to the bottle when you **Save**. Save before you play: **Play** is turned off while there are unsaved changes.

## Settings

For a game a launcher installed (Steam, Battle.net), Settings has only what's the game's own: its **Launch options** (Steam passes them to the game) and **Runs through**. Everything else belongs to the launcher's bottle and is set in the launcher's recipe (**Open Steam's Recipe**).

### Runs through

Some games start through a launcher of their own, which Steam starts first (Baldur's Gate 3's Larian Launcher, for example). **Add the Game's Own Launcher…** names it: a **Name**, its **Program** in the game's folder (**Choose…** opens the folder), the **Arguments it adds**, and the **Arguments that skip it** if the game has them. **Skip it** starts the game without that launcher; the minus button removes it. It's shared with the recipe as a [launch stage](Concepts#launcher-stages), so Distiller and other players know which program is the game.

### Program to launch

**Program** lists the Windows programs in the game's bottle; choose the game's `.exe`. If it isn't listed, run the game's installer from the **Bottle** tab first, then **Look for Programs Again**.

### Details

The **Game title** and **Recipe name**, and notes for other players.

### Official installer

Shared recipes install the game from the publisher's own download, never a copy hosted elsewhere.

| Field | |
| --- | --- |
| **Download link** | The publisher's direct link to the installer (`https://…`). Leave it empty to download from the page instead. |
| **Download page** | The publisher's page with the download (`https://…`). |
| **Installer arguments** | Optional, such as `/S` for a silent install. |
| **The installer changes with updates** | For installers whose file changes with every release (game launchers, for example). The recipe then checks the installer's publisher signature instead of a fixed checksum. |

**Get from Download Page…** finds the link for you: Distiller opens the publisher's download page in a private browser; click the download for Windows as usual. Distiller saves the installer, notes the page and every address the download went through, and checks which one another player's Distiller can download directly, without the page's cookies and without links that expire. Then:

- **Use This Installer** fills in the link that works (and the page);
- **Use the Download Page** keeps only the page, when no link works on its own; players then download the installer on that page in Distiller's browser when they install the game, and Distiller checks it's the same installer.

### Wine

| Setting | |
| --- | --- |
| **Graphics** | The graphics layer: D3DMetal, DXMT, DXVK or WineD3D. If it isn't installed, Distiller says so and offers to install it. Distiller only offers layers your installed Wine can run. |
| **Windows version** | The version Windows programs see (Windows 11, 10, 8.1, 8, 7, XP). Windows 10 suits most games. |
| **Synchronization** | **MSync** (fastest), **ESync**, or **None**. Leave it on MSync unless a game hangs. |

### Winetricks

Runtime libraries installed into the bottle, such as fonts, .NET Framework, Visual C++ runtimes and DirectX extras. Components Distiller recommends for this game are marked **Suggested**. Only add what the game needs: each one takes time to install, and .NET Framework can take half an hour.

### Performance & display

Curated options for the chosen graphics layer, such as asynchronous shader compilation or a frame-rate limit for DXVK, MetalFX upscaling for DXMT, the Metal performance HUD, and **Retina resolution**. Each option says what it does and its trade-off, and is saved in the recipe as an environment setting (under **Advanced**), so it's shared with the recipe.

### Advanced

| Field | |
| --- | --- |
| **Launch arguments** | Arguments for the game's program, such as `-windowed` or `-dx11`. |
| **Environment** | One per line, as `NAME=value`, for example `DXMT_CONFIG=d3d11.preferredMaxFrameRate=60`. Only Wine and graphics-layer settings are allowed. |
| **DLL overrides** | One per line, as `name=value`, for example `d3d9=native`. |

## Recipe File

The recipe as YAML, checked as you type (**Valid recipe**, or what's wrong). **Save YAML** saves it, **Revert** throws away your edits. The editor is plain text: quotes and dashes stay as you type them (no "smart" substitutions that would break YAML), and edits you haven't saved survive the recipe changing underneath (a launcher's sync, say). **Open in Editor** writes the tab's text to the game's recipe file and opens it in your own editor; save it there and come back to Distiller, and your changes appear in the tab for **Save YAML**. For a Steam or Battle.net game, the launcher's own arguments (such as `-applaunch <id>`) are always put back in their place, so edits can't duplicate or lose them. **Export…** saves a copy anywhere.

The format is described by the schemas in [nullfx/distiller-recipes](https://github.com/nullfx/distiller-recipes), and the website's [recipe format](https://nullfx.github.io/distiller/docs/#recipes) section shows an example.

## Bottle

Everything about this game's bottle on your Mac. Nothing here changes the recipe other players get, except **Run Installer…**.

### Install

**Run Installer…** runs a Windows installer (`.exe` or `.msi`) in this bottle and adds it to the recipe, so other players run the same installer.

### Restore point

Shown when Distiller has saved a copy of the bottle from before it moved to a newer Wine: when it was saved, and which Wine builds. **Roll Back…** puts the copy back (anything saved inside the bottle since then is lost) and keeps the game on its old Wine. **Remove** deletes the copy. See [Restore points](Components-and-Updates#restore-points).

### Rebuild

**Rebuild with Current Components…** installs the recipe into a new bottle with the active Wine, graphics layer and winetricks, for when the game doesn't work after moving to newer ones. After a rebuild, this section shows when it happened, with **Keep New Bottle** and **Switch Back**. See [Rebuilding a game's bottle](Components-and-Updates#rebuilding-a-games-bottle).

### Versions

For each of **Wine**, **Graphics layer** and **winetricks**: **Follow updates** (the default; shows the active version) or **Stay on** a version. See [Per-game versions](Components-and-Updates#per-game-versions).

### Wine tools

Wine's own tools, run in this bottle: **Wine Configuration**, **Registry Editor**, **Windows Explorer**, **Task Manager** and **Command Prompt**. Changes made with them stay in this bottle only; put settings other players need into the recipe.

### Bottle

**Show C: Drive in Finder**, **Show Log** (the latest launch log), and **Apply Settings to Bottle Again** (re-applies the recipe's Windows version, registry, graphics layer and winetricks).
