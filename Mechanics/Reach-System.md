# Reach System

The **Reach** system is one of Reforged's core tactical combat overhauls. Every combatant and melee weapon has a **Reach** value representing their physical size, arm length, and weapon length. In melee combat, comparing the attacker's Reach against the defender's Reach grants **Reach Advantage** (bonus Melee Skill) or inflicts **Reach Disadvantage** (penalty to Melee Skill).

<p align="center">
  [[/assets/images/Reach-CharacterScreen.png]]<br>
  <em>Reach displayed on the Character Screen with tooltip breakdown</em>
</p>

---

## Base Reach Values

A combatant's effective Reach is `floor((Base Reach + Weapon Reach + Modifiers) × ReachMult)`.

### Actor Base Reach

| Actor / Size Category | Base Reach | Examples |
| --- | :---: | --- |
| **Goblin** | 1 | Goblins *(Goblin Wolfriders gain `+1` from their racial, total `2`)* |
| **Human** | 2 | Humans, Skeletons, Vampires, Zombies / Wiedergangers |
| **Orc** | 3 | Orc Young, Orc Warrior, Orc Berserker *(Orc Warlord: `4`)* |
| **Small Beast** | 3 | Webknechts (Spiders), Small Schrats *(Small Ghouls & Small Sand Golems: `4`)* |
| **Medium Beast** | 5 | Direwolves, Lesser Flesh Golems *(Wolves, Wardogs, Warhounds, Warwolves, Hyenas: `4`; Medium Ghouls: `6`)* |
| **Large Beast** | 7 | Serpents, Medium Sand Golems, Kraken Tentacles *(Large Ghouls & Schrats: `8`)* |
| **Huge Beast** | 9 | Unholds, Bog Unholds, Greater Flesh Golems, Lindwurm Tail *(Frost Unholds & Large Sand Golems: `10`)* |
| **Enormous Beast** | 11 | Ijirok (Trickster God) |
| **Gargantuan Beast** | 13 | Lindwurm |

- **Unaffected by Reach (`IsAffectedByReach = false`):** Alps, Flying Skulls, Geists, Hexen, Kraken Head, Phylacteries, Lorekeeper (Skeleton Lich) & Mirror Images, and Spider Eggs.
- **No Melee Attack:** If a combatant has no available Attack of Opportunity (e.g., disarmed or holding only a ranged weapon), their effective Reach is multiplied by `0`.
- **Rooted:** Being rooted (such as by a Throwing Net) halves effective Reach (`× 0.5`, floored). To compensate, nets reduce Melee Defense to `75%` instead of vanilla's `55%`.
- **Net Immunity:** Any actor with Base Reach `≥ 9` (Huge beasts and larger) is **too big to be netted**.

### Default Weapon Reach

Melee weapons add their Reach value to the wielder's Reach (when not disarmed). Ranged weapons add `0`.

| Weapon Type / Category | Default Reach | Size Category Guidelines |
| --- | :---: | --- |
| **Bow / Crossbow / Firearm / Throwing** | 0 | Ranged weapons |
| **Dagger** | 1 | `Dagger`: 1 |
| **Axe / Hammer / Mace** | 3 | `Short 1H`: 2, `Medium 1H`: 3 |
| **Cleaver / Flail / Sword** | 4 | `Long 1H`: 4 |
| **Spear** | 5 | `Short 2H`: 5 (e.g., Longsword, Battle Axe, Estoc, Kriegsmesser) |
| **Polearm** | 7 | `Medium 2H`: 6 (e.g., Greatsword, Poleaxe, Voulge, Swordstaff); `Long 2H`: 7 (e.g., Zweihander, Halberd, Polearms) |

---

## Reach Advantage & Disadvantage

### When Reach Applies
Reach modifies Melee Skill whenever:
1. The skill is a **melee attack** (`!isRanged()`).
2. Both attacker and defender are affected by Reach.
3. The actors have **Reach Line of Sight**: distance is `1–2` tiles, and at distance `2` the intermediate tile between them is empty.

### Diminishing Returns Formula
Let `diff = Attacker Effective Reach − Defender Effective Reach`:
- If `diff > 0` (**Reach Advantage**): reduced by the defender's `DefensiveReachIgnore` (minimum `0`).
- If `diff < 0` (**Reach Disadvantage**): reduced toward `0` by the attacker's `OffensiveReachIgnore` (or negated completely if the attacker already hit this target—see below).

