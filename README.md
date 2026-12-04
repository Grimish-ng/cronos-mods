# Cronos: The New Dawn - Lazarus Mods

Mods for **Cronos: The New Dawn**, built for the **Lazarus Update** (Steam build 27089355, Dec 3, 2026: the patch that launched the Cronos: Lazarus DLC). Tested in the base game on that build. They don't change the DLC's new weapons and haven't been tested inside the Lazarus campaign yet. You don't need the DLC.

| Mod | What it does | Inspired by | Get it |
|---|---|---|---|
| [Lazarus Hellfire Pistol](mods/lazarus-hellfire-pistol/README.md) | Starter Pistol sets enemies on fire. 6 versions, pick one. | [Burning Starter Pistol with versions](https://www.nexusmods.com/cronosthenewdawn/mods/54) by MMCtoyo | [download](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-hellfire-pistol-v1.0) |
| [Lazarus Overcharge](mods/lazarus-overcharge/README.md) | Charged shots cost no extra ammo (Annihilator, Heavy Rifle, Smart Gun, Spread Gun). | [Infinite Charge Shots - No Ammo Loss](https://www.nexusmods.com/cronosthenewdawn/mods/68) by argisht | [download](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-overcharge-v1.0) |
| [Lazarus Bottomless Pyres](mods/lazarus-bottomless-pyres/README.md) | Unlimited Pyre (mine trap) ammo. | [Infinite Pyre Ammo](https://www.nexusmods.com/cronosthenewdawn/mods/72) by MaVeRicK (IMaVeRicK) | [download](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-bottomless-pyres-v1.0) |
| [Lazarus Eternal Flame](mods/lazarus-eternal-flame/README.md) | Unlimited torch (flamethrower) fuel. | [Infinite Torch Fuel](https://www.nexusmods.com/cronosthenewdawn/mods/71) by MaVeRicK (IMaVeRicK) | [download](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-eternal-flame-v1.0) |
| [Lazarus Undying Arsenal](mods/lazarus-undying-arsenal/README.md) | Overcharge + Bottomless Pyres + Eternal Flame in one download. | the three mods above (argisht, MaVeRicK) | [download](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-undying-arsenal-v1.0) |
| [Lazarus Scavenger's Fortune](mods/lazarus-scavengers-fortune/README.md) | Story Mode rebalance: more crafted ammo, 2x Energy, cheaper upgrades. | [Azoriya's rebalance](https://www.nexusmods.com/cronosthenewdawn/mods/31); uses Azoriya's tables with permission | [download](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-scavengers-fortune-v1.0) |

Each mod page says exactly what it uses from the mod that inspired it. Please check out and endorse the originals.

## Which files go together

- **Lazarus Hellfire Pistol: pick only ONE version** (101, 101QC, 102, 103, 104 or 105). They all change the same game file. See the [version chart](mods/lazarus-hellfire-pistol/README.md).
- Everything else can be installed together, and with any one pistol version. No two mods change the same game file.
- **Lazarus Undying Arsenal** is Overcharge + Bottomless Pyres + Eternal Flame in one zip. Use it *or* the three separate zips, not both.

## Install (all mods)

1. Remove older copies (including older names: `BurningStarterPistol_*`, `InfiniteChargeShots_Rebuilt`, `InfinitePyreAmmo_Rebuilt`, `InfiniteTorchFuel_Rebuilt`, `RebalanceYourAmmoAndEnergy`) and the original mods from `Paks` and `Paks\~mods`.
2. Open the game's `Paks` folder. In Steam: right-click Cronos: The New Dawn > Manage > Browse local files, then `Cronos\Content\Paks`.
   - Windows: `C:\Program Files (x86)\Steam\steamapps\common\Cronos. The New Dawn\Cronos\Content\Paks`
   - Linux (Proton): `~/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks`
   - Linux (Flatpak Steam): `~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks`
3. Create a folder named exactly `~mods` inside `Paks` if it isn't there.
4. Unzip each mod and copy its **folder** (the one holding the `.pak`, `.ucas` and `.utoc`) into `~mods`. Keep the three files together.
5. Start the game normally. No loader, DLLs or launch options needed.

Uninstall: delete the mod's folder from `~mods`. None of these edit your saves.

## After a game update

Game updates can break these mods (the usual sign is a crash on load mentioning `AsyncLoading2.cpp` / "Serial size mismatch"). If that happens, remove the mods from `~mods` and check back here for an update.

**Controller tip after the Dec 3, 2026 update:** if B and the bumpers stop working in in-game menus (but work on the title screen), quit the game and move `EnhancedInputUserSettings.sav` and `InputRebinding.sav` out of the game's `Saved/SaveGames/<SteamID>` folder. The game recreates them with defaults on the next launch. This is a game-update issue, not caused by these mods.

## Checksums (SHA-256)

```
670fb60d5a40bdc64a0a0e657f1783b77575b1620988c1ea611e833c012966f6  LazarusHellfirePistol_101QC_Fire_QuickCharge_1.0_build27089355.zip
97ef0b6bd1b31cf94d0996cf29045ce573125eb109f131936f0825410f176013  LazarusHellfirePistol_101_Fire_1.0_build27089355.zip
107168cfdac1aab68235427dced795afc4ad8980f6639ae858d6d00bb276d1c3  LazarusHellfirePistol_102_Fire_FreeChargedShot_1.0_build27089355.zip
8795785dc1cc4c81d86df51757813b0d3e944116fa0b094e702657b905d2dd7a  LazarusHellfirePistol_103_Fire_FreeChargedShot_QuickCharge_1.0_build27089355.zip
72d2bb37aba1d6edb6c9eedd3a5c9e6e7a486ba06248f3e81120f94ae2926674  LazarusHellfirePistol_104_Fire_FreeChargedShot_QuickCharge_3xRadius_99Pierce_1.0_build27089355.zip
6b110f7d1aa81202b3ce53dbf8144658d42ca9e6c3a4d78537fb1b455682931e  LazarusHellfirePistol_105_Fire_FreeChargedShot_QuickCharge_3xRadius_99Pierce_x100Damage_1.0_build27089355.zip
150320d57fca519da5c404e200b4a44be28745b030aa5d91e72771d44378257f  LazarusOvercharge_1.0_build27089355.zip
ef8e0064934650f9ac394b62a954109ff9f9a8af8b5f334bbdaf876ed05cca62  LazarusBottomlessPyres_1.0_build27089355.zip
6df2c972a60dec844b018f208035b7f2070ed76d218e0f6e0756c250cb9db0e9  LazarusEternalFlame_1.0_build27089355.zip
d7dcce83d56b147654d55b65532389c7356708bcb351874c63c1849a0afe3054  LazarusUndyingArsenal_1.0_build27089355.zip
9a14d47de10e9d0511329ff9fa7d58ca5c6ec04d0f38e69826b7f0795f8dad1c  LazarusScavengersFortune_1.0_build27089355.zip
```
