# Combat and Gameplay Mechanics

Beyond the [[Reach System]] and [[Dynamic Perks System]], Reforged overhauls several core Battle Brothers combat, progression, and survivability rules.

---

## Damage-Based XP & Loot Drops

### Proportional XP Distribution
Reforged replaces vanilla's "last-hit gets the killer bonus" system with **damage-based XP tracking**:
- Every point of armor and hitpoint damage dealt to an enemy is recorded per faction and per brother.
- On death, the player faction earns XP proportional to its share of total damage dealt to that enemy:
  - **20% (`XPForKillerPct`)** is distributed among the brothers who damaged the enemy, proportional to each brother's share of player-faction damage.
  - **80%** is split evenly across the company (excluding brothers with `IsAllyXPBlocked`).
- Damage dealt by **Player Animals** (e.g., Wardogs) contributes to the 80% company pool (with no killer pool).

### 50% Damage Loot Rule
- Hostile enemies only drop normal player loot if the **Player + Player Animals** factions dealt at least **50%** of total damage to that enemy.
- Player brothers **always** drop their gear on death, and weapons last equipped by the player always drop. Allied NPCs never drop loot.

<p align="center">
  [[/assets/images/Loot-Rework.png]]<br>
  <em>Damage-based loot and XP attribution</em>
</p>

---

## Direct Damage Limiter

Armor-ignoring (direct) damage on attacks with base direct damage `< 100%` is capped at **95%** per hit:
- Any calculated direct damage **above 95%** is converted into a **chance to ignore 100% of armor** (`1%` chance per `1%` over `95%`, up to a maximum `95%` chance at `190%+` direct damage).
- If the roll fails, direct damage is capped at `95%`.

---

## Morale Overhaul

- **Directional Morale Modifiers:** Perks and effects can independently modify positive morale checks (`PositiveMoraleCheckBravery*`) and negative morale checks (`NegativeMoraleCheckBravery*`).
- **XP-Ratio Scaling:** Morale checks triggered by an ally or enemy dying (or an ally fleeing) scale with the ratio `Victim XP / Checking Actor XP`, so losing a high-value elite hurts more than losing a weak unit—and weak units react more strongly to elites dying.
- **Allied-Kill Requirement:** Enemy deaths only trigger a positive morale check if the killer belongs to an **allied faction** (third-party kills in 3-way fights do not boost your morale).
- **Ally Fleeing Safety in Numbers:** When an ally flees, each other non-fleeing ally on the battlefield grants `+1` Resolve to the morale check.

---

## Injuries & Undead Injuries

### Weighted Injury Selection
Instead of vanilla's uniform random roll among eligible injuries, Reforged weights injuries by how close their threshold is to the damage percentage dealt:
- `weight = (injuryThreshold / damagePct)^(4 × damagePct)`
- Heavier hits are substantially more likely to inflict severe, high-threshold injuries rather than minor scratches.

### Undead Injuries & Fatigue Fix
- **Wiedergangers (Zombies) and Skeletons** can now receive temporary injuries, with a `+33%` higher injury threshold (`ThresholdToReceiveInjuryMult × 1.33`).
- Biologically inapplicable injuries are excluded automatically:
  - **All Undead** are immune to breathing, bleeding-vessel, organ, and heat/face injuries (e.g., *Cut Artery*, *Pierced Lung*, *Broken Nose*, *Heat Stroke*).
  - **Skeletons** are additionally immune to flesh, muscle, sinew, and burn injuries (e.g., *Cut Arm Sinew*, *Burnt Face*, *Deep Chest Cut*).
- **Undead Fatigue Fix:** Undead with `FatigueEffectMult = 0` (such as Wiedergangers) calculate Max Fatigue from Base Properties so heavy armor never reduces their stamina below playable levels.

<p align="center">
  [[/assets/dev-diary-15/injured-undead.jpg]]<br>
  <em>Undead receiving context-appropriate temporary injuries</em>
</p>

---

## Shields, Armor & Tactical Rules

