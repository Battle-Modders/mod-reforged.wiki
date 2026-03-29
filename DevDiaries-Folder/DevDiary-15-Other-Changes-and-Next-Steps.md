**Dev Diary #15 - 26-Mar-2026**\
Uberbagel & LordMidas

## Other Changes

### AllyFleeingBraveryModifierPerAlly

### Oathtakers take Oaths - pic
In update 0.7.17 we added an event called "The Turning of the Oaths" for regular origins (i.e. not Oathtakers origin) which triggers every few in-game days and causes Oathtakers present in your company to take a random new oath, discarding their previous one. This should give oathtakers in your company more flavor and personality, true to their name.

### Net Throw Rebalance
In update 0.7.7 we adjusted the balance of Throwing Nets. The Throw Net skill's Action Point cost has been increased from 4 to 5 and its range has been reduced from 3 to 2 tiles. However, the Angler perk now increases the range by 1 tile. Goblins can still throw at 3 tiles distance.

In update 0.7.3 we made huge beasts e.g. Unholds, Lindwurms, Large Ifrits immune to being netted. This applies to any beast who has a base reach of 9 or more.

### Indebted Rebalance - 2 Pics - Opposing Indebted rolls
In update 0.7.17 we removed the Pauper perk group from Indebted to make them different from other low-tier backgrounds. Instead Indebted now have significantly wide attribute min-max attribute rolls in all their attributes which means you can find a really skillful indebted. This is a nod towards the life that this indebted had before being enslaved.

### Bomb and Flask Economy Rebalance
In update 0.5.0 we changed crafting recipes of throwables e.g. Fire Pot etc. to now craft 2 for the price of 1. We also made them about 30% cheaper to purchase. This should make crafting these consumables more competitive.

### Ijirok Rebalance - game art Ijirok
In update 0.7.7 we added a zone of control attack to the Ijirok.

### Free Dagger Swap
In update 0.6.15 we made swapping to/from a non-hybrid dagger a free action once per turn. This is in line with our vision of daggers as functional side-arms for melee characters with another main weapon.

### Brigand and Ancient Dead Names and Tiers
- Regular Bandits are composed of 4 unit blocks (same as before) but the units and their tiers/names within them have changed.
  - Balanced block: Thug -> Pillager -> Raider -> Marauder
  - Tough block: Thug -> Pillager -> Raider -> Marauder (same name as Balanced but different entity design)
  - Fast block: Vandal -> Outlaw -> Highwayman
  - Ranged block: Poacher -> Marksman -> Sharpshooter

- Thug is same tier as vanilla.
- Pillager slightly lower than vanilla Raider.
- Raider is slightly higher than vanilla Raider.
- Marauder is higher than Raider (used to be called Highwayman in the old system).

- Vandal is Pillager tier.
- Outlaw is Raider tier.
- Highwayman is Marauder tier.

- Poacher is placed between Thug and Pillager.
- Marksman is placed between Pillager and Raider.
- Sharpshooter is placed between Raider and Marauder.

Changes to Skeletons:
- Removed Ancient Miles.
- Ancient Palatinus is renamed to Ancient Triarius to better visually separate the name from Ancient Praetorian.

So now we have:
- Frontline: Auxiliary -> Legionary -> Triarius
- Backline: Legionary -> Triarius
- Elite: Praetorian -> Honor Guard

### Tier 3 Brigand Location - pic
In update 0.6.14 we added a new higher tier location for brigands to have some more interesting fights with this faction in the late game.

### Auto-Resolve Improvements
In update 0.7.23 we improved the world-map autoresolve logic for the game. This will increase the impact of units with high Strength by dealing any spillover damage from a kill to other units in the target party. This will counter the cases of a few militia being able to kill a Lindwurm with ease.

### Static Tactical Maps - pic - Uphill battle
In update 0.7.7 we made it so that battle against a camp will have the same tactical map layout even after saving/loading the game. Then in update 0.7.20 we made it so all battles with the same enemy party, not just camps, on the same world location will have the same battle map, even after saving/loading the game.

Many perks have also been tweaked over time so that their random result is fixed on a per bro basis and does not change upon saving/loading the game.

### XP Distribution and Loot based on 50% damage

### New Origins - Old Swordmaster, Random Trio, Random Solo
0.6.14 - Random solo and trio
0.6.15 - Old swordmaster
0.6.15 - vanilla origins now get some tweaks. In Reforged, certain vanilla origins now guarantee the availability of certain perks on all recruits.
Peasant Miltia: Militia perk group.
Northern Raiders: Adrenaline perk.
Band of Poachers: Pathfinder perk.
Beast Slayers: Fortified Mind perk.

