# Wiki Maintenance

This guide helps Reforged contributors keep the wiki synchronized with every mod update.

---

## GitHub Wiki Conventions

- **Subdirectories & Unique Filenames:** GitHub Wiki flattens all folders into a single URL namespace. Keep pages organized into folders (`Mechanics/`, `Perks/`, `Enemies/`, `Content/`, `UI-and-Fixes/`), but ensure every `.md` filename is **globally unique** and hyphenated (e.g., `Reach-System.md` → `[[Reach System]]`).
- **Sidebar & Home:** Whenever a new page is added or renamed, update `_Sidebar.md` and the navigation table in `Home.md`.
- **Prefer Concise Summaries:** Favor scannable tables and mechanic rules over duplicating raw stat blocks for every vanilla enemy so minor balance patches don't cause unnecessary churn.

---

## Source-of-Truth Mapping

When reviewing a Reforged release diff, use this table to identify which wiki pages need updating:

| Reforged Source Path(s) | Wiki Page(s) to Update |
| --- | --- |
| `mod_reforged/config/reach.nut`, `scripts/skills/special/rf_reach.nut`, `rf_polearm_adjacency.nut`, `mod_reforged/hooks/items/shields/shield.nut` | [[Reach System]] |
| `mod_reforged/config/perk_defs.nut`, `mod_reforged/hooks/mods/mod_dpf/`, `scripts/mods/mod_reforged/perk_group_collections/` | [[Dynamic Perks System]] |
| `mod_reforged/config/config.nut`, `mod_reforged/hooks/config/character.nut`, `scripts/skills/special/`, `mod_reforged/hooks/entity/tactical/actor.nut`, `player.nut` | [[Combat and Gameplay Mechanics]] |
| `mod_reforged/dynamic_spawns/`, `scripts/entity/world/locations/`, `scripts/factions/`, `mod_reforged/hooks/entity/world/locations/` | [[Dynamic Spawns and World Scaling]] |
| `mod_reforged/hooks/config/strings.nut`, `mod_reforged/hooks/skills/perks/`, `scripts/mods/mod_reforged/perk_groups/` | [[Perks Overview and Vanilla Changes]], [[Perk Groups Weapon Armor and Style]], [[Perk Groups Background Shared and Special]] |
| `scripts/skills/backgrounds/`, `mod_reforged/hooks/skills/backgrounds/`, `mod_reforged/hooks/skills/traits/` | [[Backgrounds and Traits]] |
| `mod_reforged/hooks/config/ai.nut`, `mod_reforged/config/ai.nut`, `scripts/ai/tactical/`, `mod_reforged/hooks/config/faction_*.nut` | [[Enemies Overview]] |
| `scripts/entity/tactical/enemies/rf_draugr*`, `rf_skeleton*`, `rf_zombie*`, `rf_banshee`, `rf_hollenhund`, `rf_vampire_lord`, `mod_reforged/hooks/entity/tactical/enemies/{skeleton,zombie,ghost,vampire,necromancer}*` | [[Factions Undead and Barrowkin]] |
| `scripts/entity/tactical/enemies/rf_bandit*`, `scripts/entity/tactical/humans/`, `mod_reforged/hooks/entity/tactical/{humans,enemies/bandit,barbarian,nomad,desert}*` | [[Factions Human and Civilized]] |
| `mod_reforged/hooks/entity/tactical/enemies/{orc,goblin,wolf,direwolf,hyena,ghoul,spider,unhold,schrat,sand_golem,lindwurm,serpent,kraken,alp,hexe,trickster_god,lesser_flesh_golem,greater_flesh_golem}*` | [[Factions Greenskins and Beasts]] |
| `scripts/items/`, `mod_reforged/hooks/items/`, `mod_reforged/hooks/entity/world/{attached_location,settlements/buildings}/` | [[Equipment and Items]] |
| `scripts/crafting/`, `scripts/scenarios/`, `scripts/events/`, `mod_reforged/hooks/{crafting,scenarios,events,retinue,ambitions}/` | [[Crafting Origins Events and Retinue]] |
| `mod_reforged/hitchance_overlay.nut`, `mod_reforged/actor_tooltip_functions.nut`, `mod_reforged/msu_systems/nested_tooltips.nut`, `mod_reforged/hooks/ui/`, `mod_reforged/hooks/states/` | [[UI Tooltips and QoL]] |
| `mod_reforged/msu_systems/mod_settings.nut` | [[Mod Settings and Keybinds]] |
| Any vanilla bugfix hooks (`mod_reforged/hooks/experimental_modules/`, skill/event/world bugfixes) | [[Vanilla Bug Fixes]] |
| `mod_reforged/mod_conflicts.nut` | [[Mod Compatibility and Recommendations]] |

---

## See Also
- [[Standard Operating Procedures (SOPs)]]
- [[Home]]
