# Lazarus Quickening

![](image.jpg)

Halves the recharge on the three tools of the **Cronos: Lazarus** DLC. Three small mods, each changing a different file: install all of them (the collection) or just the ones you want.

| Mod | Tool | Recharge | Status |
|---|---|---|---|
| **Lazarus Phantom Step** | Dodge (the decoy / evade tool) | 15 s → **7.5 s** | Tested in the Lazarus campaign: the evade came back in about 8 seconds. |
| **Lazarus Riftwalker** | Teleport | 8 s → **4 s** | Loads cleanly with all the other Lazarus mods. The faster recharge itself is not yet seen in game. |
| **Lazarus Hunter's Sigil** | Tracker (the marker you place for a strike) | 5 s → **2.5 s** | Loads cleanly with all the other Lazarus mods. The faster recharge itself is not yet seen in game. |

![](image3---recharge-chart.png)

## Download
- [LazarusQuickening_1.0_build27089355.zip](https://github.com/Grimish-ng/cronos-mods/releases/download/lazarus-quickening-v1.0/LazarusQuickening_1.0_build27089355.zip)

Release page: [lazarus-quickening-v1.0](https://github.com/Grimish-ng/cronos-mods/releases/tag/lazarus-quickening-v1.0)

## Good to know

- Needs the **Cronos: Lazarus** DLC to do anything. Without it the mods load and do nothing.
- Riftwalker also halves the upgraded teleport cooldown (6 s → 3 s). Phantom Step leaves the decoy's length alone.
- Hunter's Sigil is a one-line settings change in a single `.pak`; it conflicts with other mods that replace `DefaultGame.ini`.
- Works with every other Lazarus mod.

![](image2.jpg)

## Install

Unzip and copy each mod's folder into `Cronos/Content/Paks/~mods` (make `~mods` if it's missing). Full steps are in the README inside each zip. To remove a mod, delete its folder.
