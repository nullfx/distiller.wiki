# Key ideas

A few words come up everywhere in Distiller. This page explains them and how they fit together.

## Recipe

A **recipe** is a short YAML file that describes how to install one game and run it well. It says:

- **where the game comes from**: the publisher's official installer (a download link, or the download page when there's no direct link), or files you already have, such as a game folder on your Mac;
- **what it runs on**: the kind of Wine build and the graphics layer;
- **how the Windows side is set up**: the Windows version, runtime components (fonts, .NET Framework, Visual C++ runtimes) installed with winetricks, registry settings and DLL overrides;
- **how it starts**: the program to launch, its arguments and environment variables (tuning options for the graphics layer, for example);
- **adjustments for particular Macs** (**overlays**), such as capping the frame rate on Macs with less than 16 GB of memory.

Recipes are data, not programs: they can't run commands on your Mac, and every path in them stays inside the game's bottle (see [[Safety and privacy|Safety-and-Privacy]]). A game can have several recipes, its configurations (below). Recipes from the community catalogue are ranked by how they ran on Macs like yours.

## Configurations

From Distiller 1.2.4, a game's recipes are its **configurations**: ways to run it. A configuration is the mix of

- the Wine distribution (WineHQ's Wine Staging, CrossOver-based, Sikarugir…) and its version, when the recipe pins one;
- the graphics layer (D3DMetal, DXMT, DXVK, WineD3D) and its version, when pinned;
- the winetricks components it installs;
- optionally, the Macs it's built for (**Built for** in the workshop: memory, chip), for example low textures for 8 GB Macs.

Its **ID** is the game's ID and a short code made from those, such as `guild-wars-2-3f9a1c07`. Distiller makes it (you never type one), so the same setup gets the same ID on every Mac, and the workshop shows it. Using another setup gives the recipe a new ID.

Recipes with the same configuration but other settings (launch options, environment variables, registry) are **variants** of it: `guild-wars-2-3f9a1c07-2`, `-3`… They're published side by side, each with its own reports, and never replace each other. Only a variant's own authors can revise it.

## Launcher stages

From Distiller 1.3, a game that a launcher installs (Steam, Battle.net, or a launcher the game comes with) has recipes that name **stages** instead of a Wine setup of their own, like `uses:` in a GitHub workflow:

- A **bottle stage** is one way of setting a launcher up: its official installer, Wine build, graphics layer and Windows settings, and how it installs and starts its games. Steam with Sikarugir and D3DMetal is one bottle stage; Steam with Wine Staging and DXVK is another. Each is a separate Steam, in a bottle of its own, shared by every game that uses it.
- A **launch stage** is a launcher inside that bottle, such as the Larian Launcher that Steam starts before Baldur's Gate 3. A recipe can **skip** it when the game has arguments for that.

A game's recipe adds only what applies to the game itself: its launch options, environment and its own program. Its configuration is its bottle stage's Wine, graphics and winetricks plus the stages it uses, so the same game under two Steam setups is two configurations. A stage's ID is a short code made from its whole content, so a changed stage is a new one.

## Install log

From 1.3, Distiller keeps a log for every bottle: what it installed from a recipe (and whether everything came from the publisher), what a launcher installed, and any program run in the bottle by hand. It's how Distiller knows a Steam game's setup can be shared without setting it up again ([Games a launcher installs](Sharing-Recipes#games-a-launcher-installs)). Bottles from before 1.3 that were installed from a recipe with a public installer are taken to be from their recipe.

## Bottle

A **bottle** is a Wine prefix: a folder holding a small Windows installation (a `C:` drive, a registry, settings) for **one game**. Each game you add gets its own bottle, so one game's settings and runtimes don't affect another. New bottles are instant copy-on-write clones of a template (APFS clones), so they cost almost no disk space until they change.

A bottle is **not a sandbox**: Windows programs in it run with your permissions and can read and change your files like any app. Install games you trust.

## Components

**Components** are what Distiller runs games with. It downloads them from their publishers (or imports them from your own downloads) and keeps several versions side by side:

| Component | What it is |
| --- | --- |
| **Wine build** | The software that runs Windows programs on macOS. Distiller installs Wine Staging (or Wine Devel) builds for macOS. |
| **Graphics layer** | Translates the game's Direct3D graphics for your Mac: **D3DMetal** (Apple's, Direct3D 10–12 on Metal for 64-bit games, imported from your own Game Porting Toolkit download), **DXMT** (Direct3D 10 and 11 on Metal, 32- and 64-bit), **DXVK for macOS** (Direct3D 10 and 11 on Vulkan through MoltenVK), or **WineD3D** (Wine's own, through OpenGL; the most compatible and usually the slowest). Direct3D 9 and older games always draw with WineD3D, whichever layer the recipe names; for them the Wine build makes the difference (CrossOver-based builds such as Sikarugir's often run them much more smoothly). |
| **winetricks** | The tool that installs Windows runtime components (fonts, .NET Framework, Visual C++ runtimes, DirectX extras) into a bottle. |

Each component has one **active** version, which new games use. A game can follow updates or stay on a version you choose. See [[Components and updates|Components-and-Updates]].

## How a game is installed

1. Distiller reads the recipe and works out the settings for your Mac (the recipe, plus any overlays that match your Mac, plus your own local changes).
2. It makes a new bottle with the active Wine build.
3. It sets the Windows version and registry, adds the graphics layer, and installs each winetricks component.
4. It runs the recipe's install steps: downloading the official installer (checking it), asking you for files it needs, and running the installer.
5. The game appears in **My Library**, ready to play.

## Community catalogue

The **community catalogue** is the shared collection of recipes and reports at [nullfx/distiller-recipes](https://github.com/nullfx/distiller-recipes), shown on the [website](https://nullfx.github.io/distiller/games/) and in the app's **Community** tab. Anyone can browse and install without an account; sharing a recipe or a report uses your GitHub account.

## Community check

Before a recipe is shared, the **community check** proves it works for other players: a fresh bottle, the publisher's official installer, the recipe's settings, and you confirming that the game reached its menu or login screen. See [[Sharing recipes|Sharing-Recipes]].

## Scores

Each report says how a recipe ran on one Mac: the player's rating (0 to 5 stars: how it was to play; 0 from Distiller 1.2.3, and on the web form), whether the game crashed, and, when the player recorded the session with **Record Performance…**, the frame rates Distiller measured, with the Wine build and graphics layer that session ran with. Each report is scored from 0 to 100:

| Part | Points | From |
| --- | --- | --- |
| Performance | 60 | the average frame rate (up to 60) and the 1% lows (up to 45) |
| Smoothness | 20 | the share of frames at 30 FPS or faster |
| Stability | 10 | 10 unless the game crashed |
| Rating | 10 | 2 per star (0 to 5 stars) |

A report that wasn't measured (for example a game drawing with OpenGL, which can't be timed frame by frame yet) is scored from stability and rating only, scaled to 100, and marked *not measured*. A recipe's score is the average of its reports' scores, weighted towards Macs like yours, and shows from its first report.

Which recipe is listed first also counts how many people reported it: the score is pulled toward 50 as if it had three more reports of 50, so one perfect report ranks about 62 while hundreds of reports averaging 80 rank about 80. Recipes built for your kind of Mac come first. The score shown is still the plain average. Each report records which version of its recipe it ran; when a recipe changes, its older reports still count and are marked as from an earlier version.
