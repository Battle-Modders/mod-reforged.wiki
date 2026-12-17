# Factions: Undead and Barrowkin

Reforged introduces a brand-new northern undead faction—the **Barrowkin**—and massively expands both the **Ancient Dead** and **Zombies / Spectral / Vampires** rosters.

---

## New Faction: Barrowkin

Found in **Barrows**, **Crypts**, and mountain **Fanes** in the far north (see [[Dynamic Spawns and World Scaling]]), the Barrowkin are ancient northern undead driven by chilling auras and morale warfare.

### Faction-Wide Mechanics
- **Barrowkin Racial:**
  - **+50% Burning damage taken** (vulnerable to fire).
  - **-10% melee damage taken per morale state** the attacker is below *Steady* (`-10%` Wavering, `-20%` Breaking, `-30%` Fleeing).
  - Immune to Fatigue, Night penalties, Bleeding, Poison, and Morale; can receive undead injuries at `1.33×` threshold.
- **Frostbound (Passive Aura):** Non-Barrowkin enemies starting their turn adjacent suffer `+2` Fatigue; ending their turn adjacent deals **5% of max HP** as direct damage and **heals the Barrowkin for double** that amount (stacks per adjacent Barrowkin; **Fireblood Tonic / Warmth Potion** grants immunity).
- **Core Kit:** All Barrowkin start with **Fearsome**, **Hold Out**, and Human Reach (`2`).

### Barrowkin Roster

<p align="center">
  [[/assets/dev-diary-13-draugr-faction/draugr-units-showcase.png]]<br>
  <em>Barrowkin unit roster showcase</em>
</p>

