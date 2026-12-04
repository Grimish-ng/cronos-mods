# Burning Starter Pistol with versions (Rebuilt)

![image](image.jpg)
![image2](image2.jpg)
![image3](image3.jpg)
![image4 - version chart](image4---version-chart.png)

## Download
- [BurningStarterPistol_101QC_Fire_QuickCharge_1.2_build27089355.zip](https://github.com/Grimish-ng/./releases/download/burning-starter-pistol-v1.2/BurningStarterPistol_101QC_Fire_QuickCharge_1.2_build27089355.zip)
- [BurningStarterPistol_101_Fire_1.2_build27089355.zip](https://github.com/Grimish-ng/./releases/download/burning-starter-pistol-v1.2/BurningStarterPistol_101_Fire_1.2_build27089355.zip)
- [BurningStarterPistol_102_Fire_FreeChargedShot_1.2_build27089355.zip](https://github.com/Grimish-ng/./releases/download/burning-starter-pistol-v1.2/BurningStarterPistol_102_Fire_FreeChargedShot_1.2_build27089355.zip)
- [BurningStarterPistol_103_Fire_FreeChargedShot_QuickCharge_1.2_build27089355.zip](https://github.com/Grimish-ng/./releases/download/burning-starter-pistol-v1.2/BurningStarterPistol_103_Fire_FreeChargedShot_QuickCharge_1.2_build27089355.zip)
- [BurningStarterPistol_104_Fire_FreeChargedShot_QuickCharge_3xRadius_99Pierce_1.2_build27089355.zip](https://github.com/Grimish-ng/./releases/download/burning-starter-pistol-v1.2/BurningStarterPistol_104_Fire_FreeChargedShot_QuickCharge_3xRadius_99Pierce_1.2_build27089355.zip)
- [BurningStarterPistol_105_Fire_FreeChargedShot_QuickCharge_3xRadius_99Pierce_x100Damage_1.2_build27089355.zip](https://github.com/Grimish-ng/./releases/download/burning-starter-pistol-v1.2/BurningStarterPistol_105_Fire_FreeChargedShot_QuickCharge_3xRadius_99Pierce_x100Damage_1.2_build27089355.zip)

Release page: [burning-starter-pistol-v1.2](https://github.com/Grimish-ng/./releases/tag/burning-starter-pistol-v1.2)


**Compatibility rebuild** of [Burning Starter Pistol with versions](https://www.nexusmods.com/cronosthenewdawn/mods/54) by **MMCtoyo** for the **Dec 3, 2026 game update** (Steam build 27089355). **All credit for the mod goes to MMCtoyo.**

The Starter Pistol gets the torch's **burn effect**: it sets enemies and flesh walls on fire. Six versions, each a **separate download**. **Pick ONE.**
**See the version chart in the images** for a side-by-side comparison.

## Which version?

- **101 - Fire**: Fire on every shot. Normal and charged shots use ammo. Normal charge (1.35 s).<br>Folder: *BurningStarterPistol_101_Fire*
- **101QC - Fire + Quick Charge**: Like 101, with a 0.5 s charge. Normal and charged shots still use ammo.<br>Folder: *BurningStarterPistol_101QC_Fire_QuickCharge*
- **102 - Fire + Free Charged Shot**: Like 101, but charged shots don't use ammo. Normal charge.<br>Folder: *BurningStarterPistol_102_Fire_FreeChargedShot*
- **103 - Fire + Free Charged Shot + Quick Charge**: Like 102, with a 0.5 s charge.<br>Folder: *BurningStarterPistol_103_Fire_FreeChargedShot_QuickCharge*
- **104 - 103 + 3x Radius + 99 Pierce**: Like 103, plus 3x shot radius and piercing 10 -> 99.<br>Folder: *BurningStarterPistol_104_Fire_FreeChargedShot_QuickCharge_3xRadius_99Pierce*
- **105 - 104 + x100 Charged Damage**: Like 104, plus charged-shot damage x100.<br>Folder: *BurningStarterPistol_105_Fire_FreeChargedShot_QuickCharge_3xRadius_99Pierce_x100Damage*

**Folder names say what each version does:** Fire = burn on every shot, QuickCharge = 0.5 s charge (normal is 1.35 s), FreeChargedShot = charged shots don't use ammo, 3xRadius_99Pierce = bigger hits that pierce, x100Damage = charged shot damage x100.

## Good to know

- **Fire is on every shot in every version** (see "Why can't only the charged shot burn?" below).
- **Burning enemies stagger**, so they can look frozen while you keep shooting. If that's too easy, use the charged shot sparingly or pick 101 / 101QC.
- **Ammo:** normal shots always use ammo. Charged shots use ammo in 101 and 101QC, and are free in 102-105.
- Perks that change the pistol still add on top.

## Why can't only the charged shot burn?
Think of the pistol as having **one type of bullet** loaded. The charged shot is the **same bullet fired harder**: more damage, same bullet. This mod swaps that bullet for an **incendiary** one, so **every shot, normal or charged, is a fire shot**.
The game has no second slot where the charged shot could hold a different bullet. Adding one would mean rebuilding the weapon's code, which is beyond what a data mod can do. The original mod worked the same way.
If you want fewer burning enemies, use **101** or **101QC**, where every shot costs ammo.

## What's new in 1.2
The Dec 3, 2026 update changed the Starter Pistol's file (the game added new weapon settings). MMCtoyo's edits were re-applied to the new file for every version. Version 105 (which contains every edit) was tested in game; the other versions use the same rebuild and were checked byte for byte.

## What's new in 1.1

- New **101QC**: fire + quick charge, charged shots still use ammo (requested in the comments).
- Folder names now describe each version.
- Each version is its own download, no all-in-one bundle.
- **All six versions tested in game** on the Nov 2026 update.

## What changed from the original
Repacked against the current game build. Versions 101-105 contain exactly MMCtoyo's original edits, re-applied to the new game files. 101QC combines two of MMCtoyo's own edits: 101's file plus 103's charge time (1.35 -> 0.5 s), without 103's free charged shot.

## Compatibility

- **Game build:** Steam build 27089355 (Dec 3, 2026 update). A future patch may break it.
- **Changes only** the Starter Pistol (GravityGunContainer_BP). Works with the rebuilt Infinite Charge Shots / Pyre Ammo / Torch Fuel and Rebalance Your Ammo and Energy. Conflicts with other Starter Pistol mods.
- **Tested on:** Steam, Linux (Proton). Windows uses the same files.
- **Saves:** not a save edit. Safe to add or remove.

## Installation
**Step 0 - Remove old versions.** Delete any other BurningStarterPistol_* folder and any original *Burning1stGun_*_P* files from **Paks** and **Paks\~mods**. Only one version can be installed.

**Step 1 - Open the game's Paks folder.** In Steam, right-click **Cronos: The New Dawn** > **Manage** > **Browse local files**, then open **Cronos > Content > Paks**.

- **Windows:** C:\Program Files (x86)\Steam\steamapps\common\Cronos. The New Dawn\Cronos\Content\Paks
- **Linux (Proton):** ~/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks
- **Linux (Flatpak Steam):** ~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks

**Step 2 - Create a folder named ~mods** inside Paks if it isn't there (exactly **~mods**).

**Step 3 - Unzip your version and copy its folder into ~mods**, for example:

- Paks\~mods\**BurningStarterPistol_101QC_Fire_QuickCharge**\ (keep the .pak, .ucas and .utoc together)

```
P="$HOME/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks"
mkdir -p "$P/~mods" && cp -r BurningStarterPistol_101QC_Fire_QuickCharge "$P/~mods/"
```

**Step 4 - Start the game normally.**

## Switch version / uninstall
Delete the version's folder from **Paks\~mods**, then copy in a different one if you like.

## Credits

- **MMCtoyo**: the original mod, the idea and versions 101-105. Please endorse the [original mod](https://www.nexusmods.com/cronosthenewdawn/mods/54).
- Players in the comments: requested 101QC.
- **trumank**: [retoc](https://github.com/trumank/retoc), used to compare and repack the game files.

Screenshots taken by the uploader in Cronos: The New Dawn.