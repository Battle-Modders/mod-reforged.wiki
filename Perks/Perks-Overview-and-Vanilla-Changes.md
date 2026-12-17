# Perks Overview and Vanilla Changes

Reforged adds over **115 new perks** organized into modular perk groups (see [[Dynamic Perks System]]) and reworks all **12 vanilla Weapon Masteries** alongside **21 other vanilla perks**. All perk descriptions use a structured format separating flavor text, requirements, passive/active/one-time effects, and notes.

---

## Reworked Vanilla Weapon Masteries

All 12 Weapon Masteries retain their baseline **`-25%` Fatigue cost** for skills of that weapon type, plus the following changes from vanilla:

| Mastery | Key Changes in Reforged |
| --- | --- |
| **Axe Mastery** | *Removed:* extra shield damage on Split/Smash Shield. *Added:* **Round Swing** `+5%` hit chance; removes Longaxe/Poleaxe adjacency penalties; unlocks **Bearded Blade** (chance to disarm on next attack or enemy miss) and **Hook Shield** (strips Shieldwall or reduces shield defense by 75% and disables Riposte/Rebuke). |
| **Bow Mastery** | Retains `+1` Vision & `+1` max range. *Added:* unlocks **Arrow to the Knee** (`+2` AP/tile movement cost for 2 turns; cannot headshot or target leg-injury-immune foes). |
| **Cleaver Mastery** | Retains halved Disarm penalty. *Added:* grants **Bloodlust** (fatality grants 2 stacks of `+15%` Resolve/Init/Fatigue Recovery, decaying by 1/turn); `+1` extra Bleeding stack on hits; Gouge `-50%` injury threshold; removes Voulge adjacency penalties. |
| **Crossbow Mastery** | *Removed:* `+20%` armor penetration. Retains 4 AP Heavy Crossbow / 6 AP Handgonne reload. *Added:* unlocks **Take Aim** (crossbows ignore obstacle penalties and cannot stray; handgonnes gain `+1` range or `+1` AoE radius at 2 tiles). |
| **Dagger Mastery** | Retains reduced AP on Stab/Puncture/Deathblow. *Added:* ignores all target **Reach Advantage** on your turn against targets acting after you this round. |
| **Flail Mastery** | Retains shield-ignoring Lash/Hail, `+10%` Pound headshot pen, `+5%` Thresh hit. *Added:* grants **From all Sides** (hits stack `-5` MDef/RDef for 1 turn, doubled on headshots); removes Poleflail adjacency penalties. |
| **Hammer Mastery** | Retains `+33%` Destroy/Demolish Armor, `+5%` Shatter hit, no Polehammer adjacency penalty. *Added:* Destroy/Demolish Armor inflict **Dented Armor** (`-10%` MAtk/RAtk, `-20%` damage vs. armor with `≥ 210` max durability); 2H hammers unlock **Pummel** (Staggers, knocks back, and steps in). |
| **Mace Mastery** | Retains 100% Stun on Knock Out/Knock Over/Strike Down. *Added:* grants **Bear Down** (`+15%` headshot chance and `-33%` injury threshold vs. Rattled/Stunned/Dazed/Netted/Sleeping/Staggered/Webbed/Rooted foes); removes Polemace adjacency penalties. |
| **Polearm Mastery** | Retains no polearm adjacency penalty. *Changed:* 6 → 5 AP reduction applies to *any* 2H weapon skill with 2-tile range and 6 base AP. *Added:* grants **Bolster** (attacking while not engaged triggers a positive morale check for adjacent non-fleeing company allies). |
| **Spear Mastery** | Retains persistent Spearwall and no Spetum/Warfork adjacency penalty. *Added:* starting your turn with a spear equipped makes your first piercing spear attack cost `0` AP and `50%` less Fatigue (lost on weapon swap, moving with 2H spear, or moving > 1 tile with 1H spear). |
| **Sword Mastery** | Retains Riposte/Split/Swing bonuses and halved Gash injury threshold. *Added:* unlocks **Passing Step** (after a cutting hit with a 2H or double-gripped sword, move 1 tile adjacent to an enemy ignoring ZoC). |
| **Throwing Mastery** | Retains `+30%` (2 tiles) and `+20%` (3 tiles) damage. *Added:* hits apply debuffs by damage type—Piercing (`50%` *Arrow to the Knee*), Cutting (`100%` *Overwhelmed*), Blunt (`50%` Stagger, or `100%` Stun if already Staggered). |