| Unit | Role | Signature Abilities, Perks & Gear |
| --- | --- | --- |
| **Barrowkin Thrall** *(+ Bodyguard)* | Light frontline | 1H Axes/Cleavers, light shields; tier-3 weapon perks. Bodyguards always carry shields. |
| **Barrowkin Drengr** *(+ Bodyguard)* | Medium frontline / 2H shock | *Battle Forged*, *Vanquisher*, tier-4 weapon perks, plus *Shield Expert + Rebuke* / *Duelist* / *Formidable Approach* by loadout. Uses 1H weapons or 2H Voulges/Battle Axes. |
| **Barrowkin Huskarl** *(+ Bodyguard)* | Heavy frontline | **Unnerving Presence** (adjacent enemies ending turn face a `-10` Resolve morale check), *Battle Forged*, *Vanquisher*, full weapon perks. Uses Ancestral Swords, Barrowkin Battle Axes, or Barrowkin Greataxes. |
| **Barrowkin Hero** *(Champion-eligible)* | Elite 2H boss | **Unnerving Presence**, *Battle Forged*, *Death Dealer*, *Formidable Approach*, *Vanquisher*, full weapon perks. Wields Barrowkin Greataxes (Champions roll Named Barrowkin Bardiche or Named Barrowkin Greatsword). |
| **Barrow Seer** | Backline summoner & hexer | **Ancestral Summons** (raises a Thrall/Drengr/Huskarl from an unspent Barrow map object; 1 use per barrow), **Barrow Chant** (global aura: living enemies cannot become Confident and deal `-15%` damage per morale state below Confident; on Seer's death, each Barrowkin has a `50%` chance to gain **Restless**: `+10%` MAtk, `+50%` Init, *Overwhelm*), **Unnerving Presence**, *Vigilant*; never flees. |

<p align="center">
  [[/assets/dev-diary-13-draugr-faction/barrow-summon-optimized.gif]]<br>
  <em>Barrow Seer casting Ancestral Summons from a Barrow</em>
</p>

---

## Ancient Dead Expansion

### Racial & Roster Rework
- **Skeleton Racial:** Streamlined to `-50%` melee piercing, `-66%` ranged piercing, and `-75%` burning damage taken, plus standard undead immunities and `1.33×` undead injury threshold.
- **Praetorian vs. Honor Guard Split:**
  - Vanilla *Honor Guard* (`SkeletonHeavy`) is renamed **Ancient Praetorian** (no longer Champion-eligible; gains *Calculated Strikes*, *Rotation*, and weapon/loadout perks).
  - **Ancient Honor Guard** *(+ Bodyguard)* is a **new higher-tier elite** that takes over the Champion slot (adds *Rebuke*, *Fearsome*, *Battle Forged*, *Steel Brow*, *Calculated Strikes*, *Rotation*; Champions gain *Menacing* and Named Undead Weapons).
- **Ancient Triarius** *(+ Polearm)*: New elite medium tier bridging Legionaries and Praetorians—frontline carries Ancient Sword + Tower Shield (*Exploit Opening*, *Rebuke*, *Shield Expert*); polearm variant uses Bladed Pike or Warscythe (*Overwhelm* on AoE or *Follow Up* + *Crippling Strikes*).

### Ancient Dead Commanders
Commanders wear a distinctive Ancient Cape, use the formation-anchoring `Skeleton Commander` AI, and project faction-wide command auras to allied skeletons within range:

| Commander | Aura Range & Effect | Signature Loadout & Perks |
| --- | --- | --- |
| **Ancient Decanus** | **4 tiles:** Allied skeletons use **Shieldwall for 0 AP**. | Ancient Sword + Tower Shield; *Phalanx*, *Exploit Opening*, *Rotation*, *Tempo*. |
| **Ancient Centurion** | **6 tiles:** Allied skeletons gain **+30 Initiative**. | Rhomphaia (no shield); *Combo*, *Duelist*, *Crippling Strikes*, *Rotation*. |
| **Ancient Legatus** *(Champion-eligible)* | **8 tiles:** Allied skeletons gain **+10% damage**, **-10% damage taken**, and **+30 Resolve**. | Crypt Cleaver; *Decisive*, *Formidable Approach*, *Vigilant*, *Rotation* (Champions get Named Bladed Pike/Warscythe + *Inspiring Presence*). |

- **Other Ancient Dead Changes:** *Ancient Priests* and *The Conqueror* gain force-enabled **Inspiring Presence** (plus *Cleaver Mastery*, *Exploit Opening*, *Formidable Approach*, *Crippling Strikes*, and *Hold Out* on The Conqueror). *Lorekeeper*, *Mirror Images*, and *Phylacteries* are unaffected by Reach.

<p align="center">
  [[/assets/images/UnitBlock-SkeletonFrontline.png]] [[/assets/images/UnitBlock-SkeletonBackline.png]]<br>
  [[/assets/images/UnitBlock-SkeletonElite.png]] [[/assets/images/UnitBlock-SkeletonLeader.png]]<br>
  <em>Ancient Dead frontline, backline, elite, and commander tiers</em>
</p>

---

## Zombies, Wiederganger Orcs, Spectral & Vampires

### Wiedergangers & Zombies
- **Wiederganger Racial:** All Wiedergangers now inflict **extra Fatigue on hit** (previously Fallen Hero only), raise slain humans, and can receive undead injuries (`1.33×` threshold). Base Wiedergangers gain *Backstabber*, *Overwhelm*, and *Wear Them Down*.
- **Fallen Knight vs. Fallen Hero Split:**
  - Vanilla *Fallen Hero* (`ZombieKnight`) is renamed **Fallen Knight** (mid-high tier, non-Champion, `60%` resurrection chance, *Hold Out* + tier-4 weapon perks).
  - **Fallen Hero** *(+ Bodyguard)* is a **new top-tier elite** that holds the Champion slot and *Restless Dead* achievement: `90%` resurrection chance, **resurrects even on fatalities** (rising as *Headless Fallen Hero* if decapitated), *Battle Forged*, *Fearsome*, *Hold Out*, *Pattern Recognition*, and full weapon perks (Champions gain *Nine Lives*).
- **Wiederganger Orcs (New):** Undead orcs carrying both **Orc** (`+25%` injury threshold) and **Wiederganger** racials, **Zombie Orc Bite** (`25–50` dmg, `+15%` headshot, `70%` armor dmg), *Backstabber*, *Menacing*, *Overwhelm*, and *Wear Them Down*:
  - **Wiederganger Orc Young** *(+ Bodyguard)*, **Wiederganger Orc Berserker** (`350` HP, *Battering Ram*, *Fearsome*, *Hold Out*), **Wiederganger Orc Warrior** *(+ Bodyguard)* (`300` HP, *Stalwart*), and **Wiederganger Orc Warlord** (`600` HP, `90%` resurrection even on fatalities).
- **Necromancer Rework:** Higher Champion chance (`Variant = 10`), gains force-enabled **Inspiring Presence** and **Soul Link** (redirects `40%` of incoming HP damage to an adjacent ally without Soul Link). Necromancer Champions gain *Nine Lives* and **Wither**.
- **Grand Diviner:** Ranged Defense raised to `35`; gains *Footwork*, *Savage Strength*, *Sweeping Strikes*, and weapon perks.

<p align="center">
  [[/assets/dev-diary-14-zombie-faction-expansion/fallen-knight-fallen-hero-showcase.png]]<br>
  <em>Fallen Knight and Fallen Hero showcase</em>
</p>

<p align="center">
  [[/assets/dev-diary-14-zombie-faction-expansion/zombie-orc-showcase.png]]<br>
  <em>Wiederganger Orcs showcase</em>
</p>

### Spectral & Vampires
- **Geist & Ghost Knight:** Visible *Ghost* racial (`+10` MDef/RDef per tile distance, standard spectral immunities), unaffected by Reach; Geists have a `20%` chance to drop **Geist Tear** (crafting ingredient).
- **Klagmutter *(New, Champion-eligible)*:** Spectral elite dropping *Geist Tear* (`3` as Champion). Casts **Wail** (6-tile AoE mental check at `-5` Resolve per tile closer; failing inflicts **Grieving Malaise**: `0.5×` Init, `1.2×` Fatigue built) and is protected by **Whimpering Veil** (melee attackers must pass morale checks per state below Confident, plus 1 extra if afflicted by *Grieving Malaise*, or deal `0` damage). Champions gain *Nine Lives* and *Menacing*.
- **Höllenhund *(New)*:** Fast (`12` AP) spectral skeletal hound (`Medium Beast` Reach) carrying both **Ghost** and **Skeleton** racials; drops *Hollenhund Bones*. Uses **Ethereal Bite** (ignores all armor and inflicts **Grave Chill**: `-15%` MAtk/RAtk/MDef/RDef and `+1` move AP/tile per remaining turn) and **Ethereal Shroud** (living melee attackers dealing HP damage suffer **Numbness**: `0.75×` damage dealt; *Fireblood Tonic* grants immunity).
- **Necrosavants:** Gain **Vampire Bite** (unarmed/disarmed bite), *Head Hunter*, *Sanguinary* (restore 3 AP on cutting cleaver fatalities), weapon perks, and `20%` Signet Ring drop chance.
- **Necrosavant Lord *(New, Champion-eligible)*:** Heavy armored vampire boss wielding a **Great Khopesh** with `3`-AP *Darkflight*, *Terrifying Visage* (HP hits trigger mental morale check → *Horrified*), *Sanguinary*, *Unstoppable*, *Nine Lives*, *Hold Out*, *Head Hunter*, and **Sanguine Curse** (range 7: drains `10` HP/turn to the Lord, `-20%` Max Fatigue, `-3` Fatigue Recovery for 2 turns).

<p align="center">
  [[/assets/dev-diary-14-zombie-faction-expansion/banshee-hollenhund-showcase.png]]<br>
  <em>Klagmutter and Höllenhund showcase</em>
</p>

<p align="center">
  [[/assets/images/UnitBlock-Vampire.png]]<br>
  <em>Necrosavant and Necrosavant Lord progression</em>
</p>

---

## See Also
- [[Enemies Overview]]
- [[Dynamic Spawns and World Scaling]]
- [[Equipment and Items]]
- [[Crafting Origins Events and Retinue]]
