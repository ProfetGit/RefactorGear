# Changelog

All notable changes to this project are documented here. Format loosely follows [Keep a Changelog](https://keepachangelog.com/).

## [1.0.1]

- Upgrades you can't equip yet because of a level requirement now show an **orange** arrow and an orange % instead of a green one, everywhere a verdict is drawn: bag slots, tooltips, merchant stock, quest rewards, group-loot rolls and the chat alert. Green stays reserved for "you can equip this right now" — the item is still worth keeping, you just can't act on it yet. The arrow turns green on its own when you level past the requirement.
- Items blocked for other reasons (proficiency, class, race) are unchanged: still no arrow and a red "Can't equip" line.
- Bag arrows have a dark rim behind them so they stay readable on bright item icons.
- The minimap button uses its own icon instead of Refactor's cog, so the two buttons are tellable apart when both addons are installed (it was also pointing into Refactor's folder, which would have left it iconless without that addon).
- README: added the bag-arrow and Stat Weights screenshots, and rewrote the Refactor section — as of Refactor 1.6.0 the two addons complement each other rather than overlapping, so running both is fine (and re-enables loot-toast upgrade arrows plus quest reward auto-pick over there).

## [1.0.0]

First release as a standalone addon.

Refactor Gear is the weighted-stat gear comparison that used to be part of [Refactor](https://github.com/ProfetGit/Refactor-Ascension), split out so you can run the upgrade arrows without the quality-of-life tweaks. The feature itself is unchanged from Refactor 1.5.7:

- Tooltip upgrade/downgrade % verdicts scanned from the **live** item instance, so Ascension's server-side item scaling is handled correctly.
- Green bag arrows, plus markers on merchant stock, quest rewards and group-loot rolls.
- Chat alert when fresh loot beats your gear.
- Class/spec auto-detected stat weights for all 21 CoA classes, editable, with named profiles.
- Secondary verdict profile, per-profile hit cap, smart equip, per-character armor-type filters.
- Config window and minimap button (`/rfg`).

Notes for people coming from Refactor:

- Settings live in a **separate** saved variable (`RefactorGearDB`), so stat-weight profiles do not carry over — your class/spec weights are auto-detected again on first login.
- Slash commands moved from `/rfc ...` to `/rfg ...`.
- Both addons can be installed together and know about each other: Refactor's loot toasts show the upgrade arrow again, and its quest-reward auto-pick works again. Neither requires the other.
