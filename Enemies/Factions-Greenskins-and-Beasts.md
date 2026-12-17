# Factions: Greenskins and Beasts

Reforged integrates **Orcs**, **Goblins**, **Beasts**, and **Legendary Monsters** into the [[Reach System]], adds racial traits and Reforged perks across the board, and introduces new mechanics such as resurrectable Orc corpses and Sapling Root attacks.

---

## Greenskins

### Orcs
- **Orc Racial:** `+25%` Injury Threshold (`ThresholdToReceiveInjuryMult × 1.25`).
- **Base Reach:** `3` for Orc Young, Berserkers, and Warriors; `4` for Orc Warlords.
- **Resurrectable Corpses:** All Orcs now leave resurrectable corpses (unless killed via Decapitation or Smashed) that Necromancers can raise as **Wiederganger Orcs** (see [[Factions Undead and Barrowkin]]).
- **New Weapon — Skull Crusher:** Heavy 2H Orc Mace (`85–115` dmg, `1.35×` armor dmg, `50%` direct); `20%` spawn chance on Orc Berserkers and `25%` on 2H Orc Warlords.

<p align="center">
  [[/assets/dev-diary-14-zombie-faction-expansion/orc_2h_mace_on_berserker.png]]<br>
  <em>Orc Berserker wielding the Skull Crusher</em>
</p>
- **Unit Changes:**
  - **Orc Young:** Gains *Menacing* and 3 weapon perks (Goblin Falchion removed from pool).
  - **Orc Berserker:** Gains *Menacing*, *Vigorous Assault*, *Survival Instinct*, and 4 weapon perks.
  - **Orc Warrior:** Gains *Menacing* and 3 weapon perks (Champions add *Fearsome*).
  - **Orc Warlord:** `300` HP, `125` Init, `700` XP, `1.35×` damage, Reach `4`, *Menacing*, and full weapon perks (Champions add *Unstoppable*).

### Goblins
- **Goblin Baseline:** Base Reach `1`; all Goblins start with **Footwork** (perk) and **Strength in Numbers** (`+2` MAtk/RAtk/MDef/RDef & `+5` Resolve per adjacent ally), and no longer start with *Anticipation*.
- **Goblin Racial:** **Throw Net** max range increased by `+1` (up to `3` tiles).
- **Goblin Wolfrider:** Visible **"Riding a Wolf"** racial grants `+1` Reach (total `2`) at `+1` AP weapon skill cost; gains *Backstabber*, *Fast Adaption*, *Double Strike*, and 4 weapon perks (with the vanilla `wolf_bite` damage/AoO bugs fixed).
- **Unit Changes:**
  - **Skirmisher:** `20` RDef, *Backstabber*, unrestricted *Passing Step*, weapon perks (Champions swap *Nine Lives* for *Duelist* + full weapon perks).
  - **Ambusher / Overseer / Shaman:** `35` RDef; Ambushers get *Bow Mastery* + *Bullseye* (Champions add *Target Practice* & *Hip Shooter*); Overseers get *Duelist*, *Bullseye*, and Sword + equipped weapon perks.

---

## Beasts, Constructs & Legendary Monsters

### Beast Reach Tiers
- **Reach 3–4 (Small / Light):** Webknecht (`3`), Schrat Sapling (`3`), Small Nachzehrer (`4`), Small Sand Golem (`4`), Wolf / Hyena / Wardog / Warhound / Warwolf (`4`).
- **Reach 5–6 (Medium):** Direwolf (`5`), Lesser Flesh Golem (`5`), Medium Nachzehrer (`6`).
- **Reach 7–8 (Large):** Serpent (`7`), Medium Sand Golem (`7`), Kraken Tentacle (`7`), Large Nachzehrer (`8`), Schrat (`8`).
- **Reach 9–10 (Huge — Net-Immune):** Unhold / Bog Unhold (`9`), Lindwurm Tail (`9`), Greater Flesh Golem (`9`), Frost Unhold (`10`), Large Sand Golem (`10`).
- **Reach 11–13 (Enormous / Gargantuan — Net-Immune):** Ijirok (`11`), Lindwurm Head (`13`).
- **Unaffected by Reach:** Alp, Hexe, Kraken (main body).

