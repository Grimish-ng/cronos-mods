# Lazarus Scavenger's Fortune

![image](image.jpg)
![image2](image2.jpg)

## Download
- [LazarusScavengersFortune_1.1_build27089355.zip](https://github.com/Grimish-ng/cronos-mods/releases/download/lazarus-scavengers-fortune-v1.1/LazarusScavengersFortune_1.1_build27089355.zip)

Release page: [lazarus-scavengers-fortune-v1.1](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-scavengers-fortune-v1.1)


## Rebalance Your Ammo and Energy - more ammo, 2x Energy, cheaper upgrades
**Version 1.1**: now covers the Cronos: Lazarus DLC too (one package for both campaigns).

Inspired by [Azoriya's rebalance](https://www.nexusmods.com/cronosthenewdawn/mods/31). Uses **Azoriya**'s upgrade, item, heal and fabrication tables, **with permission**, plus new changes: handgun and shotgun crafting outputs (requested by greyderHan) and doubled Story Mode Energy.

**Built for Steam build 27089355** (Dec 3, 2026). **Version 1.1 covers the base game AND the Cronos: Lazarus DLC in one package.** Without the DLC it works exactly like 1.0. Tested in game in the base campaign; the Lazarus part was checked against the game files.

A Story Mode rebalance: crafting gives more useful ammo, **Energy drops are doubled**, and upgrades are cheaper.

## What it changes
**Crafting (Fabrication Table)**

- Handgun ammo:      1 chem          = 10 ammo   (vanilla 3 chem = 5)
- Shotgun ammo:      1 chem + 1 metal = 10 ammo  (vanilla 2 chem + 3 metal = 2)
- Machine gun ammo:  1 chem + 1 metal = 20 ammo
- Arbalest ammo:     1 chem + 1 metal = 1
- Flamethrower fuel: 1 metal = 1     Mine: 1 metal = 1
- Weak heal: 1 chem = 1   Medium heal: 3 chem = 2   Strong heal: 3 chem + 2 metal = 2
- Note: values may misbehave with the "Lower Cost For Fabrication" soul perk.

**Energy (Story Mode Loot Tables)**

- Every Energy drop doubled: enemies, Fear nests, supply boxes, breakable crates.
- Example: supply box 240-400 -> 480-800, Terror 2000-6500 -> 4000-13000.
- Energy placed directly in levels is not part of the loot tables and is unchanged.

**Energy (Cronos: Lazarus Loot Tables, new in 1.1)**

- Every Energy drop doubled in the DLC's loot tables (crates and enemies).
- Example: Jaw 100 -> 200, crates 100-300 -> 200-600.
- Lazarus has one set of loot tables, so there Energy is doubled on every difficulty.

**Upgrades (Weapon And Suit Upgrade Tables)**

- Handgun, second handgun, machine gun x2, shotgun x2: upgrade cost halved.
- Mine trap and suit: every upgrade costs 1 core.
- Flamethrower: 1 charge at level 1, 2 at level 2; fabrication/duration upgrades 1 core.
- Fixes to displayed upgrade values; handgun damage/clip shown at their real values.

**Items**

- Handgun ammo stack 50, shotgun 30, machine gun 60 (both variants of each).
- Heal items stack 6. Core stack 4. Valuables stack 2 each.
- Heals: weak 40 HP / 48%, medium 75 / 76%, strong 200 / 100%.

## Compatibility

- **Energy** changes apply to Story Mode difficulty. Crafting, upgrade and item changes are shared tables and apply on every difficulty.
- Lazarus Hellfire Pistol, Lazarus Overcharge, Lazarus Bottomless Pyres, Lazarus Eternal Flame (or Lazarus Undying Arsenal), Lazarus Scavenger's Fortune, Lazarus Pyroclasm Gladius and the Lazarus Quickening mods (Phantom Step, Riftwalker, Hunter's Sigil) all work together: no two change the same game file.
- **Conflicts with** other mods that change crafting, item, upgrade or Story Mode loot tables, including Azoriya's own files. Use one or the other.

## Installation
**Step 0 - Remove old versions.** Delete Azoriya's StoryDiff_P (or similar) files and any other mod that changes crafting, item, upgrade or Story Mode loot tables, from Paks and Paks\~mods. Older versions of these mods were named BurningStarterPistol_*, InfiniteChargeShots_Rebuilt, InfinitePyreAmmo_Rebuilt, InfiniteTorchFuel_Rebuilt and RebalanceYourAmmoAndEnergy. Delete those folders from Paks\~mods before installing: they change the same files.

**Step 1 - Open the game's Paks folder.**
In Steam, right-click **Cronos: The New Dawn** > **Manage** > **Browse local files**, then open **Cronos > Content > Paks**.

- **Windows:** C:\Program Files (x86)\Steam\steamapps\common\Cronos. The New Dawn\Cronos\Content\Paks
- **Linux (Proton):** ~/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks
- **Linux (Flatpak Steam):** ~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks
- **Steam Deck SD card:** /run/media/<card>/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks

**Step 2 - Create a folder named ~mods** inside Paks if it isn't there (exactly **~mods**, tilde, lowercase).

**Step 3 - Copy the mod's folder into ~mods**, keeping its .pak, .ucas and .utoc together:

- Paks\~mods\**LazarusScavengersFortune**\

**Linux terminal shortcut** (run where you unzipped):

```
P="$HOME/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks"
mkdir -p "$P/~mods" && cp -r LazarusScavengersFortune "$P/~mods/"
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

- **Azoriya**: upgrade, item, heal and fabrication tables, used with permission. [Azoriya's page](https://www.nexusmods.com/cronosthenewdawn/mods/31).
- **greyderHan**: requested the handgun/shotgun crafting and Energy changes.

- **trumank**: [retoc](https://github.com/trumank/retoc), used to unpack, compare and repack the game files.

Every Lazarus mod, with checksums, is also on [GitHub](https://github.com/Grimish-ng/cronos-mods).
Screenshots taken by the uploader in Cronos: The New Dawn.