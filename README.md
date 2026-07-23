# Refactor Gear

Weighted-stat gear comparison for **Ascension** (classless WotLK 3.3.5, Interface 30300).

This is the gear-compare half of [Refactor](https://github.com/ProfetGit/Refactor-Ascension)
shipped on its own — no quest automation, no loot toasts, no crowd-control alert, no
quality-of-life tweaks. Just: *is this item an upgrade?*

![Tooltip verdict — primary profile +22% upgrade with a blue secondary-profile verdict (+66%) underneath](docs/images/comparison-tooltip.png)

## What it does

- **Tooltip verdict** — hover any item and see a % against what you have equipped, with
  the compared slot named ("vs [X]") for rings, trinkets and one-handers.
- **Green bag arrows** — upgrades are marked in your bags (stock bags, Bagnon, DragonUI,
  AdiBags, ElvUI).
- **Loot alerts** — a chat line when fresh loot beats your gear.
- **Quest reward / loot roll / merchant markers** — the same verdict on quest reward
  choices, group-loot rolls and vendor stock.
- **Auto-picked stat weights** — your class and primary talent spec seed a profile
  automatically; edit any weight, save profiles, or pick a different spec's defaults.
- **Secondary verdict profile** — a second (blue) verdict alongside the active one, for
  off-spec gear.
- **Hit cap** — per profile, opt-in: hit rating past the cap stops counting.
- **Smart equip** — right-click equip replaces the *weaker* of two rings/trinkets/weapons.

Everything is scanned from the **live item instance**, which matters on Ascension: item
scaling is server-side and is not in the item link, so base-link addons (Pawn and friends)
read the wrong stats. No readable data means no verdict — the arrow never guesses.

## Install

Unzip so the folder is `Interface\AddOns\RefactorGear` (the folder name must be exactly
`RefactorGear`). `/reload` or restart.

## Usage

`/rfg` (or the minimap button) opens the config window. Other commands:

```
/rfg toggle              enable/disable the whole feature
/rfg bagicons            toggle the green upgrade arrows
/rfg alert               toggle loot-moment upgrade alerts
/rfg quality <0-5>       minimum item quality to evaluate
/rfg weight <stat> <n>   set a stat weight
/rfg hitcap <off|melee|ranged|spell>
/rfg auto                resume class/spec auto-selection
/rfg profile <name> | save <name> | delete <name> | list
/rfg secondary <name|off>
/rfg debug               print tooltip-scan detail on hover
```

## Refactor Gear vs Refactor

Both addons can be installed at once — separate saved variables (`RefactorGearDB` vs
`RefactorCompareDB`), separate slash commands (`/rfg` vs `/rfc`), separate minimap
buttons — but you'd get two of every arrow and verdict. Pick one.

Settings and profiles do **not** carry over between them.

## License

MIT — see [LICENSE](LICENSE).
