# UI, Tooltips and Quality of Life

Reforged includes extensive user-interface, tooltip, and quality-of-life improvements across both tactical combat and the world map. Most visual and display features can be customized in [[Mod Settings and Keybinds]].

---

## Hit-Chance Overlay & Movement Preview Tooltip

During a player-controlled character's turn, Reforged displays live predicted **To-Hit** and **To-Be-Hit** percentages:

- **Three Trigger Modes (by priority):**
  1. **Selected Attack:** Shows predictions for the selected attack skill from your active character's current tile against all valid targets.
  2. **Hovered Player Character:** Hovering any living player-controlled brother displays predictions from their current tile.
  3. **Movement Preview:** Clicking/marking a destination tile simulates your brother standing on that tile (including tile occupancy, Zone of Control, terrain effects, and Reach) and predicts hit chances from the destination.
- **Attacks on Movement & Arrival:** Automatically warns about enemy Zone of Control attacks when leaving your current tile (including the **ZoC Evasion Fatigue** added to movement cost previews) and arrival attacks such as **Spearwall**.
- **Overlay Styles & Placement:**
  - **Styles:** `Compact` (mirrored swords), `Skill Icons` (attacking skill icons), or `Parchment` (miniature parchment panel with configurable opacity).
  - **Placement:** `Beside` (outer hex corner at torso height) or `Above` (above bars/status icons).
  - Opponents who have already acted this round appear dimmed in the overlay and marked `(next turn)` in tooltips.
- **Interactive Labels & Controls:**
  - Hovering an overlay label freezes the preview and opens a detailed nested tooltip (`X` temporarily toggles between `Hoverable` and `Click-through`).
  - Cycle display modes (`Overlay` → `Overlay + Tooltip` → `Tooltip` → `Off`) via the new tactical topbar button or the `V` keybind.
- **Movement-Preview Tile Tooltip:** Hovering the marked destination tile lists movement/arrival attacks, ZoC evasion fatigue, sorted hit chances (collapsing low-threat enemies at or below the configurable threshold), and interactive ground item tooltips.

<p align="center">
  [[/assets/dev-diary-15/zoc-attacks-tooltip.jpg]]<br>
  <em>Movement-preview tooltip listing Zone of Control attacks and hit chances</em>
</p>

---

## Nested Tooltips

Reforged integrates rich nested tooltips across combat, events, contracts, settlements, and character screens:
- **Concepts & Stats:** Hoverable concept links for all vanilla stats plus Reforged concepts (*Reach*, *Reach Advantage / Disadvantage*, *Offensive / Defensive Reach Ignore*, *Perk Tier*, *Rooted*, *Zone of Control*, *Surrounding*, *Fatigue Recovery*, *Hybrid Weapon*, *Stack Multiplicatively / Additively*, etc.).
- **Events & Contracts:** Mentions of brothers, items, skills, factions, settlements, and attached locations in event and contract text become hoverable nested tooltips. Portrait, banner, and destination images on event and contract screens are also hoverable.

---

## Expanded Tactical, Character & Item Tooltips

- **Unified Tactical Actor Tooltip:** Applies to both player brothers and AI enemies (configurable per section as `All`, `AI Only`, `Player Only`, or `None`):
  - Shows a **Wait indicator** (`Acting again` / `Acts again`) if the unit has used Wait this round.
  - Shows **Reach** (with Offensive/Defensive Reach Ignore) and **Vision** alongside a compact attribute grid with `(±delta)` from base.
  - Displays exact `current / max` values on Armor, HP, and Fatigue bars (or immersive words when values are hidden), and replaces the Morale bar with an **Action Points** bar both in tooltips and on the turn sequence bar.
  - Lists **Effects** (injuries sorted first), **Perks** (including AI traits), **Active Skills** (filtered for AI to only skills the AI actually has behaviors for), **Equipped Items**, **Bag Items**, and **Ground Items**—with configurable icon/text collapse thresholds.
- **Character & Hire Screen Enhancements:**
  - **Reach** replaces the Morale row on the Character Screen stats panel.
  - Hovering any attribute displays `Base` and `Modifier` breakdowns (plus `Fatigue Recovery` and `Item Weight` on Fatigue, and the `50`-point Defense Soft Cap note on Melee/Ranged Defense).
  - Hovering a background shows **Base Attribute Ranges** (hiding actual rolled stats while hiring) and **Projected Level-11 Attribute Ranges** (accounting for talents, traits, and permanent injuries).
  - After tryout on the **Hire Screen**, a toggle button switches between **Perk Groups**, **Perk Tree**, and **Description**. The Character Screen Perks tab has the same Perk Tree / Perk Groups toggle.