---

## Reworked Non-Mastery Vanilla Perks

| Perk | Changes from Vanilla |
| --- | --- |
| **Adrenaline** | While active, you cannot receive and are unaffected by temporary injuries. |
| **Battle Flow** | Now available to players in perk trees (`Agile` T7); Fatigue recovered on kill (1/turn) adjusted from `15%` to `10%` of base Max Fatigue. |
| **Battle Forged** | Also grants `+1` Offensive Reach Ignore per `300` current combined armor durability (max `+2`). Mutually exclusive with *Nimble* and *Poise*. |
| **Bullseye** | Against targets **not** in cover, grants `+10%` armor penetration with Bows and `+20%` with other ranged weapons (retains cover penalty reduction from 75% to 50%). |
| **Coup de Grace (Executioner)** | Now also deals `+20%` damage against Sleeping, Stunned, Netted, Webbed, or Rooted targets (in addition to injured ones). |
| **Duelist** | Works on 1-range non-AoE melee attacks (plus *Lunge*) from weapons whose primary attack costs `≤ 4` Base AP: grants `+25%` armor pen (1H), `+35%` (1H + shield), or `+15%` (2H). Shields also negate target Reach Advantage when attacking. |
| **Fearsome** | Always lowers morale-check threshold to `1` HP damage and inflicts a flat `20%` of Resolve penalty. |
| **Footwork** | Also unlocks **Sprint** (`0` AP, `10` Fat; `-1` movement AP/tile at `1.5×` Fatigue cost until using a skill, waiting, or ending turn). |
| **Gifted** | Marked non-refundable (`IsRefundable = false`). |
| **Hold Out (Resilient)** | Also halves the effects of Reforged's stacking **Bleeding** (`0.5×`). |
| **Inspiring Presence** | Reworked into a Banner perk (`Leadership` T7): adjacent company allies starting their turn engaged (or next to an engaged ally) gain `+3` AP. |
| **Lone Wolf** | Condition changed from "no allies within 3 tiles" to "no adjacent allies and at most 1 ally within 2 tiles". |
| **Nimble** | Reduces HP damage by `50%` and armor damage by `25%`; weight threshold scales with `15%` of base Max Fatigue (min 15, unaffected by *Brawny*). Grants `+1` Offensive Reach Ignore vs. lower-Initiative targets. Mutually exclusive with *Poise* and *Battle Forged*. |
| **Nine Lives** | Displays as a visible status icon while unspent and hides once triggered. |
| **Overwhelm** | *Overwhelmed* (`-10%` MAtk/RAtk) is now capped at `7` stacks (`-70%`). |
| **Quick Hands** | Cannot free-swap shields or swap directly between two 2H melee weapons; does not stack with other free-swap effects. |
| **Recover** | Sets AP to `0` and ends turn immediately; cannot be used after moving or using another skill that turn. |
| **Rotation** | Fatigue cost reduced from `25` to `20`. |
| **Shield Expert** | No longer halves shield durability damage; missed attacks against you no longer build Fatigue; halves max-fatigue shield defense decay (to `25%`); unlocks **Cover Ally** on non-buckler shields. |
| **Student** | Marked non-refundable (`IsRefundable = false`). |
| **Taunt** | On adjacent targets, also reduces MDef and RDef by `20%` of your current Resolve (cannot target already-taunted foes). |

*(Vanilla perks such as Anticipation, Backstabber, Bags and Belts, Brawny, Colossus, Crippling Strikes, Dodge, Fast Adaption, Fortified Mind, Head Hunter, Indomitable, Killing Frenzy, Pathfinder, Rally the Troops, Relentless, Steel Brow, and Underdog retain their core vanilla mechanics with updated tooltips/icons or bug fixes.)*

---

## See Also
- [[Dynamic Perks System]]
- [[Perk Groups Weapon Armor and Style]]
- [[Perk Groups Background Shared and Special]]
- [[Reach System]]
