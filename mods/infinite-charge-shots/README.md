# Infinite Charge Shots - No Ammo Loss (Rebuilt)

![image](image.jpg)

## Download
- [InfiniteChargeShots_Rebuilt_1.0-rebuild2_build27089355.zip](https://github.com/Grimish-ng/./releases/download/infinite-charge-shots-v1.0-rebuild2/InfiniteChargeShots_Rebuilt_1.0-rebuild2_build27089355.zip)

Release page: [infinite-charge-shots-v1.0-rebuild2](https://github.com/Grimish-ng/./releases/tag/infinite-charge-shots-v1.0-rebuild2)


**Compatibility rebuild** of [Infinite Charge Shots - No Ammo Loss](https://www.nexusmods.com/cronosthenewdawn/mods/68) by **argisht** for the **Dec 3, 2026 game update** (Steam build 27089355).
**All credit for the mod goes to the original author.**

## What it does
Charge and fire freely: **charged shots don't use up extra ammo** on:

- **Annihilator**
- **HeavyRifle**
- **SmartGun**
- **SpreadGun**

The **pistol, torch and mine trap are not touched**, so it works with pistol mods, *Infinite Torch Fuel* and *Infinite Pyre Ammo*.

## Why this rebuild exists
After the **Nov 5, 2026 update**, the original *Infinite Charge Shots* 1.0.0 crashes the game on load (**LowLevelFatalError ... AsyncLoading2.cpp, "Serial size mismatch"**).

- **Stale files:** it shipped about 220 game files, but only **4** contained the edit. The rest were unchanged copies of the Oct 2025 game, and one of them no longer matches the updated game.
- **Hidden conflict:** two of those copies (FlamethrowerContainer_BP and TrapMineContainer_BP) are the exact files **Infinite Torch Fuel** and **Infinite Pyre Ammo** edit. With all three installed, whichever loaded last silently undid the other. This was a packaging accident, not anyone's fault.

**The fix:** each mod now contains **only** the file(s) it really changes, rebuilt on the current game files with the original author's edit. No two share a file, so install any combination.

## What's new in 1.0-rebuild2
The Dec 3, 2026 update changed all four weapon files (the game added new weapon settings). argisht's one-byte change was re-applied to each new file; nothing else differs from the current game. Tested in game.

## What changed in this version
Rebuilt from the current game's 4 weapon blueprints, each with argisht's original one-value change. The ~216 stale bundled files are gone. That fixes the crash and the conflict with MaVeRicK's mods.

## Compatibility

- **Version:** 1.0-rebuild2
- **Game build:** Steam build 27089355 (Dec 3, 2026 update). A future patch may break it again.
- **Tested on:** Steam version, Linux (Proton). Windows uses the same files.
- **GOG:** should work if it's on the same game update (not tested).
- **Saves:** not a save edit. Safe to add or remove at any time.

## Installation
**Step 0 - Remove old versions first.** Delete or move any original copies (*i-ammo*, *Infinite Pyre Ammo*, *Infinite Torch Fuel*, or loose i_ammo_P / InfinitePyreAmmo_P / InfiniteTorchFuel_P files) from both **Paks** and **Paks\~mods**. Two copies of the same mod means the old one may win, and the old i-ammo crashes the game.

**Step 1 - Open the game's Paks folder.**
Easiest on any system: in Steam, right-click **Cronos: The New Dawn** > **Manage** > **Browse local files**, then open **Cronos > Content > Paks**.

- **Windows:** C:\Program Files (x86)\Steam\steamapps\common\Cronos. The New Dawn\Cronos\Content\Paks
- **Linux (Proton):** ~/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks
- **Linux (Flatpak Steam):** ~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks
- **Steam Deck SD card:** /run/media/<card>/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks

**Step 2 - Create a folder named ~mods** inside Paks if it isn't there. The name must be exactly **~mods** (tilde, lowercase).

**Step 3 - Copy the mod folder into ~mods.** You should end up with:

- Paks\~mods\**InfiniteChargeShots_Rebuilt**\ (keep its .pak, .ucas and .utoc together)

**Linux terminal shortcut** (run where you unzipped):

```
P="$HOME/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks"
mkdir -p "$P/~mods" && cp -r InfiniteChargeShots_Rebuilt "$P/~mods/"
```

**Step 4 - Start the game normally.** You don't need launch options, a loader or any DLLs.

## Uninstall
Delete the mod's folder from **Paks\~mods**. Saves are untouched.

## Troubleshooting

- **Crash on load (AsyncLoading2.cpp / Serial size mismatch):** an **old copy** of one of these mods, or another outdated weapon mod, is still installed. Remove it.
- **Mod does nothing:** the 3 files must be in a folder **inside ~mods**, and the folder must be named exactly ~mods.
- **Broke after a new game patch:** remove the mod and check for an update. Paks are tied to the game build.
- **Steam "Verify integrity of game files":** safe to run. It does not delete ~mods.

## Credits
**argisht** made the original mod and the edit (argisht's page also thanks **MaVeRicK** for help). Please endorse the [original mod](https://www.nexusmods.com/cronosthenewdawn/mods/68).
Screenshots taken by the uploader in Cronos: The New Dawn.