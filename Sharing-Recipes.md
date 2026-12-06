# Sharing recipes

A recipe you made can go into the community catalogue, so other players get a working setup. Sharing has three parts: a **community check** that proves the recipe works for someone else, the **Submit** window, which sends it as a pull request to [nullfx/distiller-recipes](https://github.com/nullfx/distiller-recipes), and optional **reports**.

## Rules for shared recipes

- **The game comes from its publisher.** A shared recipe installs the game from the publisher's official, public installer (a download link, or the download page) and downloads nothing else of the game. Recipes that use your own copy of a game (a folder or file you chose) have those steps swapped for the official installer when shared.
- **Only checked recipes are shared.** Distiller submits a recipe only after a community check passed for its current content.
- **Shared recipes are MIT-licensed.** Screenshots and icons stay their publisher's, and are only used to identify the game.

## The Submit window

**Submit to Community…** (in the workshop, or the game's menu) opens a checklist. Each step is marked **done**, **needed**, **out of date** (it was done, but the recipe changed since) or **optional**, and **Submit** is enabled once nothing is needed or out of date:

| Step | What it checks |
| --- | --- |
| **Details** | The game's catalogue entry, for the first recipe of a game: **Publisher**, **Developer**, **Release year**, **Website**, genres and a description. |
| **Installer** | The official installer link or page, and **This recipe only downloads the publisher's official installer**. For installers that change with updates, which publisher's signature it's **Verified by**. A recipe can carry both the installer's checksum and its publisher's signer: either passing is enough, so a new version of the installer still installs. A signature with a valid timestamp stays valid after the publisher's certificate expires, as long as it was signed while the certificate was valid. |
| **Community Check** | A passing check for the recipe as it is now (below): **Run Community Check…**, or **Run Again…** after changes. For a Steam or Battle.net game, **Use Install Log** when the log vouches for it ([below](#games-a-launcher-installs)). |
| **Pictures** | Every screenshot you've captured, to choose from: the **Cover** and two more (click a capture to share it or not, double-click to see it larger, right-click for **Make Cover** and **Remove**). **Play and Capture…** starts the game, or attaches to it when it's running, to capture more. The game's icon: **Choose Icon…** takes an image or another program's icon if the one read from the game isn't right, and **Use the Library's Icon** takes the one it has in your library. |
| **Report** | Optional: **Include a report of how it ran on this Mac**: your rating (0 to 5 stars), whether it crashed, a recorded session (measured frame rates, from **Record Performance…**) and notes. |
| **Review & Submit** | Everything that will be sent, and **Where it goes**: your GitHub account, the repository and the pull request. **Submit Recipe** (or **Submit Update** for a recipe already submitted). |

## The community check

The check proves the recipe installs and runs from a clean start, as it would for another player:

1. Distiller makes a fresh test bottle, downloads the official installer (recording its checksum, or reading its publisher's signature), applies the recipe's settings, and starts the installer. Follow its steps.
2. A small **panel** floats above everything from then on. Some installers finish; others start a launcher or the game. Either way, choose **The game's program** from what's running in the test bottle, or start one that's installed.
3. Play until the game reaches its **login screen or menu**. Press **⌃⌥⌘S** (or click **Capture**) whenever it shows something worth sharing, during the install too. If the game keeps ⌃⌥⌘S for itself, click **Capture in 5 s** and switch back to the game (while it counts down the button is **Cancel**), or run `distiller capture` in Terminal. Screenshots the game saves with its own key are collected as well, and unless you turn it off the panel captures the game's window every 45 seconds, used only if you capture none yourself. Capturing needs **Screen Recording** permission for Distiller: **Open Privacy Settings** takes you there (System Settings ▸ Privacy & Security ▸ Screen & System Audio Recording).

   Playing full screen on one display? **Overlay** shrinks the panel to a small capture button that stays above the game. Drag it by its handle; hover over it (or click the arrow) for more: **5 s**, the latest capture, the count, **pin** to keep it open, and the full panel again. While it counts down, the capture button shows a stop square: click it to cancel. Clicking the overlay doesn't take the game out of focus, and it never appears in screenshots. While a capture panel is open, Distiller's Dock icon steps aside so the panels can show over full-screen games.
4. Choose **It Works** or **It Doesn't Work** (or **Cancel**). Everything in the test bottle is stopped and the bottle is removed.

The program you chose becomes the recipe's program to launch, and the game's icon is read from it.

If a check is interrupted (for example, Distiller quit during it), the next launch offers to remove the leftover test bottle.

## Games a launcher installs

A Steam or Battle.net game is shared as a recipe that names its launcher's setup ([launcher stages](Concepts#launcher-stages)), and the setup goes in the same pull request when the catalogue doesn't have it yet; the maintainer reviews every new launcher setup, since many games will use it.

Its community check can pass from the [install log](Concepts#install-log): when Distiller set the launcher up from its installer, the launcher installed the game, nothing else ran in that bottle, and you've played the game, **Use Install Log** passes it at once. The Community Check step shows what the log vouches for: the launcher, the game, and when you last played.

Otherwise (a Steam folder copied from a Windows PC, or programs run in the bottle by hand), **Run Community Check…** checks it in a new bottle: Distiller sets the launcher up from its installer alone and asks it to install the game; sign in, let it download, start the game, capture screenshots and say whether it works, in the same panel as any check. Large games take a while to download.

## Signing in to GitHub

Submitting uses your GitHub account; browsing and installing never need one.

1. **Sign In with GitHub** (in the toolbar, the Submit window, or **Settings ▸ GitHub**).
2. Distiller shows a one-time code: **Copy Code and Open GitHub**, paste it on GitHub's page and approve Distiller.
3. Distiller shows *Signed in to GitHub as …*.

Distiller asks only for access to public repositories (`public_repo`), and keeps the sign-in token in your keychain. **Sign Out** removes it.

## What happens when you submit

Distiller forks distiller-recipes to your account (maintainers get a branch in the repository itself), commits the recipe, the game's catalogue entry if it's the game's first recipe, your chosen screenshots and the game's icon, and the report if you included one, then opens a **pull request**. Before you submit, the window says where the recipe goes among the game's published ones (Distiller 1.2.4 and later):

- **A new configuration**: nobody has shared this setup yet.
- **A variant** (`…-2`, `…-3`): the same configuration is published with other settings, so yours is added beside it. Neither replaces the other.
- **A revision**: it's your own published variant (you're one of its authors), so this updates it.
- **Already published**: the same settings are in the catalogue already. Nothing is sent; use **Report How It Ran…** to add how it ran on your Mac.

A maintainer reviews it; once merged, the recipe appears on the website and in everyone's Community tab. Submitting again while the pull request is open updates it.

## Reports

A report says how a recipe ran on your Mac: your rating (0 to 5 stars), whether the game crashed, notes, and, if you recorded the session, its measured frame rates. It's scored from 0 to 100 (see [scores](Concepts#scores)). Use **Report How It Ran…** on any game, including ones installed from the catalogue (see [Your library](Your-Library#reporting-how-a-game-ran)); signed in to GitHub, Distiller files it on the community repository for you, and a maintainer adds it to the catalogue (they add the **report** label to the issue, which turns it into a pull request). A report is about the published recipe your game runs, and which version of it. If your setup isn't in the catalogue as it is (it's new, or you changed its settings), Distiller asks you to **Submit Recipe…** instead, which can include the report. Reports include your Mac's chip, GPU cores, memory and macOS version, and nothing else about you.

## Reviewing contributions

Collaborators on distiller-recipes see **Review Pull Requests** in the Community tab: open pull requests that add Wine versions (the repository's update workflow opens these daily), sources or recipes. Each shows what it changes, with anything unusual pointed out (a new publisher, another download, a changed checksum). **Check** downloads a new version, matches its checksum, checks its libraries and makes a bottle with it; **Install for Testing…** installs a recipe from the pull request, and **Play** starts it. It all happens in a workspace apart from your games, removed with **Done Reviewing** (or **Remove** once the pull request is merged or closed). **Approve** or **Request Changes** posts your review on GitHub with what you tested (on your own pull requests, **Comment**, since GitHub doesn't let you approve your own); merging stays on GitHub. From a terminal: `distiller review list|show|test|install|launch|approve|request-changes|done`.

## On the command line

```sh
distiller github login
distiller recipe community-check <game>
distiller recipe submit <game> --stars 4 --confirm
distiller community report <game> --stars 4
```

See [Command-line reference](Command-Line-Reference#distiller-recipe-submit).
