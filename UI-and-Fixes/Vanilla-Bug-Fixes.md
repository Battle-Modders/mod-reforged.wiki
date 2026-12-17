# Vanilla Bug Fixes

In addition to new features and balance changes, Reforged fixes numerous bugs and oversights present in vanilla Battle Brothers.

---

## Combat & Skills

- **Armor Upgrades `onCombatStarted()` Never Called:** Vanilla never invoked `onCombatStarted()` on armor attachments/upgrades. Reforged forwards the call from `armor.onCombatStarted()`, ensuring combat-start upgrade effects initialize properly.
- **Goblin Wolfrider `wolf_bite` Damage & AoO Bugs:** In vanilla, `wolf_bite` applied its damage modifier passively in `onUpdate()`, accidentally granting bite damage to *all* of a Wolfrider's weapon attacks until it bit, and its first Attack of Opportunity (even with Spearwall) defaulted to `wolf_bite`. Reforged scopes bite damage strictly to `wolf_bite` and prioritizes weapon AoOs.
- **Line Breaker Ledge Knockback & Root Check:** Fixes `line_breaker` failing to knock targets down elevation ledges, and properly prevents using Line Breaker while Rooted.
- **Pathfinder Movement Costs Not Reverted:** Removing the *Pathfinder* perk now restores the actor's original AP, Fatigue, and elevation movement costs.
- **Undead With Heavy Armor Unable to Move:** Undead unaffected by Fatigue (`FatigueEffectMult = 0`) previously had heavy armor fatigue penalties subtracted from their max Fatigue, potentially dropping it too low to move. Reforged calculates their max Fatigue from base stamina.
- **Negative Stat Multiplier Math & Float Rounding:** Fixes `CharacterProperties` dividing by zero when a multiplier is `0`, inverting/doubling penalties on negative stats, and losing 1 point to float precision errors (e.g., `120 × 1.05 = 125.9999` flooring to `125`).
- **Lute Double-Grip Flag:** Removes `IsDoubleGrippable = true` from the two-handed Lute.
- **Weapon Value Division by Zero:** Guards `weapon.getValue()` when `ConditionMax == 0`.
- **Accessory Stamina Modifier:** Properly applies equipped accessory `StaminaModifier` in `onUpdateProperties()` (without double-counting bagged items) and fixes unleashable accessory tooltips.
- **Non-Targeted Skills With `MinRange = 1`:** Forces `MinRange = 0, MaxRange = 0` on non-targeted skills (such as *Drums of War*) so self-targeting/previewing never gets stuck.
- **Misleading Skill Damage/Injury Flags:** Removes injury tables from `disarm_skill` (which deals no damage) and sets `DamageArmorMult = 0` on `ghastly_touch` and `nightmare_skill` so tooltips don't display bogus armor damage.
- **Missing `return_favor_effect`:** Implements `scripts/skills/effects/return_favor_effect.nut`, which vanilla code references but never shipped.
- **Player Avatar Trait Exclusions:** Adds incompatible traits (*Survivor*, *Greedy*, *Loyal*, *Disloyal*) to `player_character_trait.m.Excluded`.

---

## AI & Tactical Execution

- **AI Acting on Stale State (`AIAgentFixes`):** Vanilla evaluates AI behaviors across frames and resets state before delayed events, teleports, or swaps complete, causing invalid actions or crashes if units move, die, or lose weapons mid-evaluation. Reforged snapshots actor state, blocks AI execution while virtual events or movement are active, and invalidates stale evaluations automatically.
- **`switchEntities` Callbacks Never Firing in Fog of War (`onAnySkillExecutedFully`):** Native `switchEntities` callbacks fail to trigger outside player vision; Reforged triggers them manually on movement finish and prevents overlapping skill executions before delayed callbacks finish.
- **Vampire Darkflight Group Logic:** Fixes `vampire_agent` checking hardcoded `EntityType.Vampire` instead of `actives.darkflight`, preventing vampires from waiting endlessly alongside Vampire Lords.
- **Flurry Wasting Attacks on Dying Targets:** Removes dead or unattackable targets from the queue mid-flurry so remaining attacks redirect to living adjacent targets.
- **Line Breaker at High Combat Speeds:** Schedules `onFollow` with a virtual delay when combat speed exceeds `2×`, preventing broken follow-throughs.

---

## Campaign & World

- **Noble House Layout #1 Skipped:** Vanilla `createNobleHouses()` rolled `Math.rand(2, 10)`, making Noble House layout #1 (the castle-helmet house) unreachable. Reforged restores `1`–`10`.
- **Scenarios Without an Intro Event Locking Up:** Calls `setAutoPause(false)` after `startNewCampaign()` so origins without an intro event don't freeze on start.
- **Player Avatar Selected by Departure/Harmful Events:** Prevents *Bastard Assassin*, *Killer vs Others*, *Lawmen After Criminal*, *Sellsword Gets Better Deal*, *Wild Dog Sounds*, and *Disowned Noble Welcomed Back* from targeting the player avatar.
- **Hostile Town Entry & Port Travel Contract `m.Home`:** Guards settlement contract initialization with `isEnterable()` and ensures `LastEnteredTown` is set during port arrival.
- **Decisive Battle `m.WarcampTile` Save/Load Loss:** Serializes and restores `m.WarcampTile` coordinates across saves.
- **Caravan Escort Travel-Days Estimate:** Calculates offered caravan travel time using road caravan speed (`0.6×`) instead of full party speed.

---

## UI & Tooltips

- **`"TODO"` Descriptions in Vanilla:** Replaces placeholder `"TODO"` strings in *Berserker Rage* and *Lindwurm*, *Spider*, and *Vampire* racial skills with proper descriptions and tooltips.
- **Duplicate Skill Names & Tooltip IDs:** Renames Lindwurm's duplicate `"Tail Slam"` variants to `"Tail Thresh"` and `"Tail Split"`, and fixes duplicate tooltip entry IDs in `lunge_skill` and `throw_smoke_bomb_skill`.
- **Wrong & Missing Icons / Descriptions:** Fixes incorrect vanilla icons (*Spear Mastery*, *Warcry*, *Raise Undead*, *Insects*, *Backstabber*, *Crippling Strikes*, *Gifted*, *Recover*, *Underdog*, *Alp Teleport*, and dual-weapon Flesh Golem attacks), auto-generates missing `_sw` disabled icons, and adds missing descriptions/tooltips to 40+ vanilla enemy skills and effects.
- **Swallowed Whole Overwriting Skill Name:** Stores the swallowed brother's name separately and formats the effect cleanly as `Full Belly (<Name>)`.
- **Crash Guards:** Prevents crashes when querying ground-item tooltips during *Rotation* (actor temporarily off-tile) or querying tooltips of skills without a container.
- **Cart Upgrade Crown Refresh & Minor Fixes:** Immediately refreshes topbar crowns when buying campfire cart upgrades, strips empty ambition icons before passing to JS, and fixes the `"rivetted"` typo in Footman Armor.

---

## Visuals

- **Zombie Hair & Beard Corpse Layering:** Fixes vanilla zombie hair and beard brushes spawning behind the head on corpses and decapitated heads (via corrected layer ordering on Barrowkin/Draugr corpse brushes).

---

## See Also
- [[Combat and Gameplay Mechanics]]
- [[UI Tooltips and QoL]]
- [[Mod Settings and Keybinds]]