### Removed First Turn Initiative
0.7.0

### Falcon release effect
0.7.0

### Naked effect

### Weapon Mastery Standardization removal
In update 0.8.0 we have removed the Weapon Mastery Standardization system (also known as the Applicable Masteries system). This system had been in place since the inception of Reforged and had its pros and cons. The main benefit was to streamline the usage of hybrid weapons. This is because the effects of "Weapon Mastery perks" in vanilla apply to actual skills, not weapons. So, if you are wielding a Sword/Cleaver hybrid weapon with Slash and Decapitate skills then the vanilla behavior is that the Slash skill benefits from Sword Mastery but the Decapitate skill requires Cleaver Mastery. Our Weapon Mastery Standardization system streamlined this so that in order for either skill to behave mastered you only had to pick one of the two masteries, either sword or cleaver mastery.

However, this system had its flaws, because of how some effects of the mastery perks are coded in a different way than others. This caused confusion and inconsistency when players noticed that they got some benefits of the mastery perk but not others. Eventually, we have decided to remove this system altogether and return to the vanilla system. But, since we have the Weapon Master perk available in Reforged, the streamlined behavior with hybrid weapons can now be achieved by picking this perk as it grants you both the mastery perks of the hybrid weapon in their entirety leading to no confusion or inconsistency.

### QoL changes - pic
In update 0.7.17 we added a feature to show the predicted hit-chance of enemies surrounding you when you attempt to move out of zone of control. Similarly, when moving into the zone of control of an enemy using Spearwall. These hitchances are shown in the tooltip of the previewed movement tile.

0.7.17 - show headshot chance and damage in hitfactors tooltip.

0.7.17 - fatigue build up due to zoc evasion is taken into account.

0.6.17 - Added a keybind (default Ctrl) which you can hold while selecting a non-targeted skill to preview its use instead of triggering it immediately. This allows you to preview the costs of such a skill, e.g. Shieldwall, Take Aim, Rally the Troops, and the effects on your skill affordability, before using it.

### Weighted Injury selection
In update 0.7.17 we adjusted the logic of how the game selects an injury upon dealing damage. In vanilla, an injury is chosen purely at random from all the possible injuries whose damage threshold you exceeded. So you had a high chance even when dealing extreme amounts of damage to inflict only a minor injury like Ripped Ear. We have improved this logic to now choose the injury in a weighted random way based on how much damage was inflicted, with higher damage having a significantly higher chance of dealing more severe injuries.

### Reverting 3-Headed flail to vanilla behavior
In update 0.7.17 we reverted our changes to the three headed flail. Since the beginning of Reforged we had adjusted this flail's behavior to make 3 separate attack rolls, each for 33% damage but combine the entire thing into a single attack/hit. This was done so that modding other skills was easier as we have many skills that trigger based on hits/misses, and multiple hits per attack caused those skills to trigger more times or gain more stacks than intended. However, with this update we rewrote large parts of our codebase to make it compatible with the 3 separate attacks of the 3-headed flail, reverting it back to the vanilla behavior that players are familiar with.

### Named Warbrand and Barbarian items
0.7.23

### Various new art - pic
Named voulge, halberd, poleaxe.

### Anyone can injure undead now
0.7.17

### Skill Schedule and AI Agent fixes

### Mod Setting for immersive text instead of numbers for enemy stats
0.7.4

### Improved Dynamic Perk Outcomes - pic - perk tree?
- Projected Attribute
- Guaranteed Ranged Group

## What's Next
Big Balance Patch

### Lower AP manipulation potential - pic
Causing multiple issues.

Hope to achieve
- More difficult and dangerous experience. Slow/Stop the snowball!

### Rebalance/Rework Bad Perks - pic - Deep Impact and Dismantle
- Deep Impact
- Dismantle

### Improve Tier 2 Named Weapons
Have already done a few.

Intent:

## Smaller Changes

### Vampire Bite
In update 0.7.23 we added a bite skill for vampires so that even when disarmed they can attack.

### Armor attachments on enemies
0.6.15 The majority of northern human enemies (not Barbarians) can now spawn with standard armor attachments on their body armor.

### Helmet vision adjustment
In update 0.7.23 we adjusted the vision of the helmets in the game to better match their visual art. This is mostly a flavor change but it may have a small impact on balance here and there.

### Recover
0.6.15 Recover can no longer be used after moving or using any skill in a turn.
