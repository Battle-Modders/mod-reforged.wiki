# Enemies Overview

Reforged overhauls enemy progression, tactical behavior, and combat rules across every faction—both through global changes to tactical actors and AI, and through dozens of new and reworked enemy units.

---

## Global Changes Across All Enemies

- **Reach & Dynamic Weapon Perks:** All tactical actors participate in the [[Reach System]] (spectral/floating units like Geists, Klagmutters, Flying Skulls, Phylacteries, and the Lorekeeper are unaffected). On spawn, humanoid and armed enemies dynamically receive Reforged perk groups matching their equipped weapons (`addPerkGroupOfEquippedWeapon`).
- **Ranged Defense Specialization:** Melee units across Bandits, Barbarians, Nomads, Noble Houses, and Southern City-States generally have their inflated vanilla Ranged Defense reduced (commonly to `0`), while dedicated ranged and caster units (*Marksmen*, *Arbalesters*, *Gunners*, *Goblin Ambushers/Leaders/Shamans*, *Grand Diviners*) specialize at `25–35` Ranged Defense.
- **Standardized Fatigue Recovery:** Human, Barbarian, and Southern elites have `FatigueRecoveryRate` standardized to `15` (down from vanilla's `20–25`).
- **Universal Combat Rules:** Enemies share the same [[Combat and Gameplay Mechanics]] as player brothers—including *Crowded* (polearm adjacency), *Long Reach* 2-tile surround support, *Direct Damage Limiter*, weighted injury selection, XP-ratio morale scaling, and **Undead Injuries** (Skeletons, Zombies, and Barrowkin can receive context-appropriate temporary injuries at a `1.33×` threshold).
- **Racial & Base Template Updates:**
  - **Humans:** All human enemies start with **Recover** by default.
  - **Goblins:** Gain `Goblin` racial, **Footwork** perk, **Strength in Numbers**, and updated loot (*Goblin Rank Insignia* on elites, ivory/coins chance on regulars).
  - **Skeletons:** Gain passive **Decanus / Centurion / Legatus Command** aura receivers and replace active-only Rotation with the **Rotation** perk on frontline tiers.
  - **Beasts:** Large-reach beasts (such as Unholds and Lindwurms) have slightly adjusted Melee Skill/Defense to balance their Reach Advantage.
- **Dynamic Spawns:** Static vanilla party lists are replaced with resource-scaled [[Dynamic Spawns and World Scaling]] (vanilla day-based Brigand Marauder scaling is disabled).

---

## New Tactical AI Behaviors & Agents

Reforged adds **11 custom AI behaviors** so enemies actively leverage Reforged's tactical perks and abilities:

| Behavior | Function |
| --- | --- |
| **Ancestral Summons** | Evaluates unspent Barrow map objects and raises Barrowkin near threats. |
| **Attack Lunge** | Guides high-Initiative (`> 90`) Lunge users to stop at max Lunge range and open with *Lunge*. |
| **Blitzkrieg** | Triggers *Blitzkrieg* when enough nearby allies are threatened by faster enemies. |
| **Bodyguard** | Positions bodyguards between threats and their VIP rather than chasing distant targets. |
| **Command** | Moves into range and uses *Command* on high-value allies who haven't acted yet. |
| **Cover Ally** | Uses *Cover Ally* to rescue vulnerable ranged/backline allies or reposition frontliners. |
| **Follow Up** | Chains *Follow Up* when allied attacks won't finish a target outright. |
| **Hold Steady** | Triggers *Hold Steady* when nearby allies are outnumbered in melee with poor hit odds. |
| **Onslaught** | Triggers *Onslaught* when engaged allies hold an offensive hit-chance advantage. |
| **Passing Step** | Plans multi-step mobility paths via *Passing Step*, *Move Under Cover*, *Footwork*, or *Gain Ground*. |
| **Sanguine Curse** | Casts *Sanguine Curse* on the highest-HP valid target. |

In addition, **11 custom AI agents** (`Bandit Fast`, `Bandit Tough`, `Bandit Leader`, `Barrowkin`, `Barrowkin Bodyguard`, `Barrow Seer`, `Hollenhund`, `Military Fencer`, `Military Sergeant`, `Skeleton Commander`, `Vampire Lord`) give each archetype distinct tactical personality, while **Orc** and **Zombie** agents explicitly exclude ill-fitting finesse behaviors (*Riposte*, *Puncture*, *Passing Step*, *Cover Ally*, etc.).

---

## Faction Guides

- [[Factions Undead and Barrowkin]] — Barrowkin (Draugr), Ancient Dead, Zombies, Wiederganger Orcs, Spectral & Vampires.
- [[Factions Human and Civilized]] — Brigands/Bandits, Noble Houses, Barbarians, Southern City-States, Nomads & Independents.
- [[Factions Greenskins and Beasts]] — Orcs, Goblins, Beasts & Legendary Monsters.

---

## See Also
- [[Reach System]]
- [[Dynamic Spawns and World Scaling]]
- [[Combat and Gameplay Mechanics]]
