# Rob Run Helper

A small companion app for the game Rob Run on Windows. It sits in the system tray while you play.

- **Collection highlights.** When your inventory or a container is open, items that belong to a collection set get a thin box in their rarity colour.
- **Timers.** Grow room, reactor, freezer and workbench timers start on their own and show as small pills on screen.
- **It only looks.** The app reads the screen and the game's own log file. It never touches the game.

This is a beta made by a player, not by the game's developers.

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