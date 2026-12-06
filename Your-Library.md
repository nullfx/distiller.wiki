# Your library

**My Library** lists every game you've added. Switch between **Icons** and **List** with the view picker in the toolbar. **Add Game** (the **+** in the toolbar) has **Create Recipe…** and **Add from Recipe File…**; to install a shared recipe, use the [[Community|Community-Catalogue]] tab.

## Playing

Each game has one main button:

| Button | When |
| --- | --- |
| **Play** | The game is ready. Double-clicking the game does the same. |
| **Stop** | The game is running. Stops everything running in its bottle (for a game started through Steam or Battle.net, just that game). |
| **Open** | For Steam and Battle.net: starts the launcher. |
| **Get *Wine build*** | The game's Wine build was removed, or it needs one you don't have: downloads and checks it, then the game is ready. |
| **Finish Setup…** | The game isn't ready yet, for example its program to launch hasn't been chosen, or isn't in the bottle (an installer that was cancelled). It opens the [[recipe workshop|Recipe-Workshop]]. |

A game whose files are on a drive that isn't connected shows why it can't start (for example, the drive's name) instead of a Play button; connect the drive and it's ready again.

## Steam and Battle.net

Install Steam or Battle.net like any game, from its recipe. Every game you then install in it (in Distiller or in the launcher's own window) appears under the launcher with its own icon; the arrow beside the launcher shows or hides them. **Play** starts the game through the launcher, starting the launcher first if it isn't running; **Stop** ends just that game; **Uninstall in Steam…** or **Uninstall in Battle.net…** asks the launcher to remove it, and its entry goes once the launcher has. A launcher's games share its bottle, so their Wine, graphics layer and Windows settings are the launcher's. In Steam's settings, **Open in** chooses its library or Big Picture, and **Friends** whether it signs you in to Friends.

A Steam game's recipe installs through the Steam you already have: Distiller asks Steam to install the game, and it appears under Steam, with the recipe's launch options, once Steam has finished.

**Launcher setups (1.3).** A community recipe for a Steam or Battle.net game names the launcher setup it was tested in (its [bottle stage](Concepts#launcher-stages)). Installing it asks the Steam in your library that's set up that way to install the game. If you don't have that setup yet, Distiller offers to **Set Up Steam**: it installs Steam from its installer in a new bottle with that setup; sign in there, and Steam installs the game. You can have several Steams side by side, one per setup, each with its own games. Battle.net can't be asked to install a game, so Distiller tells you to install it in Battle.net, and the recipe's options are applied when it appears.

When a recipe has adjustments for Macs like yours (overlays), the game shows **Tuned for this Mac:** and what was changed, such as a frame-rate cap on Macs with less than 16 GB of memory.

**Before a game's first launch on a newer Wine build**, Distiller saves a restore point and updates the game's bottle; the status bar shows *Saving a restore point…* and *Updating …'s bottle to Wine …*. This can take a minute. See [Restore points](Components-and-Updates#restore-points).

## A game's menu

Right-click (or Control-click) a game:

| Item | What it does |
| --- | --- |
| **Play** | Starts it. |
| **Record Performance…** | Starts the game ready to record its frame rate (below). |
| **Choose Icon…** | Uses an image you choose as the game's icon. |
| **Create Shortcut App…** | Makes a Mac app with the game's icon that starts it without opening Distiller (see [Shortcut apps](#shortcut-apps)). |
| **Use the Program's Icon** | Goes back to the icon read from the game's program. |
| **Edit Recipe…** | Opens the [[recipe workshop|Recipe-Workshop]]: settings, the recipe file, the bottle, versions, restore points and rebuilding. |
| **Submit to Community…** | Shares a recipe you made (needs a GitHub sign-in). See [[Sharing recipes|Sharing-Recipes]]. |
| **Just for Me** | For recipes you made: keeps the recipe to yourself, so the library stops suggesting you share it. |
| **Show Log** | Opens the latest launch log (Wine's output from the last time you played). |
| **Show Bottle in Finder** | Opens the game's bottle folder. |
| **Report How It Ran…** | Opens the report (below). |
| **Remove from Library…** | Removes the game and moves its bottle to the Trash (and, if its bottle was rebuilt and you hadn't decided yet, the old bottle too). Anything the game saved inside its bottle goes with it. |

## Shortcut apps

A shortcut app starts a game the way a Mac app does: from the Dock, Launchpad, Spotlight or the Applications folder, without opening Distiller's window.

**To make one**, right-click the game and choose **Create Shortcut App…**. Distiller suggests *Game*.app in your Applications folder (choose another folder if you like), makes it with the game's icon, and shows it in Finder. Drag it to the Dock to keep it there.

**Opening it** starts the game the same way **Play** does, with the game's recipe and settings and your play time recorded. A Steam or Battle.net game starts through its launcher, starting the launcher first if it isn't running. If the game is already running, opening the shortcut does nothing more.

Good to know:

- **One icon in the Dock.** While the game starts, the shortcut has no Dock icon of its own; the game shows its own icon once its window opens. If you keep the shortcut in the Dock, that's the icon that lights up.
- **macOS's Games app** lists the shortcut with your other games, and the Games menu shows the game while you play.
- **If something stops the game from starting** (a drive that isn't connected, a missing Wine build, a game no longer in your library), the shortcut says why and offers **Open Distiller**.
- **It needs Distiller**, but not open: the shortcut uses the copy of Distiller that made it, or, if that one has moved, Distiller wherever it is now.
- **Making it again** replaces the earlier shortcut for that game (after you change its icon, say). Distiller never replaces an app that isn't one of its shortcuts. To remove a shortcut, move it to the Trash; the game stays in your library.
- The shortcut is signed for your Mac only, so it isn't meant to be copied to another Mac.

From a terminal: `distiller games shortcut <game>` makes `/Applications/<Title>.app` (or in another folder with `--to <folder>`).

## Recording performance

**Record Performance…** starts the game ready to record and opens a small panel with its live frame rate. Set the game's resolution and detail first and get past loading screens, then **Start Recording**, play for two minutes or more, and **Stop**. Distiller times every frame with Apple's Metal performance HUD, kept invisible, and keeps the recording on your Mac: average frame rate, 1% and 0.1% lows, frame times, a histogram and a per-minute timeline. Fill in the game's detail, frame limit, render resolution and upscaling in the panel; they go with the recording.

The HUD sees games drawing with Metal (D3DMetal, DXMT, DXVK). For games drawing with OpenGL through WineD3D (Direct3D 9 and older), Distiller reads Wine's own frame-rate estimate every 1.5 seconds instead; it's approximate and doesn't count as measured in reports. Games started through Steam can't be recorded yet. **Settings ▸ Games ▸ Always start games ready to record performance** lets you start recording any time while playing.

## Reporting how a game ran

After a game's first session longer than two minutes, Distiller asks once whether to share it: **Submit Recipe…** for a recipe you made, or **Report How It Ran…**. **Don't ask after setting up games** stops the question (Settings ▸ Games turns it back on); you can always share from the game's menu.

**Report How It Ran…** asks for your rating (0 to 5 stars: click a star, or **Unplayable** (0) or **Excellent** (5) at either end; clicking the only lit star again also goes back to 0), whether the game crashed or had to be quit, the recorded session to include (the newest by default, or none) and notes, and shows the report's score ([how scores work](Concepts#scores)). Signed in to GitHub, **File Report** files it on the community repository for you, with the measured frame rates; otherwise **Open Report Form** opens a pre-filled form on GitHub (rating and crashes, not measured), and nothing is sent until you submit it. Reports include your Mac's chip, GPU cores, memory and macOS version, the Wine build and graphics layer, and nothing else about you.

**Not Now** closes it.

## Trying other setups

To find the setup a game runs best with, open its settings ▸ **Bottle** ▸ **Setups** and choose **Try Another Setup…**: pick a Wine build (installed, or one Distiller can download) and a graphics layer. Changing only the graphics layer uses the game's own bottle; another Wine gets a copy of it (free on APFS) or, if that Wine can't open the copy, the recipe installed again. Each setup has **Play**, **Record Performance…** and its best recording, beside the game's own. **Use This Setup** makes it the game's (your copy of its recipe changes too); **Switch Back** (Bottle ▸ Rebuild) undoes it until you choose **Keep New Bottle**. **Discard** removes a setup and its bottle.

For a Steam or Battle.net game, the setup is the launcher's: they share one bottle. Distiller says so, names the games a change affects, and asks before using it; using it moves the launcher and all its games.
