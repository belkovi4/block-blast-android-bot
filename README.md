# Block Blast Android Bot

An unofficial Windows-based bot for Block Blast on Android. It reads the board and available pieces from screenshots, plans moves, and places pieces through ADB.

## Setup on Windows

1. Install [Node.js LTS](https://nodejs.org/en/download). No npm packages are required.
2. On this repository's page, choose **Code → Download ZIP**, then extract it.
3. Download **scrcpy-win64-v5.1.zip** from the [official scrcpy 5.1 release](https://github.com/Genymobile/scrcpy/releases/tag/v5.1). Create a folder named `scrcpy` beside `block_bot.js`, then extract the archive so the layout is exactly:

   ```text
   block_bot.js
   scrcpy/
     scrcpy-win64-v5.1/
       adb.exe
   ```

   The bot uses the ADB bundled in the ZIP. You do not need a separate ADB installation or an open scrcpy window.

4. On your Android device, enable **Developer options → USB debugging**. Connect it with a USB data cable, unlock it, and approve the debugging prompt for your own PC. Connect only one Android device for this bot.
5. Open PowerShell in the folder containing `block_bot.js` and check the connection:

   ```powershell
   .\scrcpy\scrcpy-win64-v5.1\adb.exe devices
   ```

   Your device should be listed as `device`, not `unauthorized`.

## Run

Open the **Classic** game board in Block Blast and leave it in the foreground. The current script expects a **720 × 1600** portrait screenshot and fixed board coordinates. Other resolutions or layouts may not work.

```powershell
node .\block_bot.js inspect
node .\block_bot.js once
node .\block_bot.js run
```

Run these commands separately: `inspect` reads the board and prints a planned move without touching the screen; `once` plays one move; `run` plays continuously. To stop, press **Ctrl+C** in PowerShell.

## License

[MIT](LICENSE). This project is not affiliated with Block Blast or its developers.
