# Rob Run Helper

A small companion app for the game Rob Run on Windows. It sits in the system tray while you play, and it only looks: it reads the screen and the game's own log file, and never touches the game.

This is a beta made by a player, not by the game's developers.

## Collection highlights

Open your bag or a container and every item that belongs to a collection set gets a thin box in its rarity colour.

![Collection items boxed in the inventory](images/highlights.png)

Pick which rarities to box, and how the box looks.

<img src="images/rarity-filters.png" alt="Rarity filters" width="340">

## Timers that start themselves

Harvest a grow room, load the reactor or freezer, use a Cargo Workbench or collect settlement tax, and the timer starts on its own. Timers sit under the minimap and you get a notification when one is ready.

<img src="images/timers-in-game.png" alt="Timers under the minimap" width="420">

![Timers page](images/timers.png)

## Calculators

**Grow room.** Lay out your tables, bushes and upgrades to see grow time and earnings.

![Grow room page](images/grow-room.png)

**Chem Lab.** Reactor and freezer tiers, reagents and add-ons, with what a batch makes and how long it takes.

![Chem Lab page](images/chem-lab.png)

**Jail time.** What you would get if caught.

![Jail time page](images/jail-time.png)

## Settings

Timers on screen, notifications and auto-update each have a switch. Tabs can be dragged into the order you like.

![Settings page](images/settings.png)

## Install

1. Open the [latest release](https://github.com/michaelt604/rob-run-helper-releases/releases/latest).
2. Download the file that ends in `-setup.exe` and run it.
3. Windows may show "Windows protected your PC" because the installer is not signed yet. Choose **More info**, then **Run anyway**.
4. The app starts in the tray (the small icons next to the clock). Click its icon to open the window.

Run the game in windowed or borderless mode. Boxes cannot be drawn over exclusive fullscreen.

## Updates

The app checks for a new version when it starts and installs it for you.

## Something wrong?

Open an [issue](https://github.com/michaelt604/rob-run-helper-releases/issues) and say what you saw. A screenshot helps. The app also keeps a small log at `%APPDATA%\com.michaelt604.robrunhelper\helper.log` that you can attach.
