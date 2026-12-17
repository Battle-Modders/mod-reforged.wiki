# Dynamic Perks System

Reforged replaces Battle Brothers' fixed vanilla perk tree with a modular, character-specific **Dynamic Perks** system powered by the `mod_dynamic_perks` framework. Every recruit generates a 7-tier perk tree tailored to their background, traits, starting equipment, and projected attributes.

<p align="center">
  [[/assets/images/Perk-Tree.jpg]]<br>
  <em>Example of a dynamically generated 7-tier perk tree</em>
</p>

---

## Perk Group Collections

A character's perk tree is assembled from **6 Perk Group Collections**, assigned in order. Each collection has a default minimum number of perk groups (`Min`) that every character receives (which individual backgrounds can increase or decrease):

| Order | Collection | Default `Min` | Available Perk Groups |
| --- | --- | :---: | --- |
| 1 | **General** | 1 | `General` (*Bags and Belts*) |
| 1 | **Exclusive** | 0 | `Knave`, `Laborer`, `Militia`, `Noble`, `Pauper`, `Raider`, `Soldier`, `Swordmaster`, `Trapper`, `Wildling` |
| 2 | **Shared** | 2 | `Agile`, `Fast`, `Tactician`, `Tough`, `Trained`, `Unstoppable`, `Vicious`, `Vigorous` |
| 3 | **Weapon** | 3 | `Axe`, `Bow`, `Cleaver`, `Crossbow`, `Dagger`, `Flail`, `Hammer`, `Mace`, `Polearm`, `Spear`, `Sword`, `Throwing` |
| 4 | **Armor** | 2 | `Light Armor`, `Medium Armor`, `Heavy Armor` |
| 5 | **Fighting Style** | 2 | `Powerful Strikes`, `Ranged Combat`, `Shield`, `Swift Strikes` |

In addition, **10 Special Perk Groups** can roll independently on top of the main collections:

| Special Group | Tier | Perk(s) | Base Chance / Condition |
| --- | :---: | --- | --- |
| **Leadership** | T1–T7 | *Supporter*, *Rally the Troops*, *Fortified Mind*, *Polearm Mastery*, *Command*, *Inspiring Presence* | Base 3%; boosted by Resolve (Bravery) talents (`max(1, stars) × 2`). |
| **Student** | T1 | *Student* | Base 10%. |
| **Gifted** | T1 | *Gifted* | Base 5%. |
| **Discovered Talent** | T1 | *Discovered Talent* | Base 4%. |
| **Back to Basics** | T5 | *Back to Basics* | Base 4%. |
| **Rising Star** | T7 | *Rising Star* | Base 2%. |
| **Fencer** | T7 | *Fencer* | Guaranteed if the bro has `Sword`, `Light` or `Medium Armor`, projected Initiative ≥ 130, and projected `Initiative + Melee Skill > 238`. |
| **Man of Steel** | T7 | *Man of Steel* | Base 10% × Fatigue stars; requires `Heavy Armor`. |
| **Marksmanship** | T7 | *Marksmanship* | Base 10% × Ranged Skill stars; requires `Ranged Combat`. |
| **Professional** | T1 | *Professional* | Base 0% (granted only via specific background overrides). |

> **Note:** Characters with the `Pauper` exclusive group cannot roll *Discovered Talent*, *Gifted*, *Rising Star*, or *Student* as special perks.

---

## How a Recruit's Perk Tree Is Rolled

When a character is generated (and rebuilt after starting gear is equipped on campaign start), several factors shape their perk groups:

1. **Background Blueprint:** Every vanilla and Reforged background defines which perk groups it can roll, which it forbids or guarantees, and whether it modifies a collection's minimum count (for example, *Barbarians* roll `+2` extra Weapon groups, while *Swordmasters* roll only `1` Weapon group—`Sword`—and `+1` Fighting Style group).
2. **Traits:** Almost all vanilla traits apply weight multipliers to thematically matching perk groups (see [[Backgrounds and Traits]]).
3. **Projected Level-11 Attributes:** Reforged computes each recruit's average projected attributes at Level 11 (accounting for base stats, traits, permanent injuries, and talent stars) and uses them to weight perk groups:
   - **Melee weapons:** High projected Melee Skill increases weights for `Axe`, `Hammer`, `Polearm`, `Mace`, and `Cleaver`, while lowering weights for accuracy-forgiving weapons (`Sword`, `Flail`, `Spear`). Low projected Melee Defense also boosts `Polearm`.
   - **Ranged weapons:** High projected Ranged Skill guarantees `Bow` (≥ 90), `Crossbow` (80–89), or `Throwing` (70–79), and boosts `Ranged Combat`.
   - **Fighting styles & shared groups:** `Shield` scales down as projected Melee Defense rises; `Agile`, `Fast`, `Tough`, `Vigorous`, and `Trained` scale with their corresponding talent stars.
4. **Starting Weapon Guarantee:** For backgrounds that roll more than the default 3 Weapon groups, Reforged guarantees at least one Weapon perk group matching the recruit's equipped mainhand weapon.

---

## Prerequisites & Mutual Exclusions

Reforged enforces explicit prerequisite and mutual-exclusion rules directly in the perk tree (locked perks are visually marked and explain why in their tooltip):

- **Armor Capstone Exclusion (3-way):** **Nimble**, **Battle Forged**, and **Poise** are mutually exclusive. Taking any one locks the other two.
- **Swordmaster Styles:** The Swordmaster capstone perks (*Blade Dancer*, *Juggernaut*, *Metzger*, *Precise*, *Reaper*, *Versatile Swordsman*, and enemy-only *Grappler*) are mutually exclusive—a character may only choose one.
- **First-Point Perks:** **Discovered Talent** and **Promised Potential** can only be taken as a character's **very first** spent perk point (`0` perk points spent previously). Both are non-refundable.
  - *Discovered Talent* grants 1–3 random talent stars (60% for 1, 25% for 2, 15% for 3) in an attribute with fewer than 3 stars.
  - *Promised Potential* resolves at Level 11 (or Level 7 for Slaves in the Manhunters origin) into either **Realized Potential** (50% chance; 100% for the Player Avatar) or **Failed Potential**.
- **Weapon Master:** Requires the character's perk tree to contain at least **2 Weapon perk groups** and at least **1 unlocked perk** from any Weapon perk group.
- **Non-Refundable Perks:** *Student*, *Gifted*, *Discovered Talent*, and *Promised Potential* (as well as free background perks like a Swordmaster's *Sword Mastery* or a Regent's *Family Pride*) cannot be refunded via Oblivion Potion.

---

## Veteran Levels & Extra Perk Points

Reforged uncaps character leveling beyond vanilla limits and grants **+1 bonus perk point every 4 veteran levels** (e.g., Levels 15, 19, 23, …). See [[Combat and Gameplay Mechanics]] for full leveling details.

---

## UI Integration

- **Hire Screen (Tryout):** After trying out a recruit, a toggle button in the hire panel lets you inspect their **Perk Groups** (shown by default on tried-out recruits), their full **Perk Tree**, or their standard background description before hiring.
- **Character Screen:** The Perks tab includes a toggle button to switch between the character's **Perk Tree** and their **Perk Groups** breakdown.
- **Background Attribute Tooltips:** Hovering a recruit's background or attributes shows base attribute roll ranges and projected Level-11 attribute ranges (configurable in [[Mod Settings and Keybinds]]).

<p align="center">
  [[/assets/images/Perk-Tryout-1.png]] [[/assets/images/Perk-Tryout-2.png]]<br>
  <em>Inspecting a recruit's Perk Groups and Perk Tree on the Hire screen after tryout</em>
</p>

<p align="center">
  [[/assets/images/Perk-Group-Tooltip.png]]<br>
  <em>Nested Perk Group tooltip showing tiers and perks</em>
</p>

---

## See Also
- [[Perks Overview and Vanilla Changes]]
- [[Perk Groups Weapon Armor and Style]]
- [[Perk Groups Background Shared and Special]]
- [[Backgrounds and Traits]]
- [[Mod Settings and Keybinds]]