The Melee Skill modifier starts at **5%** for the first point of Reach difference and diminishes by 1% per step down to a minimum of **1%** per point:

| `|Reach Diff|` | Marginal Step | Reach Advantage Bonus | Reach Disadvantage Penalty |
| :---: | :---: | :---: | :---: |
| 1 | 5% | +5% | -5% |
| 2 | 4% | +9% | -9% |
| 3 | 3% | +12% | -12% |
| 4 | 2% | +14% | -14% |
| 5 | 1% | +15% | -15% |
| 6 | 1% | +16% | -16% |
| 7 | 1% | +17% | -17% |
| 8 | 1% | +18% | -18% |
| 9 | 1% | +19% | -19% |
| 10 | 1% | +20% | -20% |

### Closing the Distance (Negating Reach Advantage)
Landing a **melee hit** against an enemy with higher Reach **negates that enemy's Reach Advantage** against you (`diff = 0` on subsequent attacks against that target). This lasts until:
- You miss an attack against that target,
- Your turn starts, ends, or you Wait,
- You swap or use an item, or
- Combat ends.

---

## Shields & Reach Ignore

Intact shields (`Condition > 0`) grant **Defensive Reach Ignore**, reducing enemies' Reach Advantage against the shield-bearer:

| Shield Type | Defensive Reach Ignore | Examples |
| --- | :---: | --- |
| **Bucklers** | 1 | Buckler, Named Buckler |
| **Light / Standard Shields** | 2 | Wooden Shield, Auxiliary Shield, Adarga, Goblin/Orc Shields, Barrowkin Round Shield |
| **Heavy / Metal / Legendary Shields** | 3 | Heater Shield, Kite Shield, Coffin Shield, Tower Shield, Sipar, Lindwurm / Kraken / Schrat Shields & their Named variants |

*(With **Duelist**, wielding a shield also grants its `ReachIgnore` value as **Offensive Reach Ignore**.)*

---

## Crowded (Polearm Adjacency Penalty)

When using a melee weapon attack with base `MaxRange > 1` (such as polearms or 2-tile attacks), the attacker suffers **-10% Melee Skill** for every **adjacent enemy** (within ±1 elevation) who has **strictly lower Reach** than the attacker.
- *Exception:* Off-turn **Spearwall** attacks ignore the Crowded penalty.

---

## Key Traits, Perks & Effects Interacting with Reach

| Source | Reach Interaction |
| --- | --- |
| **Huge** / **Tiny** *(Traits)* | `+1` Reach / `-1` Reach. |
| **Double Grip** | `+1` Reach when double-gripping a **Flail** or **Spear**. |
| **Battle Forged** | `+1` Offensive Reach Ignore per 300 current combined armor (max `+2`). |
| **Nimble** / **Poise** | `+1` Offensive Reach Ignore against targets with lower Initiative. |
| **Duelist** | Shields also grant their `ReachIgnore` as Offensive Reach Ignore. |
| **Dagger Mastery** | Ignores all Reach Disadvantage on your turn against targets who have not yet acted this round. |
| **Formidable Approach** | `+1` Reach passively, plus `+1%` extra bonus per point of Reach Advantage against enemies who entered your ZoC. |
| **Phalanx** | `+1` Reach per adjacent ally also wielding a 2H piercing weapon or non-buckler shield. |
| **Sweeping Strikes** | After a melee AoE attack, gain `+3` Reach until your next turn and effectively reduce affected targets' Reach against you by `3`. |
| **Whirling Death** | Each flail attack grants `+1` Reach until your next turn (scaling 2H flail headshot chance or triggering 1H flail bonus strikes against lower-Reach foes). |
| **Kingfisher** / **Trip Artist** | `+2` Reach with a net in offhand (*Kingfisher*); raises weapon Reach contribution to at least `4` with an offhand net (*Trip Artist*). |
| **Long Reach** | Polearm wielders contribute to surround bonuses from 2 tiles away. |
| **Rattled** *(Effect)* | `-3` Reach. |
| **Swordmaster Stances** | *Half-Swording* reduces weapon Reach by 50%; *Reverse Grip* reduces weapon Reach by 30%. |

---

## See Also
- [[Combat and Gameplay Mechanics]]
- [[Perks Overview and Vanilla Changes]]
- [[Equipment and Items]]
- [[Enemies Overview]]
