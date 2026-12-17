# Dynamic Spawns and World Scaling

Reforged replaces Battle Brothers' static vanilla party spawn templates with a procedural spawning system built on the `mod_dynamic_spawns` framework, alongside reworked world-map auto-resolve combat and new late-game locations.

---

## Dynamic Spawns Architecture

Instead of picking from a fixed list of pre-authored party compositions, Reforged composes enemy parties hierarchically at spawn time from **Parties → Sub-Parties / Unit Blocks → Units** across all major factions:

- **Covered Faction Groups:** Bandits, Barbarians, Beasts, Barrowkin (Draugr), Goblins, Greenskins (mixed), Humans (Civilians/Mercenaries/Militia/Caravans), Noble Houses, Nomads, Orcs, Southern City-States, Undead (Ancient Dead & Vampires), Undead Scourge, and Zombies (including Wiederganger Orcs).
- **Resource-Driven Scaling:** Party composition ratios, exclusion chances, and unit upgrade chances interpolate continuously with the party's starting resources (using `lerpClamp`). Early-game parties skew toward lower-tier troops with high boss/ranged exclusion chances, while high-resource parties smoothly transition into elite compositions.
- **Tier Windows & Upgrades:** Many frontline and backline unit blocks enforce a sliding **Tier Width** (commonly `2`), ensuring only adjacent unit tiers appear together while upgrade rolls promote lower-tier spawns into higher-tier variants as party size and resources grow.
- **Resource Thresholds & Caps:** Elite units and leaders enforce `StartingResourceMin`, `HardMin`/`HardMax`, and context filters. For example:
  - *Robber Barons* only spawn in locations with at least `350` resources (max 1 per party).
  - *Bandit Thugs* phase out once party resources exceed `250–320`.
  - Vanilla's `Brigands.GetMarauderSpawnChance` is disabled in favor of dynamic bandit frontline blocks (`Balanced`, `Fast`, and `Tough` archetypes).
  - In *Undead Scourge* parties, *Wiederganger Orcs* unlock dynamically once a *Necromancer* is present.
- **Dev Spawns Info:** Enabling the `Dev_SpawnsInfo` setting in [[Mod Settings and Keybinds]] reveals a world party's or location's spawn list, cost, strength, spawn day, and defenders in its tooltip.

---

## World-Map Auto-Resolve Combat

Reforged improves world-map AI-vs-AI auto-resolve battles (`combat_manager.tickCombat`):
- **Fractional Strength Support:** Combat damage rolls use floating-point troop strength rather than integer rounding.
- **Spillover Damage:** When a strong troop deals more damage than an enemy troop's remaining strength, the excess damage **spills over** onto additional opposing troops instead of being wasted.

---

## New World Locations

Reforged introduces two new camp-building faction actions and four new world locations:

### Bandit Fort
- **Faction:** Brigands / Bandits (`rf_build_bandit_camp_action`).
- **Scaling:** Starts with `1` Bandit Fort on Day 1, gaining `+1` fort every `50` days up to a maximum of `6` (competing within the 9-camp overall bandit cap). Spawns 10–25 tiles from settlements in temperate/non-mountain, non-snow terrain.
- **Garrison & Loot:** `300` resources (`BanditDefenders` with palisade fortifications). Drops `250–600` crowns, supplies, paint (50% chance), and 2–3 treasures/high-tier armor attachments (such as *Metal Plating*, *Joint Cover*, *Heraldic Plates*, or *Metal Pauldrons*).

<p align="center">
  [[/assets/dev-diary-15/bandit-t3-location.png]]<br>
  <em>Bandit Fort world map location</em>
</p>

### Barrowkin (Draugr) Locations
The new **Barrowkin** faction spawns `5` camps in the far north (`Y ≥ 0.8`) at campaign start, plus `+3` additional camps during the **Undead Scourge** crisis (once crisis strength reaches `20+`). At least one **Fane** is always maintained on the map. All Barrowkin camps use the custom Barrows tactical map with walls, force line battles, hide their defenders on the world map, and trigger a custom entry event.

| Location | Resources | Placement | Crowns & Treasures | Guaranteed Named Item |
| --- | :---: | --- | --- | :---: |
| **Barrowkin Barrows** | 250 | 7–20 tiles from settlements (non-mountains) | 500–1,000 crowns, 2–4 treasures | No |
| **Barrowkin Crypt** | 400 | 10–20 tiles from settlements (any terrain) | 1,500–3,000 crowns, 3–5 treasures | **Yes (≥ 1)** |
| **Barrowkin Fane** | 600 | 10–30 tiles from settlements (**Mountains only**) | 3,000–6,000 crowns, 5–7 treasures | **Yes (≥ 1)** |

<p align="center">
  [[/assets/dev-diary-13-draugr-faction/draugr-locations-showcase.png]]<br>
  <em>Barrowkin Barrows, Crypt, and Fane locations on the world map</em>
</p>

---

## Reworked Vanilla Locations

- **Black Monolith:** Retains its 47-troop cap and 6-troop pre-combat recovery, but its garrison is overhauled with Reforged's Ancient Dead commanders and elite undead: `3` *Decani*, `2` *Centurions*, `1` *Legatus*, `1` *Necrosavant Lord*, `7` *Ancient Triarii*, `5` *Ancient Triarii (Polearm)*, and `4` *Ancient Honor Guards* (incl. bodyguards) alongside vanilla Praetorians, Auxiliaries, Necrosavants, Priests, and the Conqueror. Pre-combat recovery respects commander/lord caps.
- **Undead Crypt:** Resources increased from `180` to `230`; crown drops increased by `1.5×` and `+1` extra treasure.
- **Necromancer's Lair:** Resources increased from `150` to `300`; `+200` crowns, `+1` extra treasure, and *Golden Chalice* / *Gemstones* added to the treasure pool.

---

## See Also
- [[Enemies Overview]]
- [[Factions Undead and Barrowkin]]
- [[Factions Human and Civilized]]
- [[Mod Settings and Keybinds]]