- **Cleaner Skill & Item Tooltips:**
  - Skill hit-factor breakdowns remove redundant vanilla lines, show exact percentages for height, surround, and skill bonuses, list `Ignores Shield` and headshot chance/multiplier, and move all warning lines below a bottom divider.
  - Item tooltips list all **Taxidermist recipes** that use the item and all **skills/perks** granted by equippable gear with AP and Fatigue costs.
  - Adds missing descriptions and tooltips to dozens of vanilla enemy skills, racials, and effects.
- **Additional UI Improvements:**
  - **Larger Combat Log:** Expands visible entries to `150`, increases height, and scales width dynamically with resolution.
  - **Ambition Tooltips:** Displays ambition icons and exact `+X Renown` rewards on the ambition selection screen.
  - **Scrollable Origin Descriptions** on the New Campaign menu.

<p align="center">
  [[/assets/images/TacticalTooltip-1.png]] [[/assets/images/TacticalTooltip-2.png]]<br>
  <em>Expanded tactical actor tooltips showing attributes, Reach, perks, effects, and equipment</em>
</p>

<p align="center">
  [[/assets/dev-diary-15/chance-to-hit-head.jpg]]<br>
  <em>Enhanced skill hit-factor breakdown with headshot chance and damage multiplier</em>
</p>

---

## Tactical Combat QoL

- **Wait All / Wait Round (`H`):** Adds a Wait Round button on the turn sequence bar (with confirmation) that automatically waits all remaining player characters for the round. Also allows using Wait on the last actor in the turn order.
- **Pause Tactical Combat (`Ctrl + Space`):** Pauses combat during AI turns with an on-screen `"Paused"` indicator.
- **Confirm Skill Use (`Ctrl`):** Lets normally instant skills (such as *Shieldwall* or *Rally*) require targeting your own tile so you can preview AP/Fatigue costs before committing, or bypass confirmation when holding `Ctrl`.

<p align="center">
  [[/assets/dev-diary-15/confirm-skill-use-setting.jpg]]<br>
  <em>Confirm Skill Use previewing AP and Fatigue costs for an instant skill</em>
</p>
- **Anti-Spoiler Fog-of-War:**
  - Battles against camps with hidden defenders start with silent music until an enemy is discovered, then crossfade to the enemy faction's combat track.
  - Undiscovered enemies no longer play idle sounds, and the topbar enemy counter shows `<discovered> - ??` until all enemies are revealed.
  - Tactical map generation uses deterministic combat seeds per party/location so reloading produces the same map layout.
- **Flee → Win Button:** Swaps the topbar retreat button icon to a "Win" icon once enemies are routed.

---

## World & Settlement QoL

- **Contract Cards & Automation:**
  - Displays the **employer's portrait** beside each contract card in town.
  - **Right-click** any contract card (or portrait) to immediately dismiss it—even while another contract is active.
  - Hovering a contract shows a rich tooltip with difficulty, origin/destination direction & travel days, employer/faction, expiration time, payment breakdown, and linked settlement situation.
  - Optional settings to **skip contract intro screens** (`Negotiation` or `Overview`) and **auto-negotiate** up to 10 times.
- **Last-Visit Settlement Tracking:**
  - Remembers the day you last visited each settlement along with its active situations (with stack counts and remaining duration) and open contracts, displaying them in settlement tooltips (upgraded to live data when you have the **Agent** follower).
  - Target settlements, camps, and world parties also list any **known relevant contracts** pointing to them.
- **Active Contract Camera Cycling:** Clicking the active contract panel on the world HUD cycles the camera through all discovered contract target entities.
- **Caravan Interaction Radius:** Doubles the settlement interaction radius (from `100` to `200`) while escorting a caravan.
- **Port Travel & Relations Tooltips:** Port destinations and owner banners show nested `WorldEntity` and `Faction` tooltips; the Relations screen displays `Faction` tooltips (including discovered settlements) and keeps neutral factions with recorded relation changes visible.
- **Crafting Blueprint Visibility:** Configurable visibility in the Taxidermist (`Always`, `One Ingredient Available` [default], `All Ingredients Available`, or `Vanilla`).

---

## See Also
- [[Mod Settings and Keybinds]]
- [[Dynamic Perks System]]
- [[Reach System]]
- [[Vanilla Bug Fixes]]
