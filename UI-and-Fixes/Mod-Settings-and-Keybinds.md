# Mod Settings and Keybinds

Reforged exposes its configuration through the **MSU Mod Settings** menu (`Mod Options → Reforged`), organized into three pages (**General**, **Tooltips**, and **Debug & Dev**) plus dedicated tactical and global **Keybinds**.

<p align="center">
  [[/assets/dev-diary-15/mod-options-tactical-tooltips.jpg]]<br>
  <em>Reforged Mod Settings menu (Tooltips page)</em>
</p>

---

## Mod Settings

### General

| Setting | Default | Options / Range | Description |
| --- | :---: | --- | --- |
| **Blueprints Visible When** | `One Ingredient Available` | `Always`, `One Ingredient Available`, `All Ingredients Available`, `Vanilla` | Controls when Taxidermist crafting recipes appear (individual custom rules like Snake Oil still apply). |
| **Confirm Skill Use** | `Off` | `On` / `Off` | Makes instant skills (e.g., *Shieldwall*, *Rally*) require clicking your own tile so you can preview AP/Fatigue costs. Hold `Confirm Skill Use` (`Ctrl`) to invert/bypass. |
| **Skip Contracts To** | `Disabled` | `Disabled`, `Negotiation`, `Overview` | Skips contract intro screens when opening a settlement contract. `Overview` jumps straight to accept/reject (no manual negotiation). |
| **Auto-Negotiate Attempts** | `0` | `0` – `10` (step `1`) | Automatically negotiates clicked settlement contracts up to this many times until an offer is rejected or negotiations fail. |

---

### Tooltips — Character Screen

| Setting | Default | Options | Description |
| --- | :---: | --- | --- |
| **Show Attribute Projection** | `On` | `On` / `Off` | Displays projected Level-11 attribute ranges in character background tooltips. |
| **Show Base Attribute Ranges (Hiring)** | `On` | `On` / `Off` | Shows min–max base attribute ranges when hovering a background icon on the Hire screen. |
| **Show Base Attribute Ranges (Regular)** | `Only New Recruits` | `Always`, `Only New Recruits`, `Never` | Controls when base attribute ranges appear on hired brothers (`Only New Recruits` hides them after spending 1 level-up). |

### Tooltips — Characters in Combat

| Setting | Default | Options / Range | Description |
| --- | :---: | --- | --- |
| **Show Values** | `All` | `All`, `AI Only`, `Player Only`, `None` | Show numeric HP/Armor/Fatigue/AP values instead of immersive text. |
| **Show Attributes** | `All` | `All`, `AI Only`, `Player Only`, `None` | Show compact attribute grid (MAtk, RAtk, Resolve, MDef, RDef, Init). |
| **Show Effects** | `All` | `All`, `AI Only`, `Player Only`, `None` | Show status effects and injuries. |
| **Show Perks** | `All` | `All`, `AI Only`, `Player Only`, `None` | Show perks (and non-player traits on AI). |
| **Show Equipped Items** | `All` | `All`, `AI Only`, `Player Only`, `None` | Show equipped mainhand, offhand, and accessory items. |
| **Show Bag Items** | `All` | `All`, `AI Only`, `Player Only`, `None` | Show items carried in the actor's bag. |
| **Show Active Skills** | `All` | `All`, `AI Only`, `Player Only`, `None` | Show usable active skills (AI-filtered to usable behaviors). |
| **Collapse Effects When** | `5` | `0` – `20` | Collapses effects into a single compact block once count reaches this threshold. |
| **Collapse Perks When** | `5` | `0` – `20` | Collapses perks into a single compact block once count reaches this threshold. |
| **Collapse Actives When** | `5` | `0` – `20` | Collapses active skills into a single compact block once count reaches this threshold. |
| **Collapse as Text** | `Off` | `On` / `Off` | Collapse skills as comma-separated names instead of icons. |
| **Show Status Perk And Effect** | `On` | `On` / `Off` | Keeps perks that also act as status effects visible in the Perks section even while their effect is active. |
| **Show Header for empty categories** | `Off` | `On` / `Off` | Displays category headers even when a tactical tooltip section is empty. |

