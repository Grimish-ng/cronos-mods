# Lazarus Undying Arsenal

![image](image.jpg)
![image2](image2.jpg)

## Download
- [LazarusUndyingArsenal_1.1_build27089355.zip](https://github.com/Grimish-ng/cronos-mods/releases/download/lazarus-undying-arsenal-v1.1/LazarusUndyingArsenal_1.1_build27089355.zip)

Release page: [lazarus-undying-arsenal-v1.1](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-undying-arsenal-v1.1)


## Infinite Ammo Pack - Overcharge + Bottomless Pyres + Eternal Flame in one download
**Version 1.1**: now covers the Cronos: Lazarus DLC too (one package for both campaigns).

Inspired by [Infinite Charge Shots](https://www.nexusmods.com/cronosthenewdawn/mods/68) by **argisht**, and [Infinite Pyre Ammo](https://www.nexusmods.com/cronosthenewdawn/mods/72) and [Infinite Torch Fuel](https://www.nexusmods.com/cronosthenewdawn/mods/71) by **MaVeRicK (IMaVeRicK)**. Uses the same value changes, built from scratch on the Lazarus game files.

**Built for Steam build 27089355** (Dec 3, 2026). **Version 1.1 covers the base game AND the Cronos: Lazarus DLC in one package.** Without the DLC it works exactly like 1.0. Tested in game in the base campaign; the Lazarus part was checked against the game files.

## What's inside

- **Lazarus Overcharge**: charged shots cost no extra ammo on the Annihilator, Heavy Rifle, Smart Gun and Spread Gun (**1.1:** and the Lazarus Anvil).
- **Lazarus Bottomless Pyres**: unlimited Pyre (mine trap) ammo.
- **Lazarus Eternal Flame**: unlimited torch (flamethrower) fuel (**1.1:** and the Lazarus flamethrower).

Use this pack **or** the three separate mods, not both. Each folder is its own pak, so you can skip any you don't want.

## Clean build
Each pak contains only the file(s) it changes. No bundled copies of other game files, so the three never undo each other.

## Compatibility

- Works with Lazarus Hellfire Pistol, Lazarus Scavenger's Fortune, Lazarus Pyroclasm Gladius and the Lazarus Quickening mods (Phantom Step, Riftwalker, Hunter's Sigil): no shared files.
- **Tested on:** Steam, Linux (Proton), all three together. Windows uses the same files.

## Installation
**Step 0 - Remove old versions.** Delete the original Infinite Charge Shots, Infinite Pyre Ammo and Infinite Torch Fuel files, and any separate Lazarus Overcharge / Bottomless Pyres / Eternal Flame folders (this pack replaces them). Older versions of these mods were named BurningStarterPistol_*, InfiniteChargeShots_Rebuilt, InfinitePyreAmmo_Rebuilt, InfiniteTorchFuel_Rebuilt and RebalanceYourAmmoAndEnergy. Delete those folders from Paks\~mods before installing: they change the same files.

**Step 1 - Open the game's Paks folder.**
In Steam, right-click **Cronos: The New Dawn** > **Manage** > **Browse local files**, then open **Cronos > Content > Paks**.

- **Windows:** C:\Program Files (x86)\Steam\steamapps\common\Cronos. The New Dawn\Cronos\Content\Paks
- **Linux (Proton):** ~/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks
- **Linux (Flatpak Steam):** ~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks
- **Steam Deck SD card:** /run/media/<card>/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks

**Step 2 - Create a folder named ~mods** inside Paks if it isn't there (exactly **~mods**, tilde, lowercase).

**Step 3 - Copy the mod's folder into ~mods**, keeping its .pak, .ucas and .utoc together:

- Paks\~mods\**LazarusOvercharge**\
- Paks\~mods\**LazarusBottomlessPyres**\
- Paks\~mods\**LazarusEternalFlame**\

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

- **argisht**: original [Infinite Charge Shots - No Ammo Loss](https://www.nexusmods.com/cronosthenewdawn/mods/68) (argisht's page also thanks MaVeRicK for help).
- **MaVeRicK (IMaVeRicK)**: original [Infinite Pyre Ammo](https://www.nexusmods.com/cronosthenewdawn/mods/72) and [Infinite Torch Fuel](https://www.nexusmods.com/cronosthenewdawn/mods/71).
- Each is the inspiration for, and supplies the value change used by, its part of this pack.

- **trumank**: [retoc](https://github.com/trumank/retoc), used to unpack, compare and repack the game files.

Every Lazarus mod, with checksums, is also on [GitHub](https://github.com/Grimish-ng/cronos-mods).
Screenshots taken by the uploader in Cronos: The New Dawn.