- **Shield Defense Decay with Fatigue:** Outside of **Shieldwall**, a shield's Melee and Ranged Defense scale down linearly as the wielder accumulates Fatigue:
  - **Default:** Down to **50%** at 100% Fatigue (`1 − 0.5 × FatiguePct`).
  - **With Shield Expert:** Down to **75%** at 100% Fatigue (`1 − 0.25 × FatiguePct`).
  - **During Shieldwall:** Always **100%** (no decay).
- **Shield Expert Rework:** No longer halves durability damage taken by shields (shield durabilities across the board are increased instead). Still grants `+25%` shield defense, halves fatigue decay, refunds fatigue on missed enemy attacks, and unlocks **Cover Ally**.
- **Encumbrance:** Brothers wearing heavy armor (`Head + Body Fatigue penalty ≤ -20`) whose remaining usable Max Fatigue drops below `50` suffer escalating **Encumbrance** tiers:
  - `< 50` Fat: `+1` Fatigue/turn
  - `< 40` Fat: `+2` Fatigue/turn, `+1` move Fatigue/tile
  - `< 30` Fat: `+2` Fatigue/turn, `+3` move Fatigue/tile
  - `< 20` Fat: `+3` Fatigue/turn, `+3` move Fatigue/tile
- **Naked Penalty:** Fighting without body armor halves Resolve (`0.5×`), except for *Wildmen* and *Barbarians*.
- **Free Dagger Swap:** Once per turn, swapping **to or from** any non-hybrid **Dagger** costs `0` AP.
- **Auto-End Turn Threshold:** Lowered from `2` AP to `1` AP (`AutoEndTurnBelowAP = 1`) so brothers with 1 AP remaining can still act (e.g., free/1-AP actions or Wait).
- **Bleeding Rework:** Bleeding is now a stacking effect (no fixed 2-turn expiry) that deals damage equal to its stacks per turn (split into chunks of 10), reduces Initiative and Resolve by up to `50%` based on `2 × Stacks / Current HP` (halved by *Hold Out*), and triggers a negative morale check if `≥ 3` stacks are applied in one turn (`6` with *Hold Out*).
- **Throw Net:** Costs `5` AP (up from `4`), `MaxRange = 2` (down from `3`), and cannot target `Reach ≥ 9` or root-immune units.
- **Fire Tile Damage:** Uses the `Burning` damage type (`15–30` HP × fire mult, `15–30` armor, `10%` direct) without vanilla's hidden extra multipliers.
- **Defense Soft Cap & Negative Stat Math:** Melee/Ranged Defense above `50` continues to count at `0.5×` (now documented directly in tooltips). Negative stat multipliers are fixed so penalties no longer invert or divide by zero, and floating-point rounding errors (e.g., `120 × 1.05` flooring to `125`) are eliminated.

<p align="center">
  [[/assets/images/Encumbrance.png]] [[/assets/dev-diary-15/naked-effect-tooltip.jpg]] [[/assets/dev-diary-15/free-dagger-swap.jpg]]<br>
  <em>Encumbrance, Naked penalty, and Free Dagger Swap tooltips</em>
</p>

---

## Leveling, Veteran Perks & Talents

- **Uncapped Leveling:** Character levels are uncapped beyond Level 33, with XP per level scaling by `4,000 + 1,000 × (Level − 12)`.
- **Veteran Perk Points:** Beyond Level 11, brothers gain **+1 bonus perk point every 4 veteran levels** (Levels 15, 19, 23, 27, …).
- **2-Star Talent Variance:** Half of a recruit's pre-rolled level-ups in a 2-star attribute vary randomly by `-1` or `+1`, making 2-star rolls slightly less uniform while preserving the same average.
- **Max Starting Traits:** Capped at `2`.

---

## See Also
- [[Reach System]]
- [[Dynamic Perks System]]
- [[Perks Overview and Vanilla Changes]]
- [[Equipment and Items]]
- [[Vanilla Bug Fixes]]
