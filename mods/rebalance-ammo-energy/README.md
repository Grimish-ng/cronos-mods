# Rebalance Your Ammo and Energy

![image](image.jpg)
![image2](image2.jpg)

## Download
- [RebalanceYourAmmoAndEnergy_1.1_build27089355.zip](https://github.com/Grimish-ng/./releases/download/rebalance-ammo-energy-v1.1/RebalanceYourAmmoAndEnergy_1.1_build27089355.zip)

Release page: [rebalance-ammo-energy-v1.1](https://github.com/Grimish-ng/./releases/tag/rebalance-ammo-energy-v1.1)


A Story Mode rebalance for the **Dec 3, 2026 game update** (Steam build 27089355). Crafting gives more useful ammo, **Energy drops are doubled**, and upgrades are cheaper.
Built on upgrade, item, heal and fabrication tables by **Azoriya**, used with permission.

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

**Upgrades (Weapon And Suit Upgrade Tables)**

- Handgun, second handgun, machine gun x2, shotgun x2: upgrade cost halved.
- Mine trap and suit: every upgrade costs 1 core.
- Flamethrower: 1 charge at level 1, 2 at level 2; fabrication/duration upgrades 1 core.
- Fixes to displayed upgrade values; handgun damage/clip shown at their real values.

**Items**

- Handgun ammo stack 50, shotgun 30, machine gun 60 (both variants of each).
- Heal items stack 6. Core stack 4. Valuables stack 2 each.
- Heals: weak 40 HP / 48%, medium 75 / 76%, strong 200 / 100%.

## What's new in 1.1
The Dec 3, 2026 update added new items to the item table and new upgrade settings to the 9 weapon/suit upgrade tables. Every edit was re-applied to the new tables after checking that each original value was unchanged, so the update's new content is kept. The Fabrication, Useables and 10 Story Mode loot tables were not changed by the update and are the same as before. Tested in game.

## How it was made

1. Extracted Azoriya's 12 tables and the current game's tables with [retoc](https://github.com/trumank/retoc).
2. Compared them: Azoriya's tables differ from the current game only by Azoriya's own edits, so they are kept exactly as made.
3. Changed two crafting outputs: handgun 16 -> 10, shotgun 4 -> 10.
4. Doubled every Energy drop (179 entries) in the 10 Story Mode loot tables that drop Energy, starting from the current game files.
5. Packed with retoc at the correct game paths, then converted back and checked every table byte for byte.

## Compatibility

- **Game build:** Steam build 27089355 (Dec 3, 2026 update). A future patch may break it.
- **Energy** changes apply to Story Mode difficulty. Crafting, upgrade and item changes are shared tables and apply on every difficulty.
- **Works with** the rebuilt Infinite Charge Shots, Infinite Pyre Ammo, Infinite Torch Fuel and Burning Starter Pistol (no shared files).
- **Conflicts with** other mods that change crafting, item, upgrade or Story Mode loot tables, including Azoriya's own files. Use one or the other.
- **Saves:** not a save edit. Safe to add or remove.

## Installation
**Step 0 - Remove conflicting files.** Delete any of Azoriya's *StoryDiff_P* (or similar) files from **Paks** and **Paks\~mods**.

**Step 1 - Open the game's Paks folder.**
In Steam, right-click **Cronos: The New Dawn** > **Manage** > **Browse local files**, then open **Cronos > Content > Paks**.

- **Windows:** C:\Program Files (x86)\Steam\steamapps\common\Cronos. The New Dawn\Cronos\Content\Paks
- **Linux (Proton):** ~/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks
- **Linux (Flatpak Steam):** ~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks

**Step 2 - Create a folder named ~mods** inside Paks if it isn't there (exactly **~mods**).

**Step 3 - Copy the folder into ~mods:**

- Paks\~mods\**RebalanceYourAmmoAndEnergy**\ (keep the .pak, .ucas and .utoc together)

```
P="$HOME/.local/share/Steam/steamapps/common/Cronos. The New Dawn/Cronos/Content/Paks"
mkdir -p "$P/~mods" && cp -r RebalanceYourAmmoAndEnergy "$P/~mods/"
```

**Step 4 - Start the game** and play on Story Mode. No launch options needed.

## Uninstall
Delete the folder from **Paks\~mods**.

## Credits

- **Azoriya**: upgrade, item, heal and fabrication tables, used with permission. [Azoriya's page](https://www.nexusmods.com/cronosthenewdawn/mods/31).
- **greyderHan**: requested the handgun/shotgun crafting and Energy changes.
- **trumank**: [retoc](https://github.com/trumank/retoc) and [repak](https://github.com/trumank/repak), used to unpack, compare and repack the game files.

Screenshots taken by the uploader in Cronos: The New Dawn.