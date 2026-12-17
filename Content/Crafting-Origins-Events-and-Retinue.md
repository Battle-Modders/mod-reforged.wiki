# Crafting, Origins, Events and Retinue

Reforged expands the campaign layer with new Taxidermist recipes, three new Origins (plus Dynamic Perks updates to vanilla origins), new events and legendary tavern rumors, and Retinue/Ambition improvements.

---

## Crafting

### New Taxidermist Blueprints

| Icon | Crafted Item | Yield | Cost | Ingredients |
| :---: | --- | :---: | :---: | --- |
| [[/assets/images/items/consumables/rf_dodge_potion.png]] | **Phantom Draught** | ×1 | 250 crowns | 1× *Geist Tear*, 1× *Hollenhund Bones* |
| [[/assets/images/items/consumables/rf_warmth_potion_item.png]] | **Fireblood Tonic** | ×1 | 250 crowns | 1× *Sulfurous Rocks*, 1× *Serpent Skin*, 1× *Hollenhund Bones* |
| [[/assets/images/items/consumables/rf_grave_chill_bomb_01.png]] | **Gravedust Pot** | **×2** | 50 crowns | 1× *Hollenhund Bones*, 1× *Petrified Scream*, 1× *Glistening Scales* |

### Vanilla Crafting Changes
- **Double Bomb & Flask Yields:** **Acid Flask**, **Daze Bomb**, **Fire Bomb**, and **Smoke Bomb** recipes now craft **×2** items per craft.
- **Configurable Blueprint Visibility:** Use `Blueprints Visible When` in [[Mod Settings and Keybinds]] to display recipes `Always`, when `One Ingredient Available` *(default)*, when `All Ingredients Available`, or `Vanilla`.
- **Recipe Hints on Items:** Hovering any item used in a Taxidermist recipe lists what it can craft.

<p align="center">
  [[/assets/dev-diary-15/craftables-list.png]] [[/assets/dev-diary-14-zombie-faction-expansion/all-craftables-tooltip.png]]<br>
  <em>New Taxidermist recipes and craftable-into item tooltips</em>
</p>

---

## Starting Origins

### 3 New Reforged Origins

#### 1. Old Swordmaster *(Difficulty 3)*
- **Avatar & Start:** Begin with a Level-3 **Old Swordmaster** avatar (campaign ends on death) starting with *Old*, *Fencer*, *Duelist*, and all *Sword* + *Swordmaster* perks non-refundable.
- **Equipment & Roster Limits:** Max **12** brothers (**10** in combat). Brothers may only equip **Swords**, **Ranged Weapons**, or the **Banner**. Wildmen and backgrounds with `≥ 8` minimum starting Melee Skill cannot be hired.
- **Training & Prodigal Ward:** Recruits with the *Sword* perk group lose other melee weapon groups and gain the **Swordmaster** group; all recruits gain `+Level` MAtk/MDef/Init/Armor Ignore% with swords and a `10%` chance per level-up to learn a free Sword perk. Talented students (`≥ 100` MAtk, `≥ 45` MDef, Swordmaster group, wielding a sword) near large/military towns can trigger **Prodigal Ward**—dueling an enemy Swordmaster to become a **Renowned Swordmaster** with all Sword perks and permanent stat boosts.
- **Aging, Exhaustion & Quota:** After battles, the avatar suffers **Exhausted** (recovers over `1–3` days). At Days `30`, `60`, `90`, and `120`, aging events strip Swordmaster perks and inflict escalating HP/Fatigue/Initiative penalties. You must maintain at least **5 brothers** (avatar + 4 recruits)—spending `15` total days below 5 ends the campaign.
- **World Scaling & Loot:** Company strength scales at `2.0×` (plus a declining avatar multiplier); *Fountain of Youth* is removed; ~50% of named weapons in standard camps convert into named swords.

#### 2. Random Solo *(Difficulty 3)*
- Start with **1 random hireable-background Avatar** (campaign ends on death) at **Level 4** (`3` unspent perk points & level-ups) with **all existing talent stars upgraded to 3 stars**.

#### 3. Random Trio *(Difficulty 2)*
- Start with **3 random hireable-background brothers** (no avatar loss condition) at **Level 2** (`1` unspent perk point & level-up each) with **all existing talent stars upgraded to 2 stars**.

### Updated Vanilla Origins
- **All Origins:** Starting brothers' Dynamic Perk trees are rebuilt after starting gear is equipped.
- **Anatomists:** Supports modded Anatomist potions dynamically (adds **Potion of Serenity** from *Klagmutters* and updates Research Notes tooltips).
- **Lone Wolf:** Starts with Reforged's **Greatsword** instead of the reworked *Longsword*.
- **Peasant Militia:** All recruits gain access to the **Militia** perk group.
- **Beast Hunters / Northern Raiders / Poachers:** All recruits receive guaranteed Tier-1 access to **Fortified Mind** (*Beast Hunters*), **Adrenaline** (*Raiders*), or **Pathfinder** (*Poachers*).

<p align="center">
  [[/assets/dev-diary-14-zombie-faction-expansion/banshee-potion-tooltip.png]]<br>
  <em>Potion of Serenity (Anatomist potion from Klagmutter)</em>
</p>

---

## Events & Tavern Rumors

- **The Turning of the Oaths (New):** In non-Oathtaker origins, Oathtaker brothers in your company shed their current Oath and take a new random Oath every **15 days**.
- **Barrowkin Location Enter (New):** Custom pre-battle intro event when approaching Barrowkin Barrows, Crypts, or Fanes.
- **Witch Hut Destroyed:** Both outcomes (Leave and Kill) now reward the **Magic Mirror** (`rf_magic_mirror`).
- **King's Guard:** Removes *Promised Potential* on initial recruit and cleanly merges/resets the *King's Guard* dynamic perk tree on transformation.
- **Avatar Protection:** Departure/harmful events (*Bastard Assassin*, *Wild Dog Sounds*, *Disowned Noble Welcomed Back*, *Killer vs Others*, *Lawmen After Criminal*, *Sellsword Gets Better Deal*) can no longer target a player Avatar.
- **Legendary Location Tavern Rumors:** During the first 3 rumors at a tavern, there is a **1-in-7** chance (**1-in-5** with *Bounty Hunter*) to hear a rumor about an undiscovered Legendary Location—either accurate direction/distance/terrain without its name (50%), or its name with potentially inaccurate direction/distance/terrain clues (50%).

<p align="center">
  [[/assets/dev-diary-15/Oathtaker-Event.png]]<br>
  <em>The Turning of the Oaths event in regular origins</em>
</p>

---

## Retinue & Ambitions

- **Drill Sergeant:** Hiring requirements removed (available immediately). XP bonus buffed to **`+40%` at Level 1**, scaling down by **`4%` per level** (down to `0%` at Level 11+).
- **Blacksmith:** Tooltip updated to reflect that player weapons now always drop in Reforged.
- **Agent:** Hiring the Agent immediately initializes open settlement contracts so settlement situation/contract tooltips populate right away.
- **Ambitions:** All 44 ambitions display custom icons on the Ambition selection screen and show their exact **`+X Renown`** reward in tooltips.

---

## See Also
- [[Equipment and Items]]
- [[Backgrounds and Traits]]
- [[Dynamic Perks System]]
- [[UI Tooltips and QoL]]
