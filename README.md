# Grounded 2: Weapon & Tool Stats Reference

Static page. A "best damage per tier" table surfaces the top-hitting weapon or tool at each tier so you can see the standout pick in a few seconds. A full sortable, searchable table of all 109 weapons and tools sits below it, filterable by tier and type.

## Data

Parsed from `../source.html` and `../source_p2.html` (bloxodes.com, "All 109 Weapons and Tools and How to Get Them in Grounded 2", https://bloxodes.com/wiki/grounded-2/weapons-tools, fetched 2026-12-15; the listing paginates at 72 items per page, page 2 fetched separately) via `../parse.py` into `../parsed.json`, then embedded in `data.js` by `../gen_data_js.py`.

109 items parsed, 0 anomalies. Per-type (section) counts match the source page's own item-count labels exactly: One-Handed 17, Shield 9, Two-Handed 10, Dual Wield 10, Bow 26, Greatbow 7, Candy Staves 7, Turret Ammo 7, Omni-Tool 16.

Damage is kept as the literal source string (some weapons list three numbers, e.g. "48 / 48 / 60" for light/light/heavy hits); `damageNum` is the highest number in that string, used for sorting and the best-per-tier view. Fields the source marks with "-" (no value) are left `null`, never guessed. The Omni-Tool base item has no tier number in the source and is left `null` rather than assumed.

## Files

- `index.html` — the page
- `data.js` — the 109 items' type/tier/damage/stun/speed/unlock/ammo data (also usable from Node via `module.exports`)
- `test.js` — known-answer tests, run with `node test.js`

## Caveat

Single source. Damage and stun numbers can shift with in-game patches or upgrades; verify in game.
