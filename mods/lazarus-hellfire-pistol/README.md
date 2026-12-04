# Lazarus Hellfire Pistol

![image](image.jpg)
![image2](image2.jpg)
![image3 - version chart](image3---version-chart.png)

## Download
- [LazarusHellfirePistol_101QC_Fire_QuickCharge_1.0_build27089355.zip](https://github.com/Grimish-ng/cronos-mods/releases/download/lazarus-hellfire-pistol-v1.0/LazarusHellfirePistol_101QC_Fire_QuickCharge_1.0_build27089355.zip)
- [LazarusHellfirePistol_101_Fire_1.0_build27089355.zip](https://github.com/Grimish-ng/cronos-mods/releases/download/lazarus-hellfire-pistol-v1.0/LazarusHellfirePistol_101_Fire_1.0_build27089355.zip)
- [LazarusHellfirePistol_102_Fire_FreeChargedShot_1.0_build27089355.zip](https://github.com/Grimish-ng/cronos-mods/releases/download/lazarus-hellfire-pistol-v1.0/LazarusHellfirePistol_102_Fire_FreeChargedShot_1.0_build27089355.zip)
- [LazarusHellfirePistol_103_Fire_FreeChargedShot_QuickCharge_1.0_build27089355.zip](https://github.com/Grimish-ng/cronos-mods/releases/download/lazarus-hellfire-pistol-v1.0/LazarusHellfirePistol_103_Fire_FreeChargedShot_QuickCharge_1.0_build27089355.zip)
- [LazarusHellfirePistol_104_Fire_FreeChargedShot_QuickCharge_3xRadius_99Pierce_1.0_build27089355.zip](https://github.com/Grimish-ng/cronos-mods/releases/download/lazarus-hellfire-pistol-v1.0/LazarusHellfirePistol_104_Fire_FreeChargedShot_QuickCharge_3xRadius_99Pierce_1.0_build27089355.zip)
- [LazarusHellfirePistol_105_Fire_FreeChargedShot_QuickCharge_3xRadius_99Pierce_x100Damage_1.0_build27089355.zip](https://github.com/Grimish-ng/cronos-mods/releases/download/lazarus-hellfire-pistol-v1.0/LazarusHellfirePistol_105_Fire_FreeChargedShot_QuickCharge_3xRadius_99Pierce_x100Damage_1.0_build27089355.zip)

Release page: [lazarus-hellfire-pistol-v1.0](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-hellfire-pistol-v1.0)


## Burning Starter Pistol - 6 versions, pick one
**Version 1.0**: a new mod for the Lazarus Update.

Inspired by [Burning Starter Pistol with versions](https://www.nexusmods.com/cronosthenewdawn/mods/54) by **MMCtoyo**. Versions 101-105 use MMCtoyo's same value changes and 101QC combines two of them, all built from scratch on the Lazarus game files.

**Built for the Lazarus Update**: Steam build 27089355, the Dec 3, 2026 patch that launched the **Cronos: Lazarus** DLC. Tested in the base game on that build. It doesn't change the DLC's new weapons and hasn't been tested inside the Lazarus campaign yet. You don't need the DLC to use it.

Your Starter Pistol gets the torch's **burn effect**: it sets enemies and flesh walls on fire. Six versions, each a **separate download**. **Pick ONE.** See the version chart in the images.

## Which version?

- **101 - Fire**: Fire on every shot. Normal and charged shots use ammo. Normal charge (1.35 s).<br>Folder: *LazarusHellfirePistol_101_Fire*
- **101QC - Fire + Quick Charge**: Like 101, with a 0.5 s charge. Normal and charged shots still use ammo.<br>Folder: *LazarusHellfirePistol_101QC_Fire_QuickCharge*
- **102 - Fire + Free Charged Shot**: Like 101, but charged shots don't use ammo. Normal charge.<br>Folder: *LazarusHellfirePistol_102_Fire_FreeChargedShot*
- **103 - Fire + Free Charged Shot + Quick Charge**: Like 102, with a 0.5 s charge.<br>Folder: *LazarusHellfirePistol_103_Fire_FreeChargedShot_QuickCharge*
- **104 - 103 + 3x Radius + 99 Pierce**: Like 103, plus 3x shot radius and piercing 10 -> 99.<br>Folder: *LazarusHellfirePistol_104_Fire_FreeChargedShot_QuickCharge_3xRadius_99Pierce*
- **105 - 104 + x100 Charged Damage**: Like 104, plus charged-shot damage x100.<br>Folder: *LazarusHellfirePistol_105_Fire_FreeChargedShot_QuickCharge_3xRadius_99Pierce_x100Damage*

**Folder names say what each version does:** Fire = burn on every shot, QuickCharge = 0.5 s charge (normal is 1.35 s), FreeChargedShot = charged shots don't use ammo, 3xRadius_99Pierce = bigger hits that pierce, x100Damage = charged shot damage x100.

## Good to know

- **Fire is on every shot in every version.** The charged shot fires the same bullet harder, so it can't carry a different bullet type. A data mod can't add a second one.
- **Burning enemies stagger**, so they can look frozen while you keep shooting. If that's too easy, pick 101 or 101QC.
- **Ammo:** normal shots always use ammo. Charged shots use ammo in 101 and 101QC, and are free in 102-105.
- Perks that change the pistol still add on top.

## Compatibility

- **Changes only** the Starter Pistol (GravityGunContainer_BP). Conflicts with other Starter Pistol mods.
- Lazarus Hellfire Pistol, Lazarus Overcharge, Lazarus Bottomless Pyres, Lazarus Eternal Flame (or Lazarus Undying Arsenal) and Lazarus Scavenger's Fortune all work together: no two change the same game file.
- **Tested on:** Steam, Linux (Proton). Windows uses the same files. Version 105 (which contains every change) was tested in game; the others were checked byte for byte.

## Installation
**Install only ONE version.** They all change the same game file.

**Step 0 - Remove old versions.** Delete any other Starter Pistol mod, including MMCtoyo's original Burning1stGun_*_P files (check both Paks and Paks\~mods). Older versions of these mods were named BurningStarterPistol_*, InfiniteChargeShots_Rebuilt, InfinitePyreAmmo_Rebuilt, InfiniteTorchFuel_Rebuilt and RebalanceYourAmmoAndEnergy. Delete those folders from Paks\~mods before installing: they change the same files.

**Step 1 - Open the game's Paks folder.**
In Steam, right-click **Cronos: The New Dawn** > **Manage** > **Browse local files**, then open **Cronos > Content > Paks**.

- **Windows:** C:\Program Files (x86)\Steam\steamapps\common\Cronos. The New Dawn\Cronos\Content\Paks
- **Linux (Proton):** ~/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks
- **Linux (Flatpak Steam):** ~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks
- **Steam Deck SD card:** /run/media/<card>/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks

**Step 2 - Create a folder named ~mods** inside Paks if it isn't there (exactly **~mods**, tilde, lowercase).

**Step 3 - Copy the mod's folder into ~mods**, keeping its .pak, .ucas and .utoc together:

- Paks\~mods\**LazarusHellfirePistol_101QC_Fire_QuickCharge**\

**Linux terminal shortcut** (run where you unzipped):

```
P="$HOME/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks"
mkdir -p "$P/~mods" && cp -r LazarusHellfirePistol_101QC_Fire_QuickCharge "$P/~mods/"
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

- **MMCtoyo**: original [Burning Starter Pistol with versions](https://www.nexusmods.com/cronosthenewdawn/mods/54), the inspiration and the value changes this mod uses.
- Players in the comments: requested 101QC.

- **trumank**: [retoc](https://github.com/trumank/retoc), used to unpack, compare and repack the game files.

Every Lazarus mod, with checksums, is also on [GitHub](https://github.com/Grimish-ng/cronos-mods).
Screenshots taken by the uploader in Cronos: The New Dawn.