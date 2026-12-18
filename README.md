# Witcher3VR (pre-alpha)

A VR mod for **The Witcher 3: Wild Hunt** (Steam, game version 5.02, the DirectX 12 executable): the game in a headset through OpenXR, with the motion controllers as Geralt's hands.

**This is a pre-alpha.** It is an early test build, published as it is. It has been played on two computers (a desktop and a laptop, NVIDIA cards) with one headset (Meta Quest 3 connected to the PC). Other headsets, other OpenXR runtimes, other video cards and other copies of the game have not been tried. Expect faults.

> **Not every mechanic of the game is done yet. You will most likely not be able to finish the game with this build.** Play it to try VR in The Witcher 3, not for a full playthrough.

The source code is not published yet.

## What it does

- The whole game in stereo in the headset, the head tracked, each eye its own picture.
- The controllers are Geralt's hands: fingers close with the grips, a pointing finger and a thumb follow the controllers' touch sensors.
- The game is played with the controllers as an Xbox pad would play it (sticks, triggers, A/B/X/Y), with VR ways on top: taking small things with a grip, throwing them, the signs' wheel picked by moving the hand, meditation with a clock over the hand, climbing ladders and walls with the hands, crouching and jumping with the right stick.
- Menus on a flat screen in front of you, the controllers pointing at it (scenes and dialogues too, if you choose so in Options > VR).
- A VR page in the game's Options: render resolution, sharpness, DLSS for each eye, smooth or step turning, scenes and dialogues, screen size, world scale, body, hints.

## What you need

- The Witcher 3: Wild Hunt on **Steam**, version **5.02**, started as DirectX 12. The installer refuses any other version and changes nothing then. If the game updates itself after installing, uninstall the mod.
- A PC VR headset with an OpenXR runtime. Tried only: Meta Quest 3 connected to the PC.
- An NVIDIA RTX card with **DLSS**: set Graphics > Anti-aliasing to DLSS and frame generation off. Without DLSS (FXAA, FSR, XeSS) the picture works but things that move smear in the right eye. Only NVIDIA cards have been tried.
- Windows 10 or 11.

## Install

1. Copy your saves somewhere first (`Documents\The Witcher 3\gamesaves`).
2. Download the ZIP from [Releases](../../releases) and unpack it anywhere.
3. Close the game and double-click `Install-Diagnostic.cmd`. It finds the Steam copy of the game by itself.
4. Start the game from Steam with the headset on.

`START-HERE.txt` in the archive has the controls and the notes of every version.

## What the installer changes, and how to undo it

`Uninstall-Diagnostic.cmd` (in the same archive) takes all of this out again. It leaves the mod's log, its own settings file and its screenshots in the game's folder, and the copy of your settings file.

- adds `bin\x64_dx12\dinput8.dll`, the script mod `mods\modW3VR` and the Options > VR page;
- puts its own small starter in place of `REDprelauncher.exe`, so that the game starts without the launcher window (the game's own is kept beside it as `REDprelauncher.original.exe`);
- builds two small bundles in the mod's folder from **your own** game files (the controller pictures in the game's hints, a world overlay); no game file is in the archive;
- once sets a number of the game's graphics settings in `Documents\The Witcher 3\dx12user.settings` (the file as it was is kept beside it; the uninstaller puts back every setting you have not changed since).

Steam's "Verify integrity of game files" also puts the game's own files back.

Windows may warn about the installer (a PowerShell script), and an antivirus may warn about `bin\x64_dx12\dinput8.dll`: the game loads the mod as that file, which is how such mods are made.

## Known faults

- People's bodies can jerk for a moment while your head is held still.
- Not tried together with any other mod.
- Some of the latest changes have not been looked at in a headset yet; the notes at the top of `START-HERE.txt` say which.

## If something is wrong

The mod writes what it did to `bin\x64_dx12\W3VR-Bootstrap.log` in the game's folder. Open an [issue](../../issues) and say what you saw, on what headset and video card. Look through the log before attaching it: it names your Windows folders, your video card and your headset.

## Credits

- **[tig3rmast3r](https://github.com/tig3rmast3r)** — his [Witcher 3 VR mod](https://github.com/tig3rmast3r/witcher3-vr) (0.9.8v2, MIT licence). Each eye drawn with its own asymmetric projection was done after his findings for patch 4.04 and brought to 5.02 here.

## Legal

Not affiliated with, endorsed or supported by CD PROJEKT RED. The Witcher is a trademark of CD PROJEKT S.A. You need your own copy of the game.

No licence has been chosen for this project yet: all rights are reserved by the author; you may download the archive and use it to play. `THIRD-PARTY-NOTICES.txt` in the archive lists what else is inside (the OpenXR loader, a private Python runtime the installer uses) and says exactly what of the game is in it.

## Support

If you enjoy the mod, you can support me on Ko-fi:

Support me on Ko-fi

https://ko-fi.com/castletroy
