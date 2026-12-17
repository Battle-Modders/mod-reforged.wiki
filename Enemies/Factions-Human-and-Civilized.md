# Factions: Human and Civilized

All human enemies start with **Recover** (`recover_skill`), base **Reach 2**, standardized `15` Fatigue Recovery on higher tiers, and weapon-matching Reforged perk groups on spawn (replacing vanilla's hidden `IsSpecializedIn*` flags and day-based stat bumps).

---

## Brigands / Bandits

Every Brigand carries **Bully** (`+10%` melee damage per step of morale advantage over the target). Melee Brigands are organized into **three distinct progression lines**—**Balanced**, **Tough**, and **Fast**—alongside expanded ranged and boss tiers:

| Line / Role | Tier 1 | Tier 2 | Tier 3 | Tier 4 |
| --- | --- | --- | --- | --- |
| **Balanced** | Brigand Thug | **Brigand Pillager** *(New)* | Brigand Raider | **Brigand Marauder** *(New)* |
| **Tough (2H Bruisers)** | **Brigand Thug (Tough)** *(New)* | **Brigand Pillager (Tough)** *(New)* | **Brigand Raider (Tough)** *(New)* | **Brigand Marauder (Tough)** *(New)* |
| **Fast (Skirmishers)** | — | **Brigand Vandal** *(New)* | **Brigand Outlaw** *(New)* | **Brigand Highwayman** *(New)* |
| **Ranged** | Brigand Poacher | Brigand Marksman | **Brigand Sharpshooter** *(New)* | — |
| **Leaders** | — | — | Brigand Leader | **Robber Baron** *(New)* |

- **Balanced Line:** Standard versatile brigands gaining *Quick Hands*, *Rotation*, weapon perks, and *Shield Expert* / *Duelist* / *Formidable Approach* at higher tiers (`Marauder` wears 150–190 armor).
- **Tough Line (`Bandit Tough` AI):** Aggressive, headlong brawlers with high HP (`90 → 150`) and low MDef/Init. All have **Survival Instinct**; Tiers 2–4 gain **Huge** (`+1` Reach); Raiders/Marauders gain **Formidable Approach** and heavy 2H weapons.
- **Fast Line (`Bandit Fast` AI):** High-Initiative flankers targeting fleeing/ranged units with daggers, spears/polearms, offhand **Throwing Nets**, and bagged throwing weapons. Progress through *Dodge*, *Relentless*, *Ghostlike*, *Footwork*, *Pathfinder*, *Skirmisher*, *Angler*, *Double Strike*, *Duelist*, and *Opportunist*.
- **Ranged:** **Brigand Sharpshooter** adds *Bullseye*, *Pathfinder*, and full bow/crossbow perks (`70` RAtk, `15` RDef).
- **Leaders (`Bandit Leader` AI):** **Brigand Leader** gains *Battle Forged*, *Onslaught*, *Inspiring Presence*, 1-AP *Rally*, and full weapon perks. **Robber Baron** (`500` XP, 260–300 armor) adds *Battle Fervor*, *Decisive*, *Unstoppable*, and *Blitzkrieg* (Champions add *Hold Out*).

<p align="center">
  [[/assets/images/UnitBlock-BanditBalanced.png]] [[/assets/images/UnitBlock-BanditTough.png]]<br>
  [[/assets/images/UnitBlock-BanditFast.png]] [[/assets/images/UnitBlock-BanditRanged.png]] [[/assets/images/UnitBlock-BanditLeader.png]]<br>
  <em>Brigand Balanced, Tough, Fast, Ranged, and Leader progression lines</em>
</p>

---

## Noble Houses

Reforged adds **10 new Noble House units** and reworks the vanilla roster (renaming vanilla *Arbalester* to **Crossbowman** so the heavy tier takes the **Arbalester** title):

| Unit | Status | Role & Signature Kit |
| --- | :---: | --- |
| **Footman** | Reworked | Frontline shield-bearer: *Battle Forged*, *Exploit Opening*, *Fast Adaption*, *Rotation*, *Shield Expert*, 4 weapon perks. |
| **Heavy Footman** | **New** | Upgraded heavy frontliner adding **Rebuke** and **The Rush of Battle**. |
| **Billman** | Reworked | Backline polearm (*Battle Forged*, *Rotation*, weapon mastery). |
| **Halberdier** | **New** | Heavy backline polearm (Halberd, Polehammer, Voulge): *Battle Forged*, *Rotation*, *Skirmisher*, *Polearm Mastery*, *Long Reach*, *Follow Up*. |
| **Crossbowman** | Renamed | Light ranged (Crossbow): *Bullseye*, *Rotation*, *Through the Ranks*, 4 crossbow perks. |
| **Arbalester** | **New** | Heavy ranged (Heavy Crossbow + Rondel Dagger): *Bullseye*, **Entrenched**, *Rotation*, *Through the Ranks*, full crossbow perks. |
| **Zweihander** | Reworked | Elite 2H Greatsword (now **Champion-eligible**): *Battle Forged*, *Coup de Grace*, *Footwork*, *Overwhelm*, *Skirmisher*, *Sweeping Strikes*, *The Rush of Battle* (Champions add *Formidable Approach*). |
| **Man at Arms** | **New** | Elite 2H heavy melee (Greataxe, Kriegsmesser, Longsword, Swordstaff, 2H Mace/Flail; Champion-eligible): *Battle Forged*, *Finesse*, *Pattern Recognition*, *Rotation*, *Duelist*/*Formidable Approach* (Champions add *Rebuke*). |
| **Fencer** | **New** | Nimble high-Initiative duelist (Fencing Sword or Estoc; Champion-eligible): *Dodge*, *Duelist*, *Fencer*, *Footwork*, *Nimble*, *Pathfinder*, *Relentless*, *The Rush of Battle*. |
| **Sergeant** | Reworked | Nimble officer: *Captain*, *Duelist*, *Nimble*, *Hold Out*, *Steel Brow*, **Onslaught**, **Hold Steady**. |
| **Marshal** | **New** | Heavy elite officer (`160` HP, `90` MAtk, `30` MDef): *Poise*, *Decisive*, *Finesse*, **Blitzkrieg**, **Onslaught**, **Hold Steady**, **Shield Sergeant**. |
| **Standard Bearer** | Reworked | Backline banner carrier with *Inspiring Presence* and *Rally the Troops*. |
| **Herald** | **New** | High-tier banner officer spawning with **2 Herald's Bodyguards**: *Inspiring Presence*, *Rally*, *Exude Confidence*, **Command**. |
| **Herald's Bodyguard** | **New** | Protects the Herald (*Bodyguard* VIP AI): *Battle Forged*, *Finesse*, *Skirmisher*, *Vigilant*; Longsword (*Duelist*, *Double Strike*, *Pattern Recognition*, *Grappler*) or Poleaxe (**Guard's Repel**). |
| **Knight** | Reworked | Heavy noble leader spawning with **1 Squire**: *Battle Forged*, *Battle Fervor*, *Exude Confidence*, **Mentor** (1 student), *Pattern Recognition*, *Shield Expert* (Champions add *Man of Steel*). |
| **Anointed Knight** | **New** | Apex noble boss (`150` HP, `100` MAtk, `600` XP) spawning with **2 Squires**: Knight kit + *Finesse*, *Rebuke*, **Mentor (2 students)** (Champions add *Decisive*, *Exploit Opening*, *Man of Steel*). |
| **Squire** | **New** | Knight's retinue: *Battle Forged*, *Shield Expert*, *The Rush of Battle*, **Mentor's Presence** (`+10` MAtk/MDef, `+20` Resolve, Confident every turn, guards Mentor; loses 2 morale states if Mentor dies). |

<p align="center">
  [[/assets/images/UnitBlock-NobleFrontline.png]] [[/assets/images/UnitBlock-NobleBackline.png]] [[/assets/images/UnitBlock-NobleRanged.png]]<br>
  [[/assets/images/UnitBlock-NobleElite.png]] [[/assets/images/UnitBlock-NobleOfficer.png]] [[/assets/images/UnitBlock-NobleLeader.png]] [[/assets/images/UnitBlock-NobleSupport.png]]<br>
  <em>Noble House Frontline, Backline, Ranged, Elite, Officer, Leader, and Support lines</em>
</p>

---

## Barbarians, Southern City-States & Nomads

### Barbarians
- Nearly all Barbarians gain **Survival Instinct**; Reavers, Chosen, Kings, and Madmen gain **Vigorous Assault**; Kings and Madmen gain **Menacing**, **Feral Rage**, and **Savage Strength**.
- **Barbarian King** (`200` HP, `90` MAtk, `625` XP) gains *Battle Forged*, *Berserk*, *Adrenaline*, *Calculated Strikes*, *Exude Confidence*, *Feral Rage*, *Menacing*, *Savage Strength*, *Survival Instinct*, *Vigorous Assault*, and full weapon perks.

### Southern City-States
- **Conscripts:** Frontline gains *Phalanx*, *Dodge*, *Nimble*, *Backstabber*, *Quick Hands*, *Rotation*; Polearm variant loses *Dodge* for *Polearm Mastery* + *Long Reach* / *Leverage*.
- **Gunner:** Ranged Defense raised to `25`; gains *Overwhelm*, *Fearsome*, *Crossbow Mastery*, *Rotation*, *Through the Ranks*.
- **Officer:** Reworked into a tactical commander with *Blitzkrieg*, *Onslaught*, *Hold Steady*, *Shield Sergeant*, *Battle Fervor*, *Exude Confidence*, *Inspiring Presence*, 1-AP *Rally*, and *Phalanx*/*Shield Expert*.
- **Gladiator & Assassin:** Gladiators gain *Poise*, *Survival Instinct*, *The Rush of Battle*, and full weapon perks; Assassins (`150` Init) gain *Double Strike*, *Ghostlike*, unrestricted *Passing Step*, *Nimble*, and *Duelist*.
- **Southern Slave:** Gains *Strength in Numbers*.

### Nomads
- **Cutthroats & Outlaws:** Start with *Dodge* unconditionally (no day scaling) plus 3–4 weapon perks; **Slingers** gain *Calculated Strikes*.
- **Nomad Leader:** Gains *Onslaught*, *Hold Steady*, *Shield Sergeant*, *Skirmisher*, 1-AP *Rally*, *Line Breaker*, and *Shield Expert* (Champions add *Battle Flow* and *Unstoppable*).
- **Blade Dancer:** `50` MDef, *Battle Flow*, *Nimble*, *Dodge*, *Footwork*, *Relentless*, unrestricted *Passing Step*, plus weapon-specific perks (Shamshir → *Duelist* + Champion *Blade Dancer*; Swordlance → *Finesse* + *Sweeping Strikes*; Voulge → *Polearm Mastery* + *Combo*).
- **Desert Stalker & Executioner:** Stalker reaches `40` RDef with *Small Target*; Executioner (`170` HP) gains *Calculated Strikes*, *Fearsome*, *Menacing*, *Skirmisher*, and *Survival Instinct*.

---

## Independents, Militia & Mercenaries

- **Swordmaster (5-Variant Rework):** Base MDef adjusted to `60` (`80` HP, `130` Init) with shared *Battle Flow*, *Dodge*, *Finesse*, *Footwork*, *Overwhelm*, and Sword perks, rolling **1 of 5 distinct Swordmaster styles**:
  1. **Blade Dancer** *(Light/Medium)* — *Blade Dancer*, *Duelist*, *Exploit Opening*.
  2. **Metzger** *(Light/Medium, Shamshir + Shield)* — *Metzger* (Cleaver perks + Bleed + Decapitate), *Duelist*, *Rebuke*.
  3. **Reaper** *(Medium, 2H)* — *Reaper* (discounted AoE), *Death Dealer*, *Sweeping Strikes*.
  4. **Precise** *(Light, Fencing/Estoc)* — *Precise*, *Fencer*.
  5. **Versatile** *(Medium, Greatsword)* — *Versatile Swordsman* (3 stances), *Formidable Approach*, *Rotation*, *Underdog*.
- **Militia & Caravan Guards:** All Militia gain **Strength in Numbers** and **Phalanx** (with shields); **Militia Captains** gain *Onslaught*, *Hold Steady*, *Shield Sergeant*, and *Exude Confidence*.
- **Hedge Knight / Oathbringer / Master Archer / Mercenaries:** Hedge Knights add *Battle Fervor*, *Bully*, *Bulwark*, *Menacing*, *Savage Strength*, *Survival Instinct* (Champions add *Man of Steel*). Oathbringers lose *Fearsome* and gain *Lone Wolf*, *Skirmisher*, *Pattern Recognition*, *Vigorous Assault*. Master Archers (`90` RAtk, `45` RDef) gain *Battle Flow*, *Finesse*, *Nimble*, and full ranged perks.

---

## See Also
- [[Enemies Overview]]
- [[Factions Undead and Barrowkin]]
- [[Factions Greenskins and Beasts]]
- [[Dynamic Spawns and World Scaling]]