### Key Beast & Legendary Changes

| Creature | Reforged Changes & Signature Perks |
| --- | --- |
| **Direwolf / Frenzied Direwolf** | `12` AP, Reach `5`; *Backstabber*, *Battle Flow*, **From All Sides** (Frenzied adds *Dodge*, *Overwhelm*, *Relentless*). |
| **Hyena / Frenzied Hyena** | `14` AP, Reach `4`; *Backstabber*, *Crippling Strikes*, **Sundering Strikes** (Frenzied adds *Dodge*, *Overwhelm*, *Relentless*). |
| **Wardog / Warhound / Warwolf** | Reach `4`, *Pathfinder*, *Steel Brow*. Warwolf buffed (`+10` Resolve, `+5` MAtk/MDef/RDef, `1.15×` damage). |
| **Nachzehrer** | Reach scales by size (`4 → 6 → 8`); Size 1 adds *Deep Cuts*, Size 2 adds *Coup de Grace*, Size 3 adds *Fearsome* & *Menacing*. |
| **Webknecht (Spider)** | Reach `3`, visible racial; *Footwork*, **Strength in Numbers**, unrestricted **Between the Ribs**. |
| **Unholds (All Variants)** | Reach `9` (`10` Frost), MDef lowered `10 → 5`; racial now also **halves Bleeding stacks each turn**; all gain **Rattle**, **Dismantle**, **Formidable Approach**, **Menacing** (Frost adds *Fearsome*). |
| **Schrat & Saplings** | Schrat (Reach `8`) gains **Dent Armor** and **Sapling Harvest** (taking `≥ 10%` max HP in one hit spawns a Sapling). Saplings (Reach `3`, act immediately) gain **Root** (`6` AP, `25` Fat: pins target with *Rooted* and destroys the Sapling; also used by Saplings from player-crafted Schrat shields). |
| **Sand Golems** | Reach scales by size (`4 → 7 → 10`); visible racial; gains **Concussive Strikes** on all attacks. |
| **Lindwurm & Tail** | Reach `13` (Head) / `9` (Tail), MAtk `65`, MDef `5` to balance Reach; Head gains **Formidable Approach** & **Menacing**, Tail gains **Sweeping Strikes**. |
| **Serpent** | Reach `7`, `15` MDef, `+15%` direct damage; *Backstabber*, **From All Sides**, *Relentless*, *Pathfinder*. |
| **Alp / Hexe / Kraken** | Alps & Hexen (`+10` RDef) unaffected by Reach; Kraken Tentacles (Reach `7`) gain *Crippling Strikes*. |
| **Ijirok (Trickster God)** | Reach `11`; gains **Gore ZoC**, **Dent Armor**, and permanent **Return Favor**. |
| **Flesh Golems & Diviners** | Visible *Flesh Golem* racial (`0.7×` injury threshold, `+2` AP/tile move cost). **Lesser** (Reach `5`) gains *Menacing*, *Fearsome*, and 3 weapon-matching perks; **Greater** (Reach `9`) gains *Formidable Approach*, *Menacing*, *Battering Ram*, *Overwhelm*, *Stalwart*. **Fault Finder** gains *Anticipation*; **Grand Diviner** (`35` RDef) gains *Footwork*, *Savage Strength*, *Sweeping Strikes*, and weapon perks. |

<p align="center">
  [[/assets/dev-diary-15/Ijirok-ZoC.png]]<br>
  <em>Ijirok (Trickster God) with Gore ZoC</em>
</p>

---

## See Also
- [[Enemies Overview]]
- [[Reach System]]
- [[Factions Undead and Barrowkin]]
- [[Factions Human and Civilized]]
