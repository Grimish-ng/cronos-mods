# Lazarus Overcharge

![image](image.jpg)
![image2](image2.jpg)

## Download
- [LazarusOvercharge_1.0_build27089355.zip](https://github.com/Grimish-ng/cronos-mods/releases/download/lazarus-overcharge-v1.0/LazarusOvercharge_1.0_build27089355.zip)

Release page: [lazarus-overcharge-v1.0](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-overcharge-v1.0)


## Infinite Charge Shots - no ammo loss on charged shots
**Version 1.0**: a new mod for the Lazarus Update.

Inspired by [Infinite Charge Shots - No Ammo Loss](https://www.nexusmods.com/cronosthenewdawn/mods/68) by **argisht**. Uses the same one-value change on each of the four weapons, built from scratch on the Lazarus game files.

**Built for the Lazarus Update**: Steam build 27089355, the Dec 3, 2026 patch that launched the **Cronos: Lazarus** DLC. Tested in the base game on that build. It doesn't change the DLC's new weapons and hasn't been tested inside the Lazarus campaign yet. You don't need the DLC to use it.

## What it does
Charge and fire freely: **charged shots don't use up extra ammo** on:

- **Annihilator**
- **Heavy Rifle**
- **Smart Gun**
- **Spread Gun**

The Starter Pistol, torch and mine trap are not touched.

## Clean build
The pak contains only the Annihilator, Heavy Rifle, Smart Gun and Spread Gun containers. No bundled copies of other game files, so it can't undo another mod's changes.

## Compatibility

- Lazarus Hellfire Pistol, Lazarus Overcharge, Lazarus Bottomless Pyres, Lazarus Eternal Flame (or Lazarus Undying Arsenal) and Lazarus Scavenger's Fortune all work together: no two change the same game file.
- **Tested on:** Steam, Linux (Proton). Windows uses the same files.
- **GOG:** should work on the same game update (not tested).

## Installation
**Step 0 - Remove old versions.** Delete argisht's original Infinite Charge Shots (folders or files named i-ammo / i_ammo_P) from Paks and Paks\~mods. Older versions of these mods were named BurningStarterPistol_*, InfiniteChargeShots_Rebuilt, InfinitePyreAmmo_Rebuilt, InfiniteTorchFuel_Rebuilt and RebalanceYourAmmoAndEnergy. Delete those folders from Paks\~mods before installing: they change the same files.

**Step 1 - Open the game's Paks folder.**
In Steam, right-click **Cronos: The New Dawn** > **Manage** > **Browse local files**, then open **Cronos > Content > Paks**.

- **Windows:** C:\Program Files (x86)\Steam\steamapps\common\Cronos. The New Dawn\Cronos\Content\Paks
- **Linux (Proton):** ~/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks
- **Linux (Flatpak Steam):** ~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks
- **Steam Deck SD card:** /run/media/<card>/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks

**Step 2 - Create a folder named ~mods** inside Paks if it isn't there (exactly **~mods**, tilde, lowercase).

**Step 3 - Copy the mod's folder into ~mods**, keeping its .pak, .ucas and .utoc together:

- Paks\~mods\**LazarusOvercharge**\

**Linux terminal shortcut** (run where you unzipped):

```
P="$HOME/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks"
mkdir -p "$P/~mods" && cp -r LazarusOvercharge "$P/~mods/"
```

**Step 4 - Start the game normally.** No launch options, loaders or DLLs needed.

## Uninstall
Delete the mod's folder from **Paks\~mods**. Not a save edit: safe to add or remove at any time.

## Troubleshooting

- **Crash on load (AsyncLoading2.cpp / "Serial size mismatch"):** an old copy of this or another outdated mod is still installed. Remove it.
- **Mod does nothing:** the 3 files must be in a folder **inside ~mods**, named exactly ~mods.
- **Broke after a new game patch:** remove the mod and check for an update. Paks are tied to the game build.
- **Steam "Verify integrity of game files":** safe to run. It does not delete ~mods.

## Credits

- **argisht**: original [Infinite Charge Shots - No Ammo Loss](https://www.nexusmods.com/cronosthenewdawn/mods/68), the inspiration and the value change this mod uses. argisht's page also thanks MaVeRicK for help with it.

- **trumank**: [retoc](https://github.com/trumank/retoc), used to unpack, compare and repack the game files.

Every Lazarus mod, with checksums, is also on [GitHub](https://github.com/Grimish-ng/cronos-mods).
Screenshots taken by the uploader in Cronos: The New Dawn.