### Tooltips — Predicted Hit Chances & Overlay Labels

| Setting | Default | Options / Range | Description |
| --- | :---: | --- | --- |
| **Hit Chance Display** | `Overlay` | `Overlay`, `Overlay + Tooltip`, `Tooltip`, `Off` | Where predicted hit chances appear during movement preview, attack selection, and character hover. Cycled with `V` or the topbar button. |
| **Shown Hit Chances** | `All` | `All`, `AI Only`, `Player Only`, `None` | Filter predicted hit chances to your attacks, opponent attacks, both, or neither. |
| **Attacks on Movement** | `Always` | `Always`, `Follow Display Settings` | Whether ZoC leave attacks and arrival attacks (e.g., *Spearwall*) always appear in the tile tooltip and as overlay warning icons. |
| **Opponent Attack** | `Primary Attack` | `Primary Attack`, `Best Hit Chance` | Selects which opponent attack is predicted: first usable attack in skill bar order, or highest hit-chance attack. |
| **Tooltip Collapse Threshold** | `5` | `0` – `100` | Opponents with predicted hit chance at or below this % collapse into a single row in the movement-preview tile tooltip. |
| **Overlay Label Interaction** | `Hoverable` | `Hoverable`, `Click-through` | Whether overlay labels capture mouse hover for nested tooltips or pass clicks through to the map. Hold `X` to invert temporarily. |
| **Overlay Label Style** | `Skill Icons` | `Compact`, `Skill Icons`, `Parchment` | Visual style of overlay labels. |
| **Overlay Label Placement** | `Beside` | `Beside`, `Above` | Vertical label at the hex corner (`Beside`) or horizontal label above bars (`Above`). |
| **Overlay Label Size** | `0.7` | `0.4` – `1.5` (step `0.05`) | Scale multiplier for overlay labels (also scales with camera zoom). |
| **Parchment Opacity** | `1.0` | `0.0` – `1.0` (step `0.05`) | Background opacity in `Parchment` style. |
| **Overlay Content Opacity** | `1.0` | `0.0` – `1.0` (step `0.05`) | Opacity of icons and numbers in all overlay styles. |
| **Overlay Fade Time (ms)** | `0` | `0` – `500` (step `10`) | Fade-in/fade-out duration in milliseconds (`0` = instant). |

---

### Debug & Dev

| Setting | Default | Description |
| --- | :---: | --- |
| **onAnySkillExecutedFully** | `On` | Debug logging for the asynchronous skill-execution completion module. |
| **AIAgentFixes** | `Off` | Debug logging for the AI agent state-validation module. |
| **Spawns Info** *(Dev)* | `Off` | Displays world-map spawn diagnostics (cost, strength, spawn day, combat count, spawn list, and hidden location defenders) in tooltips. |

---

## Keybinds

| Keybind | Default Key | Scope | Function |
| --- | :---: | :---: | --- |
| **Wait Turn with all Characters** | `H` | Tactical | Opens the Wait Round confirmation to automatically Wait all player brothers this round. |
| **Pause Tactical Combat** | `Ctrl + Space` | Tactical | Pauses/unpauses combat during AI turns. |
| **Confirm Skill Use** | `Ctrl` | Tactical | Hold to invert/bypass the `Confirm Skill Use` setting for instant skills. |
| **Cycle Hit Chance Display** | `V` | Tactical | Cycles `Hit Chance Display`: `Overlay` → `Overlay + Tooltip` → `Tooltip` → `Off`. |
| **Hit Chance Overlay Interaction** | `X` | Tactical | Hold to invert `Overlay Label Interaction` (`Hoverable` ↔ `Click-through`). |
| **Toggle Reforged Dev Mode** | `Ctrl + Tab` | Global | Toggles all Reforged `Dev_*` settings (such as `Spawns Info`) and reloads tooltips. |

---

## See Also
- [[UI Tooltips and QoL]]
- [[Dynamic Spawns and World Scaling]]
- [[Mod Compatibility and Recommendations]]
