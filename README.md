# Cronos: The New Dawn - Lazarus Mods

Mods for **Cronos: The New Dawn**, built for the **Lazarus Update** (Steam build 27089355, Dec 3, 2026: the patch that launched the Cronos: Lazarus DLC).

## Base game (and the Lazarus DLC)

These work without the DLC. Versions 1.1 also cover the matching Lazarus weapons and drops when you own it (one package for both campaigns).

| Mod | Version | What it does | Inspired by | Get it |
|---|---|---|---|---|
| [Lazarus Hellfire Pistol](mods/lazarus-hellfire-pistol/README.md) | 1.1 | Starter Pistol sets enemies on fire. 6 versions, pick one. | [Burning Starter Pistol with versions](https://www.nexusmods.com/cronosthenewdawn/mods/54) by MMCtoyo | [download](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-hellfire-pistol-v1.1) |
| [Lazarus Overcharge](mods/lazarus-overcharge/README.md) | 1.1 | Charged shots cost no extra ammo (Annihilator, Heavy Rifle, Smart Gun, Spread Gun). | [Infinite Charge Shots - No Ammo Loss](https://www.nexusmods.com/cronosthenewdawn/mods/68) by argisht | [download](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-overcharge-v1.1) |
| [Lazarus Bottomless Pyres](mods/lazarus-bottomless-pyres/README.md) | 1.0 | Unlimited Pyre (mine trap) ammo. | [Infinite Pyre Ammo](https://www.nexusmods.com/cronosthenewdawn/mods/72) by MaVeRicK (IMaVeRicK) | [download](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-bottomless-pyres-v1.0) |
| [Lazarus Eternal Flame](mods/lazarus-eternal-flame/README.md) | 1.1 | Unlimited torch (flamethrower) fuel. | [Infinite Torch Fuel](https://www.nexusmods.com/cronosthenewdawn/mods/71) by MaVeRicK (IMaVeRicK) | [download](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-eternal-flame-v1.1) |
| [Lazarus Undying Arsenal](mods/lazarus-undying-arsenal/README.md) | 1.1 | Overcharge + Bottomless Pyres + Eternal Flame in one download. | the three mods above (argisht, MaVeRicK) | [download](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-undying-arsenal-v1.1) |
| [Lazarus Scavenger's Fortune](mods/lazarus-scavengers-fortune/README.md) | 1.1 | Story Mode rebalance: more crafted ammo, 2x Energy, cheaper upgrades. | [Azoriya's rebalance](https://www.nexusmods.com/cronosthenewdawn/mods/31); uses Azoriya's tables with permission | [download](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-scavengers-fortune-v1.1) |

Each mod page says exactly what it uses from the mod that inspired it. Please check out and endorse the originals.

## Cronos: Lazarus DLC

These need the **Cronos: Lazarus** DLC to do anything (without it they load and do nothing).

| Mod | Version | What it does | Get it |
|---|---|---|---|
| [Lazarus Pyroclasm Gladius](mods/lazarus-pyroclasm-gladius/README.md) | 1.0 | The Gladius sets enemies on fire. 4 versions, pick one. | [download](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-pyroclasm-gladius-v1.0) |
| [Lazarus Quickening](mods/lazarus-quickening/README.md) | 1.0 | Phantom Step + Riftwalker + Hunter's Sigil in one download. | [download](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-quickening-v1.0) |
| [Lazarus Phantom Step](mods/lazarus-phantom-step/README.md) | 1.0 | Dodge (decoy / evade) recharge 15 s to 7.5 s. | [download](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-phantom-step-v1.0) |
| [Lazarus Riftwalker](mods/lazarus-riftwalker/README.md) | 1.0 | Teleport recharge halved (8 s to 4 s). | [download](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-riftwalker-v1.0) |
| [Lazarus Hunter's Sigil](mods/lazarus-hunters-sigil/README.md) | 1.0 | Tracker recharge 5 s to 2.5 s. | [download](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-hunters-sigil-v1.0) |

## Which files go together

- **Lazarus Hellfire Pistol: pick only ONE version** (101, 101QC, 102, 103, 104 or 105). They all change the same game file. See the [version chart](mods/lazarus-hellfire-pistol/README.md).
- Everything else can be installed together, and with any one pistol version. No two mods change the same game file.
- **Lazarus Undying Arsenal** is Overcharge + Bottomless Pyres + Eternal Flame in one zip. Use it *or* the three separate zips, not both.
- **Lazarus Pyroclasm Gladius: pick only ONE version** (G101-G104). See the [version table](mods/lazarus-pyroclasm-gladius/README.md).
- **Lazarus Quickening** is Phantom Step + Riftwalker + Hunter's Sigil in one zip. Use it *or* the separate zips, not both.
- Hunter's Sigil replaces the game's `DefaultGame.ini`, so it conflicts with any other mod that does the same.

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
6073ee50278f7f617df13aa5b4ea1521c518edc7c840c3491ec40cbd3f8695c7  LazarusHellfirePistol_101QC_F_QC_1.1_build27089355.zip
f49d9c6b553e1d32a36c06cf0103b6058baac8c464e3ea0be1037c575022d34c  LazarusHellfirePistol_101_F_1.1_build27089355.zip
e94d21c7b6ec5a710f851e7f42a11e1d83cec6e5cd931432df8b50e4eeeedd08  LazarusHellfirePistol_102_F_FC_1.1_build27089355.zip
b0cb33c07b6938e52f03691fabe9cf0895401c6169063a22a98ca383d3f318e9  LazarusHellfirePistol_103_F_FC_QC_1.1_build27089355.zip
8528d51aa01a70bcad3a85353ce3b319ed65b55a2bcd7ac198efb80af57e2cb1  LazarusHellfirePistol_104_F_FC_QC_WP_1.1_build27089355.zip
43f15dcb81b6a156c3569a980b209d527cb970a2c46459d67935cec6a8315a0e  LazarusHellfirePistol_105_F_FC_QC_WP_XD_1.1_build27089355.zip
a6b87a4a087b368a75d737867e1c69017a43ec4077df29e9bea4889696479d2c  LazarusOvercharge_1.1_build27089355.zip
ef8e0064934650f9ac394b62a954109ff9f9a8af8b5f334bbdaf876ed05cca62  LazarusBottomlessPyres_1.0_build27089355.zip
a920ea43c39fe1e0e18d84b1dfbd6f67c5191222bdc8eb321da9c8b3df9e031a  LazarusEternalFlame_1.1_build27089355.zip
4ef07702cf6dfecc7492e8a21afee14ea6a81c4faeb4fd4889b96c9463d00d05  LazarusUndyingArsenal_1.1_build27089355.zip
7f03171dfb1352dd49dea3891666f57279a95d6b2eb9f6040f6e8c429838ca20  LazarusScavengersFortune_1.1_build27089355.zip
1fb4c1c74c35f706ee0db232224c5f97860b45c0566930a3cd400ad750f3a71c  LazarusPyroclasmGladius_G101_F_1.0_build27089355.zip
a55649c78a0910cd40183aa990ff01af824d8c124b89d2abbb64b52886eafec4  LazarusPyroclasmGladius_G102_F_WP_1.0_build27089355.zip
0b3e41318a69616798910c042cd11c89b3c7100ece3ece64889aa135a9581168  LazarusPyroclasmGladius_G103_F_WP_XD_1.0_build27089355.zip
b97265696ba5d2bc6c7d62150d16dcf2e8c6ca1dcf461cf95019c53e5b475982  LazarusPyroclasmGladius_G104_F_UA_WP_XD_1.0_build27089355.zip
b3735fc2d095cfec549c82b9f3c365e80a6d5e2be693d10825009c090082f384  LazarusQuickening_1.0_build27089355.zip
d44bb30f68033d9932fa19b26e4d5cdf78dea6817e5405f8707dacab7529cda3  LazarusPhantomStep_1.0_build27089355.zip
28ee2da7d3d92deef1c237b934272696280f8bd8cb22f6d799c07cf398922be6  LazarusRiftwalker_1.0_build27089355.zip
a1ebd88a6addecc351af203eaae464abbb8acb36c86453b886a73c84b7c90ef0  LazarusHuntersSigil_1.0_build27089355.zip
```
