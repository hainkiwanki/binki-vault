---
tags: []
color: "#f4dc7a"
---

# Centennial Ark (C.Ark) — Skill progression, Engineering, and crafting design

**Document purpose:** Standalone reconstruction of the complete conversation about use-based character progression, Engineering, weapon proficiency, crafting, material selection, and visual modifications. This is a game-design reference for the single-player science-fiction RPG *Centennial Ark*, not an implementation specification for real-world equipment.

**Scope:** This conversation, not the entire C.Ark lore or all other project documentation. The user lost their original Obsidian notes and reconstructed the progression design during the discussion. This document preserves the latest choices and the significant alternatives considered, with unresolved issues identified explicitly.

**Status legend**

| Status | Meaning |
|---|---|
| **Confirmed** | The user explicitly selected, stated, or reaffirmed the design. |
| **Direction** | The user endorsed the general idea, but parameters or implementation are not finalized. |
| **Proposal** | An example, recommendation, or possible extension discussed; not a binding requirement. |
| **Superseded** | An earlier design was explicitly changed or set aside during the conversation. |
| **Open** | Still requires a decision, clarification, prototype, or playtest. |

All example stats, fictional item names, unlock levels, and percentages are illustrative unless identified as confirmed. No game code, assets, repository changes, or completed implementation were demonstrated in this conversation.

### Decision snapshot

| Topic | Latest decision or direction |
|---|---|
| Skill progression | 1–100, practice-based experience, six stages. |
| XP curve | Final numerical table and rank-local multiplier as specified in §2; special 128,000 XP final milestone, with indexing to resolve. |
| Rewards | Small automatic gains every level; occasional skill-specific unlock points; separate advancement points at stage changes. |
| Skill UI | Compact unlock menu and small advancement tree, not a giant tree per skill. |
| Combat skills | Proficiency from weapon use; fewer discretionary points than complex non-combat skills. |
| Engineering | Broad capability and crafting skill, including non-weapon objects; modifies and personalizes equipment. |
| Crafting | One recipe with selectable compatible material slots; materials define inherent stats, craftsmanship is a separate dimension. |
| Crafting XP | Fixed normal reward plus 25% first-craft bonus; repeat disassembly and repair also award smaller XP. |
| Visual upgrades | Existing full meshes with reusable attachments; novice exposed electronics, master enclosed and refined. |
| Major unresolved topics | XP indexing, point budgets, technical familiarity vs combat mastery, final quality formula, XP and resource economy. |


## 1. Vision and design principles

### 1.1 Core fantasy — confirmed

The player becomes better at what they actually do. Practice is the primary driver of skill development, rather than a universal XP pool that can be spent on unrelated skills.

- Use a pistol for much of the game → gain pistol proficiency → deal more damage and improve handling with pistols.
- Craft and maintain equipment, weapons, furniture, and other objects → gain Engineering experience → gain better crafting capabilities and personalized equipment.
- Pick locks repeatedly → improve Lockpicking → make locks easier to open and potentially find extra loot or hidden compartments.
- Hack systems → improve Hacking.
- Other disciplines, such as Medicine, Stealth, Biotech, Chemistry, Cooking, and Survival, may follow the same principle; the final skill roster is not settled.

A player who relies on pistols for the whole game should feel like an expert, while a player who uses a mixture of weapons develops a wider range of skills but does not become equally proficient in each as quickly. Early-game weapon platforms should remain genuinely viable late in the game. Progression should not be merely replacing a level-1 pistol with a level-10 pistol.

### 1.2 Game context and constraints — confirmed

- C.Ark is single-player; multiplayer balance, trading economies, and forced competitive specialization are not design requirements.
- The player should feel progression every level, with comparatively larger rewards at regular intervals and especially at stage advancement.
- The user is a solo developer with limited artistic capacity and wants to use a small number of existing complete weapon models. The game is developed with Unity in mind; do not assume that modular meshes, swappable internal parts, or hundreds of custom models are available.
- Engineering is **not exclusively a weapon skill**. Furniture, machines, workbenches, maintenance, disassembly, and other crafting must fit the system.
- Players may find usable weapons without crafting them; Engineering should remain an attractive optional discipline through the ability to improve, modify, maintain, and customize equipment.
- A giant passive tree for each skill would be overwhelming for both the player and developer. The final direction is a compact unlock system, not numerous Path of Exile-sized trees.

### 1.3 Gameplay and progression loop

```mermaid
flowchart TD
    A["Player performs an activity"] --> B["Relevant skill earns XP"]
    B --> C{"Enough XP for level up?"}
    C -->|No| A
    C -->|Yes| D["Automatic small proficiency improvement"]
    D --> E{"Regular unlock interval?"}
    E -->|Yes| F["Award skill-specific unlock point"]
    E -->|No| G{"New stage reached?"}
    F --> G
    G -->|Yes| H["Award advancement point or points"]
    G -->|No| I["Continue playing"]
    H --> I
    I --> A
```

The skill-specific point cadence and exact advancement award remain open; the diagram represents the selected architecture.

## 2. Skill ranks and XP progression

### 2.1 Final stages — confirmed

All skills were intended to span levels 1–100. The ranks represent the real-life feeling of practicing and gradually mastering a trade. Rank lengths are inclusive.

| Stage | Levels | Levels in rank | BaseExp | Stage multiplier | Design intention |
|---|---:|---:|---:|---:|---|
| Beginner | 1–10 | 10 | 100 | 1.00 | Learning basics; rapid first experiences |
| Apprentice | 11–25 | 15 | 130 | 1.01 | Becoming competent; still relatively quick |
| Journeyman | 26–50 | 25 | 180 | 1.01 | Years of practice and mastering fundamentals through exploration |
| Expert | 51–80 | 30 | 270 | 1.02 | Becoming the best; a sustained commitment and deliberate practice |
| Master | 81–99 | 19 | 610 | 1.02 | Polishing an already advanced skill |
| Grandmaster | 100 | 1 | 128,000 (special) | — | Number one; exceptional final milestone |

The user originally described Journeyman as the largest learning period and Expert as particularly difficult, referencing the idea that real expertise can take 7–10 years. In the actual final rank ranges, Expert spans 30 levels, more than Journeyman's 25. Master spans fewer levels than either but has much larger XP costs per level. This is an intentional design tension to consider when balancing playtime, not a reason to alter the confirmed table.

Earlier rank names/ranges such as Apprentice 11–30, Journeyman 31–50, Expert 51–70, Master 71–99, and a swapped Master/Grandmaster naming order were provisional and superseded by the table above.

### 2.2 Final XP formula — confirmed for ordinary rows

```text
LevelInStage = Level - StageStart

XPForLevel = round(
    BaseExp * Level * StageMultiplier ^ LevelInStage
)
```

- The linear component uses the **absolute** level.
- The exponent resets when entering each stage; it uses the local stage offset, not the absolute level.
- Multipliers of 1.01 and 1.02 correspond to 1% and 2% compound growth respectively **within that stage** in addition to the linear factor.
- Beginner's multiplier 1.00 yields 100, 200, 300, …, 1,000 XP.
- Grandmaster is special: the spreadsheet displays a fixed 128,000 XP, not BaseExp × level or a further multiplier.
- Consult the level-indexing issue in §2.5 before implementing the final level-up.

The stage jump is determined by both the new base and the prior stage's final compound multiplier. The resulting curve is piecewise, with small upward steps between ranks and increasing slope within the later ranks.

| Boundary | Last row in prior rank | First row in next rank | Increase (rounded) |
|---|---:|---:|---:|
| Beginner → Apprentice | 1,000 | 1,430 | 43.0% |
| Apprentice → Journeyman | 3,736 | 4,680 | 25.3% |
| Journeyman → Expert | 11,428 | 13,770 | 20.5% |
| Expert → Master | 38,358 | 49,410 | 28.8% |
| Master → Grandmaster | 86,252 | 128,000 | 48.4% |

![Final XP thresholds calculated from the selected parameters](images/final_xp_curve.png)

*Calculated chart of the final spreadsheet rows, not a playtested time-to-level curve. The special level-100 entry is 128,000.*

### 2.3 Evolution of the XP design — historical alternatives

The user reconstructed their lost Obsidian design through a sequence of spreadsheet experiments. Important rejected/superseded forms were:

| Experiment | BaseExp sequence (Beginner through Grandmaster) | Result / reason for change |
|---|---|---|
| Fixed cost per level | 10, 25, 100, 250, 1,000, 5,000 (earlier Expert 51–70 and Master 71–99) | Very abrupt base changes; flat within each stage. |
| Stepped fixed bases | 10, 25, 100, 1,000, 3,000, 12,000 | Preferred stage philosophy; Expert 51–80, Master 81–99 selected. |
| Linear global level | Same bases, XP = BaseExp × level | Extreme 5,000 → 51,000 transition at 50/51; later 80,000 → 243,000. |
| Gentler linear bases | 10, 25, 75, 200, 500, 1,000 | Smoother rank jumps but still large late-stage costs. |
| Early XP rescale | 100, 250, 750, 2,000, 5,000, 10,000 | Corrected the initial pacing: level 1 needs 100 XP, not 10. |
| Mild exponential trial | 100, 110, 125, 150, 175, 200; multipliers 1.00, 1.01, 1.01, 1.02, 1.02, 1.03 | Initially exponent used absolute level; later reset within each rank. |
| Local-exponent tuning | Expert 180, Master 250/320/360, Grandmaster trial bases 275/400/500 | Some rank transitions decreased when exponent reset; subsequent bases increased to remove dips. |
| Special final threshold | Fixed 75,000 → 100,000 → **128,000** | User chose 128,000. No Grandmaster growth multiplier is used. |
| Latest rank bases | **100, 130, 180, 270, 610, fixed 128,000** | Final selected version. |

Other explored mathematical options:

- Piecewise linear interpolation from a rank's starting to ending XP: `startXP + progress * (endXP - startXP)`.
- Rank-local linear growth: `baseXP + (level - stageStart) * increment`.
- Constant XP per level within each rank.
- Global linear with a small rank-local linear multiplier, e.g. `baseXP * level * (1 + 0.03 * (level - stageStart))`.
- Using only the rank-local level in the linear factor as well, `baseXP * (level - stageStart + 1) * multiplier ^ (level - stageStart)`. Not adopted; it would need substantially different bases.
- Compounding with absolute level instead of resetting at each rank. This produced far larger costs and was superseded.

![Original user-supplied early Excel staircase XP chart](images/original_xp_curve.png)

*Historical reference: original screenshot shared when discussing the earlier global linear / stepped XP curve. The screenshot does not represent the final selected values and has unlabeled series.*

### 2.4 Exact stage totals and cumulative values — derived from the final table

These are sums of the **displayed XP rows**, not a claim that the level-100 row is a valid additional level-up.

| Stage | Sum of all listed XP rows | Running sum through stage |
|---|---:|---:|
| Beginner | 5,500 | 5,500 |
| Apprentice | 38,057 | 43,557 |
| Journeyman | 195,809 | 239,366 |
| Expert | 733,601 | 972,967 |
| Master | 1,262,201 | 2,235,168 |
| Grandmaster (special row) | 128,000 | 2,363,168 |

These totals reflect rounding each row to an integer before summing. The complete 100-row final curve is in Appendix A.

### 2.5 Level indexing and the Grandmaster threshold — open, important

There is a genuine off-by-one ambiguity in the conversation, which must not be hidden. The user explicitly states that a player starts at Engineering level 1, needs 100 XP to become level 2, then requires another 200 XP to become level 3. That defines row `L` as the cost to go from `L` to `L+1`. But the selected spreadsheet also puts **128,000 XP in row 100**, while level 100 is the cap and the user wants it to be a final achievement.

Three ways to interpret this:

| Policy | Final transition | Total XP from level 1 to 100 | Notes |
|---|---:|---:|---|
| Current-level formula, cap at 100 | Row 99 = 86,252 | 2,235,168 | Matches first-craft example, but leaves special 128,000 unused. |
| Special override on 99 → 100 | 128,000 instead of 86,252 | 2,276,916 | Preserves first-craft example and special final challenge. **Suggested resolution, not confirmed.** |
| Display rows as costs to reach the listed level | Row 100 = 128,000 | 2,363,068 starting at level 1 (exclude row 1) | Row 2 then costs 200 rather than 100, contradicting first-gun example. Sum of *all* rows is 2,363,168. |

The earlier assistant sometimes used inconsistent language about whether a row means XP to reach the level or XP to leave the level. It also suggested a 100% threshold through the capped level. The final curve is reproduced verbatim; resolve this indexing before saving progress or exposing UI XP totals. Do not silently add an extra level 101.

Other relevant edge cases:

- XP should carry over after level-up; the user considered losing overflow but disliked the punishment.
- A large reward may produce multiple level-ups if overflow is preserved. The user did not explicitly approve a hard one-level-per-action cap.
- No further skill points after level 100; XP overflow at the cap needs a policy (discard, stop earning, or alternative reward). Do not assume post-cap point generation.
- Initial level-1 skill point availability remains undecided. If points are awarded only on transitions, a 1–100 skill offers 99 level-ups, not 100.
- The final stage should confer a meaningful reward, not just another XP row.

### 2.6 Excel implementation discussed

Original sheet layout:

| Stage table column | Content |
|---|---|
| A2:A7 | Rank name |
| B2:B7 | BaseExp / special amount |
| C2:C7 | StartLvl |
| D2:D7 | EndLvl |
| E2:E7 | Stage Multiplier |
| F2:F7 | Description |

Rows 9–108 hold levels 1–100. The latest lower table uses A = level, B = stage, C = base, D = multiplier, E = XP, F = stage start. Earlier comparisons used an additional column for the absolute-level exponent, with stage start then in G.

Latest formulas, compatible with standard English Excel (comma separator; local Excel may use semicolons):

```excel
B9: =XLOOKUP(A9,$C$2:$C$7,$A$2:$A$7,,-1)
C9: =XLOOKUP(A9,$C$2:$C$7,$B$2:$B$7,,-1)
D9: =XLOOKUP(A9,$C$2:$C$7,$E$2:$E$7,,-1)
F9: =XLOOKUP(A9,$C$2:$C$7,$C$2:$C$7,,-1)
E9: =IF(A9=100,$B$7,ROUND(A9*C9*POWER(D9,A9-F9),0))
```

Drag formulas through row 108. The last line reproduces the **display table**, not the unresolved runtime interpretation. A previous response used `POW` and omitted the round precision in examples; standard Excel uses `POWER` and `ROUND(number,0)` and the numeric test is `A9=100`, not `A9="100"`.

If a running sum is helpful, a separate column can use `=SUM($E$9:E9)`; label it precisely as a running sum of row costs. If blank or zero is preferred for a capped row, the `IF` can return `""` or `0`, but that would no longer show the agreed special 128,000 row.

### 2.7 Implementation illustration — proposed, not production code

The conversation explored TypeScript definitions for stage tables and functions. As the user develops in Unity and C#, use an appropriate game-data representation if implementing in Unity. This TypeScript example is useful for a data tool or reference calculation and intentionally reproduces the worksheet rather than resolving the cap issue.

```ts
type Stage = {
  name: string;
  start: number;
  end: number;
  baseExp: number;
  multiplier: number;
};

const stages: Stage[] = [
  { name: 'Beginner',   start: 1,  end: 10, baseExp: 100, multiplier: 1 },
  { name: 'Apprentice', start: 11, end: 25, baseExp: 130, multiplier: 1.01 },
  { name: 'Journeyman', start: 26, end: 50, baseExp: 180, multiplier: 1.01 },
  { name: 'Expert',     start: 51, end: 80, baseExp: 270, multiplier: 1.02 },
  { name: 'Master',     start: 81, end: 99, baseExp: 610, multiplier: 1.02 },
];

function getDisplayedXpRow(level: number): number {
  if (!Number.isInteger(level) || level < 1 || level > 100) {
    throw new RangeError('Level must be an integer from 1 to 100');
  }
  if (level === 100) return 128_000;
  const stage = stages.find(s => level >= s.start && level <= s.end)!;
  return Math.round(stage.baseExp * level *
    Math.pow(stage.multiplier, level - stage.start));
}
```

**Important:** Runtime progression requires a separate function establishing what the current level means and preventing a level 101. Test all stage boundaries and overflow against the chosen policy. The final curve is a starting point for balancing, not proof of good pacing.

## 3. Progression rewards and UI

### 3.1 The three reward layers — confirmed direction

| Layer | Frequency | Role | Example |
|---|---|---|---|
| Automatic progression | Every level | Small stat improvements; the skill improves without constant menu interaction | Pistol damage, recoil, reload; Engineering speed or precision |
| Skill unlocks | Every X levels | Spend a skill-specific point on a compact selection of meaningful unlocks | Less waste, better salvage, better craft quality |
| Advancements | When entering new rank | A small distinct tree/tab with powerful, often prerequisite-linked choices | Additional mod slots or ability to work with new technology |

This is the latest architecture. The point interval X, number of regular unlocks, exact point costs, and whether each stage awards one or two points remain open. No large graph per skill is to be assumed.

- Automatic gains should always be noticeable in aggregate; not every level needs a huge capability.
- The regular unlock list should feel manageable. Examples discussed include 20–30 choices per skill or a point every 5–10 levels, but these counts were **not** finalized.
- Some unlocks may be tiered. Small prerequisite chains are acceptable, especially in the advancement tab.
- Point allocation should be skill-specific. Firing a pistol should not award a point that can be directly spent on Engineering.
- Reaching level 100 stops earning additional points. The user previously said not everything needs to be unlockable; **not all unlocks should necessarily fit within the point budget**. Exact completeness, respec, and alternate point sources are unresolved.
- Advancement currency is separate from regular skill points. There are five promotions (11, 26, 51, 81, 100); one advancement point per promotion would mean 5 total, two would mean 10 total.

### 3.2 Example Engineering advancements — direction and illustrative design

A separate **Advancements** or **Milestones** tab is inspired by the much smaller additional progression tree the user recalled from *Tainted Grail: The Fall of Avalon*'s water-region content. The intent is a compact, distinctive set of powerful rewards, not a recreation of another game's specific interface.

```mermaid
flowchart LR
    A["Rank promotion"] --> P["Separate advancement point"]
    P --> B["Mod Slot II"]
    B --> C["Mod Slot III"]
    P --> D["Energy technology research"]
    D --> E["Experimental technology"]
    P --> F["Advanced manufacturing"]
    F --> G["Special fabrication"]
```

*Illustrative branches only.* The user specifically mentioned the second and third mod slots and a prerequisite relationship, and possible advanced weapon archetypes such as plasma, laser, and alien technology. Exact rank gates and node costs have not been chosen.

![Concept mockup of Engineering progression with a compact Advancements graph](images/skill_progression_interface.png)

*Concept mockup, not a final UI or approved node layout. The XP numbers, level requirements, costs, and automatic bonus values visible in this image are generated placeholders, not the final table or chosen perks. No massive passive tree.*

### 3.3 Automatic stat bonuses — proposals

Numerical examples previously discussed:

| Skill | Possible automatic increase per level |
|---|---|
| Engineering | +0.2% craft speed, +0.1–0.2% repair speed/efficiency, +0.1% precision or quality chance |
| Pistol | +0.2% damage, +0.2% stability/recoil control, +0.1–0.15% reload/accuracy |
| Lockpicking | Small improvements to difficulty and speed |

These values are not locked. A 0.2% additive increase per level from 1 to 100 gives about +19.8% excluding the initial level; multiplicative stacking would produce a different total. The user wants noticeable mastery of selected weapons, so the precise scaling should be derived from combat testing rather than assumed. Avoid double-counting the same bonus across levels, perks, gear, materials, and temporary buffs.

For lockpicking, extra loot was the user's tentative example. **Open:** whether skill reveals hidden compartments or directly creates additional loot, what the behavior is for already-opened locks, and how loot interacts with other systems.

### 3.4 Earlier tree designs — superseded or retained only as themes

The conversation initially proposed a Path of Exile-inspired sprawling Engineering tree, branching geographically into:
- East: Manufacturing — recipes, speed, workbench upgrades, batch crafting, efficiency.
- North: Modding — additional slots, stronger mods, removal/swap, exclusive mods.
- West: Materials — disassembly, recovery, repair, alloys and material substitutions.
- Electronics — energy systems, cooling, batteries, optics, and electronics.
- Research/reverse engineering — blueprints, discoveries, experimental technologies.

Other versions suggested interconnected branches with multiple routes, a weapon technology branch, one point every level (99/100 points), a 150–180-point total, promotion gates on the tree, or stage-specific licenses unlocked in different orders. Because of single-player concerns and the desire to avoid overwhelming the player, the **large tree per skill was explicitly abandoned**. These discipline categories can still inform a flat or grouped list of regular unlocks and a small advancements graph. They are not separate mandatory skill trees.

## 4. Combat versus non-combat progression

### 4.1 Distinction — confirmed direction

| Category | Examples | Growth design |
|---|---|---|
| Non-combat / capability skills | Engineering, Lockpicking, Hacking, Medicine, Biotech | Practice XP, small automatic gains, periodic points and stage advancements. Potentially more unlock choices. |
| Combat / weapon proficiency | Pistol, Shotgun, Rifle, SMG, Sniper, Heavy Weapons, Melee | Practice XP and automatic effectiveness gains, less frequent choices or fewer mastery points. |

Both were intended to retain 100 levels. The user agreed that combat and non-combat skills can differ in the number of discretionary points. Whether the UI names them Skills versus Masteries, and the final award cadence by category, are open.

### 4.2 Platform proficiency vs Engineering — confirmed

Engineering determines what the player can build, repair, modify, or research. Weapon proficiency determines how effectively the character uses a weapon family. The weapon's own intrinsic stats come from its design, materials and craftsmanship and may be improved by beneficial mods. Engineering does not grant a global direct combat multiplier simply because the player earned Engineering XP.

- Pistol proficiency can increase damage, accuracy, recoil control, reload speed, handling, swap speed, and possibly special techniques.
- A player with high Pistol and low Engineering can be an expert shooter using found guns.
- A player with high Engineering and low Pistol can create advanced pistols but does not automatically shoot like an expert.
- A player can combine both disciplines for an exceptionally personalized weapon and proficient use.
- Using a weapon is sufficient to train combat proficiency even if it was found instead of crafted.
- Engineering skills still grow when manufacturing or maintaining weapons, even though these are also platforms the player may train.

Damage and automatic progression example: a very early suggestion used a Pistol recipe mastery rank 0–10, increasing example base attack from 5–10 at mastery 0, to 7–12 at mastery 1, and 25–30 at mastery 10. The user proposed this to reward specializing in a design. The later use-based platform skill direction distinguished weapon proficiency from crafting capability and generally used level 1–100. **Do not assume the 0–10 example is a final damage curve or that a third separate mastery system is required.**

Additional illustrative perks: faster drawing, faster reload, hip-fire improvement, lower recoil, critical hits, special pistol techniques; shotgun handling/spread, sniper stability, and similar family-specific outcomes. No specific perk set or damage multiplier is confirmed. An earlier suggestion of roughly 140–160% of base effectiveness at maximum combat mastery, rather than 500%, was a balance example, not a target.

### 4.3 Specialists versus generalists

Illustrative character profiles:

| Character | Engineering | Pistol | Shotgun | Consequence |
|---|---:|---:|---:|---|
| Gunslinger | 20 | 90 | Low | Excellent pistol user, limited personal manufacturing |
| Engineer | 90 | 5 | Low | Advanced equipment production, weaker pistol proficiency |
| Dedicated specialist | 100 | 100 | 5 | Strongest with the favored platform, can customize it |
| Generalist | 40 | 35 | 35 | More flexible, less peak proficiency |

The specialist should outperform a generalist with that weapon without making other playstyles untenable. This is specialization through actual activity and time spent, not permanent class selection. A player should not need to max every skill to complete the main game.

### 4.4 Weapon platform and technology — strongly favored direction

To avoid duplicate plasma unlocks under pistol, shotgun, rifle, and so forth, separate a weapon family from shared technologies.

```mermaid
flowchart TD
    A["Engineering capability"] --> T["Technology knowledge"]
    A --> R["Recipe or platform access"]
    T --> W["Available weapon design"]
    R --> W
    M["Compatible materials and attachments"] --> W
    W --> I["Crafted or modified item"]
    S["Weapon family proficiency"] --> U["Effective combat performance"]
    I --> U
```

| Platform | Technology example | Possible fictional weapon |
|---|---|---|
| Pistol | Conventional | Conventional pistol |
| Pistol | Plasma | Plasma pistol |
| Shotgun | Plasma | Plasma shotgun |
| Rifle | Laser | Laser rifle |
| Rifle | Magnetic | Magnetic rifle |

This makes shared laser, plasma or magnetic technology a single knowledge unlock instead of duplicating it within every weapon-specific progression list. Other proposed technology themes included arc, biotech and alien technology. Not every possible platform × technology combination needs to exist; compatibility and actual available assets are open. Technology and family may interact only where the game has a supported recipe/model.

**Open:** Whether an advancement instantly grants the technology, unlocks permission to research it, or requires a discovered blueprint, materials or reverse-engineering step. The assistant favored research capability plus exploration, but the user has not fixed the precise gate.

### 4.5 Multi-skill XP — confirmed direction and open details

One activity may train multiple **relevant** skills.

| Activity | Engineering XP | Weapon platform / recipe XP |
|---|---|---|
| Craft a pistol | Yes | May grant relevant familiarity/mastery; earlier example +80 Eng / +10 mastery |
| Repair | Small | Proposed weapon familiarity |
| Disassemble | Yes | Proposed relevant familiarity |
| Modify | Yes | Proposed relevant familiarity |
| Fire/use during combat | No direct Engineering XP from ordinary use | Yes, the platform's combat proficiency |
| Reverse engineer or research | Proposed significant Engineering XP | Possibly recipe/design familiarity |

Earlier the user supported the idea of weapon-specific mastery from crafting, repair, disassembly, and use. Later discussion distinguished Engineering and weapon combat proficiency more sharply. **Open:** whether technical familiarity directly grants combat XP, a separate recipe mastery counter, or only Engineering XP. Avoid inadvertently letting someone become an expert pistol shooter solely by manufacturing pistols if that contradicts the use-based fantasy. Keep combat and crafting contributions distinguishable in telemetry.

## 5. Engineering activities, XP sources, and repeat actions

### 5.1 Core crafting XP — confirmed

XP should relate to the action and skill. The user preferred a fixed normal craft reward with a first-time bonus rather than the reward mechanically shrinking just because Engineering level increased.

- Example beginner pistol: **80 Engineering XP** normally.
- First successful craft of that recipe: **+25%**, so 80 × 1.25 = **100 XP**.
- Future crafts: 80 XP each in the example.
- Preserve overflow.

Example using the intended starting convention:

| Step | Earned | Result |
|---|---:|---|
| Start at Engineering 1, 0 XP toward next level | — | Need 100 XP |
| First pistol | 100 | Reach level 2 exactly |
| Second pistol | 80 | 80 / 200 |
| Third pistol | 80 | 160 / 200 |
| Fourth pistol | 80 | Reach level 3, retain 40 XP toward level 4 (300 required) |

```ts
function craftXp(baseXp: number, firstSuccessfulCraft: boolean) {
  return Math.round(baseXp * (firstSuccessfulCraft ? 1.25 : 1));
}
```

The 80 XP value was a concrete balancing example, not a rule that every pistol variant or recipe must always award 80. The exact rounding policy and what constitutes a unique recipe identity for the first-time bonus need decisions.

### 5.2 Disassembly — confirmed direction, tentative caps

The user rejected the proposal to award XP only for the first disassembly.

| Parameter | Value / status |
|---|---|
| Disassembly XP | Approximately **33% of normal crafting XP**, repeatable (user's direction) |
| First disassembly | **+25% bonus**, analogous to first craft (user's decision; basis needs clarification) |
| Material recovery | Approximately **50%** base |
| Maximum material recovery | **90%**, achievable with perks, gear effects, buffs, etc. |
| Possible maximum disassembly XP | **80%** of craft XP with modifiers (user's tentative idea) |
| Alternate assistant suggestion | 50–60% XP cap instead of 80% (not selected) |

If applied to the 80 XP pistol example, repeated disassembly at 33% would award 26.4 XP before rounding. If the first-time bonus increases that normal disassembly reward by 25%, it would be 33 XP prior to rounding. **A previous assistant incorrectly described first disassembly as 125% of full crafting XP (100 XP in this case).** The user's wording supports a separate first-disassembly bonus, but its exact base was never explicitly resolved. Document both rather than silently adopting one. First-craft and first-disassembly discoveries should be tracked independently if implemented.

The user allows repeated craft → disassemble. Losing some materials each cycle represents the cost of practice. A recovery rate below 100% is not sufficient by itself to guarantee there is no exploit: resource rarity, unit rounding and player buffs matter.

### 5.3 Repair — confirmed direction

Repair should award small Engineering XP, roughly **at most 5% of the normal crafting XP**. It acknowledges practice without intentionally creating a dominant grinding method. For an 80 XP item, a full illustrative 5% reward equals 4 XP. It remains open whether XP scales with actual condition restored and how to prevent trivially damaging and repairing the same item. Do not assume repair XP is given only once; the user explicitly wanted small repeatable rewards.

### 5.4 Advanced Engineering reward examples — proposals

The assistant suggested rewarding new and more complex tasks more than basic repetition, with example values such as wire 5 XP, battery 15 XP, pistol 80 XP, laser rifle 350 XP, installing an advanced scope 120 XP, reverse-engineering alien equipment 1,000 XP, and blueprint discovery 500 XP. Other illustrative proposed tech recipes ranged from simple components through advanced energy items. These numbers are not a finalized recipe XP economy.

Possible additional XP sources:
- First successful research/blueprint development or prototype discovery.
- First successful combination of two technologies.
- Installation of mods, maintenance, construction, or furniture fabrication.
- Reverse engineering found equipment.

The first craft +25% is the agreed discovery reward. Separate research XP amounts and whether research is independent of normal Engineering are open.

### 5.5 Repeat recipe grinding — open, the central balancing concern

The original question that led into weapon mastery was: **What prevents a player from farming a single low-level recipe forever if its materials become effectively free?**

A normal 80 XP recipe requires:
- 3 repeat crafts to cover a 200 XP level with 40 XP overflow.
- 4 repeat crafts to cover a 300 XP level from zero (overflow can change the next requirement).
- 1,600 repeat crafts to cover the special 128,000 XP final challenge in isolation, absent bonuses.
- Roughly 27,940 crafts to accumulate 2,235,168 XP from zero, assuming exactly one first-craft +20 bonus and no other XP or rounding changes. Under the proposed 128,000 override on level 99, roughly 28,462 crafts are needed. Large as these counts are, the time/effort can be low if automation or resource abundance exists.

The distinction highlighted by the user: RuneScape normally keeps a basic activity's XP fixed regardless of player skill, while higher-level activities naturally yield more XP. It is not necessarily a good analogy for reducing the same recipe's reward as player level rises.

Potential approaches discussed:

| Approach | Status / trade-off |
|---|---|
| Leave fixed XP; higher-tier activities are better per minute/resource | Favored working direction; needs real gameplay data. Allows player freedom. |
| Increase reward for impactful/complex actions and exploration | Proposal; encourages advanced activities rather than mass-producing trivial things. |
| Make resource supply and time meaningful | Proposal; depends on scarcity, automation, production and recovery. |
| Reduce XP with player level relative to recipe difficulty | Discussed then not favored; user explicitly distinguished it from RuneScape. |
| Give XP bonuses for challenging tasks without penalizing easy ones | Proposal; assistant suggested 100% old, 110–125% appropriate, 125–150% challenging; not adopted. |
| Recipe-specific diminishing returns after repeated crafts | Earlier proposal: 10 full-XP crafts and then 20% repeat XP; or gradual return reduction. Not accepted as final; concern that the same platform must remain viable. |
| Hard cap or discard overflow | Not favored; perceived as punishing legitimate accomplishments. |
| Research/innovation as more lucrative than manufacture | Proposal; may encourage invention and keep basic recipes usable. |

No final anti-grind rule was chosen. The user's preference for fixed rewards has to coexist with low-level weapons staying relevant at the end of the game.

### 5.6 Craft/disassemble loop and resource efficiency

```mermaid
flowchart TD
    A["Select item recipe and materials"] --> B["Craft item"]
    B --> C["Engineering XP and possible familiarity"]
    C --> D{"What to do with item?"}
    D -->|Keep or use| E["Useful equipment"]
    D -->|Disassemble| F["Recover part of materials and earn XP"]
    D -->|Optional sale or contract| G["Trade or support NPCs"]
    F --> H{"Enough materials for another craft?"}
    H -->|Yes| B
    H -->|No| I["Obtain more resources or choose another task"]
    I --> A
```

At the illustrative base: 80 craft XP + 26.4 disassembly XP = 106.4 XP per repeat cycle before rounding. With 50% recovery, one loses about half the original materials per cycle in expectation. At the proposed maximum of 90% recovery and 80% disassembly XP, the example yields up to 144 combined XP while consuming only approximately 10% of the input. This is a significant potential XP/resource loop and must be tested, especially for single-unit ingredients. Even a negative material return can be exploitative if resources are easily replenished.

**Balance rule to investigate, not an adopted requirement:** compare actual XP per minute and XP per net material consumed across activities, including salvaging, buying/selling, batch crafting, cost reduction, free quest supplies, and temporary buffs. The product of craft cost reductions and recovery must be consistent; avoid unintentionally creating resources with rounding or recovering more than was paid.

### 5.7 What to do with unwanted crafted weapons — proposals

Disassembly is the established avenue and also fits weapon-specific learning. Other suggestions:
- Sell or trade equipment where NPC economy supports it.
- Complete security or engineering supply contracts.
- Donate or exchange gear for other resources.
- Recover components, alloys or blueprint fragments through salvage.
- Use, field-test, modify, repair, and reverse engineer rather than requiring mass manufacture for familiarity.

No trading system, NPC contracts, or research-fragment currency was confirmed here. The exact design should follow the broader C.Ark progression and narrative.

## 6. Engineering as a capability system

### 6.1 Reasons to invest despite found gear — confirmed direction

A non-engineer can find an effective weapon and learn to use it. Engineering must provide more than merely recreating loot.

> Finding equipment gives ownership; Engineering gives the player control over how it is improved.

Possible capabilities:
- Craft functional objects, furniture, gear, and weapons.
- Unlock new recipes, improve the workbench, or use more advanced stations.
- Manufacture attachments and replacement components.
- Install more mods, remove/reuse modules safely, or improve modification capabilities.
- Repair equipment more effectively; recover materials when disassembling.
- Use advanced materials and improve craftsmanship.
- Reverse engineer found technology or research new designs.
- Produce personalized versions of weapons instead of depending on luck.

A proposed example: discover a damaged exotic item, use or salvage it as allowed, repair or analyze it at a sufficient Engineering level, unlock research and build a personalized version. The assistant also suggested that some very powerful items might not be found intact, but this was **not a requirement**; locking all strong gear behind Engineering could unfairly make it mandatory for combat-focused players.

### 6.2 Candidate regular unlocks

These are candidates for the compact unlock list, not a committed perk catalog:
- New item recipes and capabilities such as crafting pistol and shotgun platforms.
- Faster or more efficient crafting, reduced material cost, improved workbench efficiency.
- Higher recovery from disassembly or better repair.
- More precise craftsmanship.
- New material handling, recipes, and quality potential.
- Research/analysis efficiency and reverse engineering.

A former idea was that a specific node might directly unlock Rare quality. The conversation moved toward deterministic material-based stats and craftsmanship instead (§7). Other former suggestions about directly increasing quality chance, random quality generation, or making some perks strictly mandatory are not confirmed.

### 6.3 Candidate major advancement nodes

| Discipline | Example major advancement | Notes |
|---|---|---|
| Weapon modification | Add second mod slot | Potential prerequisite for third slot |
| Weapon modification | Add third mod slot | Linked to previous node; confirmed design direction |
| Research | Energy weapon research / plasma / laser | Research gate versus direct unlock undecided |
| Research | Alien materials/technology | Exact acquisition route and stage open |
| Manufacturing | Improve workbench / advanced fabrication | Illustrative |
| Craftsmanship | Experimental or signature creations | Illustrative endgame mastery |

Research, Electronics, Materials, Manufacturing and Modding remain helpful **content categories** without requiring enormous separate subtrees.

### 6.4 Beginner-compatible weapons and endgame viability — confirmed

The platform remains useful across stages. For example, a pistol blueprint is available early (user example Engineering 1), while a shotgun blueprint is unlocked at a higher Engineering level (exact level unspecified). Both should remain solid at the end of the game. Technology and improved materials increase the potential, personalized mods adjust performance, and practice increases the character's effectiveness.

The user does not want simplistic weapon levels such as a level-1 pistol becoming obsolete because a level-10 pistol appears. Unlocking a later family does not necessarily mean it is objectively stronger than all earlier families; each should have a role.

## 7. Recipe design and material selection

### 7.1 Core model — confirmed direction

The user endorsed a recipe system with abstract, compatible ingredient slots. Each slot permits more than one eligible material or component. Instead of making a different blueprint for every material tier, the same recipe accepts different choices.

```mermaid
flowchart TD
    A["Recipe or blueprint"] --> B["Permitted material and component slots"]
    C["Inventory and available materials"] --> B
    B --> D["Intrinsic base stats and trade-offs"]
    E["Engineering skill"] --> F["Craftsmanship or execution"]
    G["Workbench, perks and optional familiarity"] --> F
    D --> H["Final crafted item"]
    F --> H
    I["Compatible mods"] --> H
    H --> J["Equipment stats"]
    K["Character proficiency"] --> L["Effective gameplay performance"]
    J --> L
```

Example abstract pistol slots discussed include metal/frame material, spring/component category, grip, and optional electronics. These are fictional game inventory abstractions, not instructions for constructing a real weapon. Slot names, number of slots, and permitted ingredient definitions may vary by recipe. The actual existing Unity weapon model need not expose or swap these physical parts.

The same philosophy applies beyond weapons:
- A furniture recipe can accept different frame and surface materials.
- A piece of equipment may accept alternative fictional electronics or power materials.
- A workbench can improve available options.

### 7.2 Materials determine potential and inherent properties — confirmed direction

The key distinction agreed in the conversation:

- **Material selection determines what an item is made of, its base stats and material-specific properties.**
- **Craftsmanship determines how well it is made.**
- **Engineering provides the ability and execution to craft it.**
- Optional design-specific familiarity may further optimize that design; its existence as a separate mechanical score is unresolved.

Two items of equal quality need not have equal stats.

| Example | Base damage | Example quality |
|---|---:|---|
| Iron-based pistol | 10 | Uncommon |
| Steel-based pistol | 20 | Uncommon |

User's example: Steel tier 2 plus Standard Grip tier 2 and Engineering 20 might reach an illustrative quality score of 40; Iron tier 1 plus Bad Grip tier 1 and Engineering 40 might also reach a score of 40. They may both be Uncommon, but their inherent base damage differs. Earlier concerns that higher Engineering might compensate for lower materials are alleviated by separating these layers.

A hypothetical craftsmanship multiplier of 1.2 would yield an Uncommon Iron pistol with 12 damage and an Uncommon Steel pistol with 24 damage. This 1.2 is **illustrative only**. Another model discussed later was a capped potential/extraction percentage: a beginner realizes 80% of a 20-damage material combination (16), while a master realizes 99% (19.8, rounded only at the chosen display/combat stage). The multiplier-above-base and bounded-extraction models are competing examples, not simultaneous confirmed systems.

### 7.3 Material examples and trade-offs — proposals

The user's interest is that materials should matter throughout the game. Finding a better material or component can make existing recipes more interesting. Material values below are illustrative fictional gameplay stats from the discussion, not validated specifications.

| Material | Example game attributes | Purpose/trade-off |
|---|---|---|
| Iron | 10 damage potential; earlier examples used durability 80 or 100 | Accessible starting material |
| Steel | 18–20 damage potential; example durability 120–180 | More capable base |
| Reinforced steel | Improved durability, possibly heavier | Better durability with trade-off |
| Titanium | Example damage 18, durability 160; lighter | Handling/weight advantages instead of strictly higher damage |
| Alien alloy | Extremely high potential, special energy properties or access to mods | Scarcer, advanced material |

Component variants were also discussed in abstract gameplay terms:
- Basic versus advanced or flexible component: reliability, speed, durability, and cost trade-offs; the user specifically suggested basic versus flexible steel springs.
- Standard, rubber or polymer grip categories: examples of differences in handling or weight.
- Fictional basic, military or exotic energy modules: energy efficiency and quality potential.
- The player may preserve rare components for a different project, so cheaper options should be meaningful rather than merely traps.

Avoid making every new material a universally dominant upgrade; trade-offs can sustain choice. The actual data-driven attributes and balance weights are not defined.

### 7.4 Craftsmanship and quality — direction, exact model open

Early suggestions:
- Traditional rarity labels Common, Uncommon, Rare, Epic, Legendary.
- Chance-based quality that improves at high Engineering.
- A first-time quality progression meter leading to guaranteed results after repeated crafts.
- Guaranteed quality obtained by paying higher-quality materials.
- A deterministic score based on Engineering + material quality + workbench + recipe mastery + perks + optional buffs.

The user preferred the deterministic **material-slot** system and supported same-quality items having different material-derived stats. The discussion questioned whether a separate rarity or quality system is even needed beyond craftsmanship, materials, mods, and proficiency.

Examples of score-based quality (illustrative, not final):

| Score | Example tier |
|---|---|
| 0–99 | Common |
| 100–199 | Uncommon |
| 200–349 | Rare |
| 350–499 | Epic |
| 500+ | Legendary |

Example score: Engineering +90, recipe familiarity +40, Workbench II +30, materials +50, perk +20 = 230, giving Rare in this provisional table. Another user's example called 40 points Uncommon, explicitly demonstrating that the numbers were hypothetical and **not a finalized threshold table**.

Other labels proposed: Crude, Standard, Fine, Precision, Masterwork; or Poor, Standard, Refined, Exceptional, Masterwork. Higher-quality craft should reflect construction, not necessarily loot rarity. No final nomenclature, color scheme, score weights, or mapping is chosen. It is possible to expose a score or percentage rather than use colored RPG rarities.

Also debated:
- Weight material quality heavily (e.g. 50% materials / 25% engineering / 15% familiarity / 10% workbench). Not adopted; this may conflate inherent properties and craftsmanship.
- Engineering primarily improves efficiency rather than magically changing the nature of a material.
- Potential score examples of 100 / 180 / 260 / 420 for iron / steel / titanium / alien alloy. Recipe experience and Engineering could extract a percentage, but **not confirmed**.
- Pure quality RNG would force repeated crafts until a rare result appeared; the user liked deterministic prediction rather than wasting resources on chance. Random loot properties are a separate question.

### 7.5 Crafting interface — confirmed direction and candidate UX

The user proposed auto-filling recipe slots with the best available compatible materials and showing the resultant quality score. The assistant cautioned that this might consume a valuable resource unexpectedly; suggested controls include Best, Cheapest, or Last Used.

![Concept mockup of recipe selection, material slots and projected crafting result](images/crafting_interface.png)

*Concept mockup only. Slot names, stats, labels and buttons are not final requirements. The illustration uses a fictional game item and abstract component inventory choices.*

Example player flow:
1. Select the recipe or blueprint.
2. See required slot categories and eligible inventory materials.
3. Auto-fill or manually choose material/component variants.
4. See a projected outcome with inherent stats and craftsmanship shown separately.
5. Confirm the craft; consume the actual selected materials and grant appropriate XP.
6. Obtain the crafted item and first-discovery bonus if applicable.

**Open:** Default auto-fill priority, explicit confirmation before spending rare materials, how to handle insufficient stock, whether a stack of crafted items shares one selected input profile, and how to compare different choices that are better for different stats. Do not treat “best” as a single obvious algorithm without defining priorities.

### 7.6 Example: same recipe over an entire playthrough

| Phase | Selected material choices | Expected direction |
|---|---|---|
| Early | Iron/steel, basic components and grip | Accessible, functional weapon |
| Mid | Reinforced steel, more specialized components | Better inherent stats and trade-offs |
| Late | Advanced alloys, quality components and fictional advanced electronics | More potential, customized outcome, still the same weapon family |

A better Engineer with inferior materials can create an excellent version of the weaker material item, while a lesser Engineer with premium materials can produce a different base potential at a similar quality score. Neither should automatically dominate every stat.

### 7.7 Recipe or platform familiarity — unresolved architecture

The conversation used “Recipe Mastery,” “Platform Mastery,” and weapon proficiency at different points. Preserve the intent but do not implement three overlapping automatic stat ladders without a decision.

- Earlier recipe mastery idea: 0–10 ranks improves the designed item's base stats; the player chooses which recipes to invest in.
- Earlier suggestion: repeated manufacturing alone unlocks design familiarity, e.g. improved designs at 10/25/50 crafts; this risked wasting resources and surplus weapons.
- User subsequently favored raising weapon-specific mastery by using, disassembling, repairing, and crafting the same weapon type, alongside Engineering.
- Later distinction: Engineering capabilities vs combat skill; using a weapon must teach the combat part. One action can train multiple relevant systems.
- Proposal: design-specific recipe familiarity as a small additional factor in craftsmanship. Could be useful if it has a distinct role, but is not a confirmed separate progression bar.

An earlier suggested cap on platform mastery based on Engineering, such as `floor(Engineering / 10)`, was reconsidered; it conflicts with a player finding and shooting a weapon without being an engineer. Engineering may gate what the player can manufacture or research, without gating the combat skill. Exact technical familiarity requirements remain open.

## 8. Visual weapon modifications and Unity feasibility

### 8.1 Initial problem and selected art direction — confirmed

C.Ark should have a limited number of weapon models, with visually noticeable upgrades. The user suggested kitbashing using sci-fi parts or real-looking electronics. Low Engineering skill should produce crude, visibly improvised electronic modifications. High Engineering skill should produce clean, professional-looking modifications with electronics concealed.

The user cited Unity Asset Store **Electronics Components Vol. 1–3** as an example asset pack for low-level exposed components:
<https://assetstore.unity.com/packages/3d/props/electronics/electronics-components-vol-1-3-253046>

The link is preserved as the user's reference, not as a verified inventory or license audit. Whether the pack is owned, compatible with the project's render pipeline, or licensed for intended use was not established here.

![Same fictional sci-fi sidearm at novice, journeyman and master craftsmanship levels](images/weapon_craftsmanship.png)

*Concept mockup; the three panels demonstrate the intended visual quality gradient on an approximately consistent original sidearm silhouette. Actual asset sockets and attachment meshes remain to be designed.*

### 8.2 Visual progression

| Skill / craftsmanship | Visual direction |
|---|---|
| Low | Visible circuit boards, exposed decorative wires, external battery/module, rough brackets, mismatched plates, improvised mounts |
| Intermediate | Organized wiring, partial casing, purposeful mounting, cleaner overall silhouette |
| High | Compact, well-fitted closed housings, concealed electronics, coherent materials, professional assembly |
| Master-level | Refined integration, subtle status lights and polished visual design; optional highly advanced aesthetic |

Original examples such as floating magnetic rails, nanotechnology, alien-looking materials, and unusual moving parts were aesthetic proposals, not required. The user values the contrast between exposed and hidden electronics, not necessarily increasingly bulky additions. Visual implementation should communicate quality rather than make the gun look progressively messier.

### 8.3 Feasible art pipeline — proposed

The player may modify equipment, but the available models are complete meshes rather than interchangeable parts. Use a data-driven representation and cosmetic attachment prefabs:
- A small base weapon library (earlier brainstorming examples: 5–8 weapon types).
- Reusable visual attachments such as scopes, decorative circuitry, enclosed equipment housings, status panels, cooling fins, decorative cables, or battery modules.
- Per-weapon attachment points for compatible visual modifications, placed by the developer.
- Material/shader variants and optional VFX for technology and craftsmanship.
- Attachment-style variants for stages: novice exposed → intermediate organized → master enclosed.
- Avoid full modular receiver/barrel/stock reconstruction or expecting to procedurally create arbitrary fitted housings for all existing models.

Earlier suggestions of 30–50 reusable sci-fi modules or 50–100 variants were rough scope examples, not production targets. The need to preserve the user’s limited artistic bandwidth is a real constraint. Start with one or two base meshes and a small representative set before committing to a large asset library.

### 8.4 Visual and gameplay separations — open

- A recipe may have abstract material slots even if the mesh cannot display individual material parts.
- A material change may alter stats without a mesh change; use skin/material effects when viable.
- An installed mod must not necessarily be a replaceable functional mesh section; it may be a separate visual module.
- Decide whether visual craftsmanship uses the level at creation/modification or changes retroactively when the creator gains skill. Previous examples imply the item's crafting/modding history matters, but no final choice was made.
- Decide how multiple attachments coexist, avoid collision, overlap, first-person camera obstruction, bad clipping, or incompatible socket layouts. The user’s earlier HDRP FPS rendering project is outside this conversation's scope.
- Decide whether additional mod slots represent global player capabilities or immutable capacities recorded on the equipment. Found items with more slots, reinstallation, and removing perks are unresolved.

## 9. System architecture and data model

### 9.1 Conceptual dependencies

```mermaid
flowchart LR
    A["Actions and events"] --> X["Skill XP"]
    X --> S["Skill level and stage"]
    S --> B["Automatic bonuses"]
    S --> U["Regular unlock eligibility"]
    S --> V["Advancement eligibility"]
    U --> C["Engineering capabilities"]
    V --> C
    C --> R["Recipe and mod availability"]
    R --> F["Crafting evaluator"]
    M["Inventory material selections"] --> F
    K["Workbench and optional craftsmanship factors"] --> F
    F --> I["Item instance"]
    I --> J["Visual presentation"]
    I --> P["Combat performance"]
    B --> P
    T["Weapon proficiency"] --> P
    I --> D["Disassembly or repair"]
    D --> X
```

This diagram is an architectural design aid, not existing code. A single shared skill definition mechanism can support both combat and non-combat rewards without generating a giant perk tree.

### 9.2 Suggested data entities — proposal

| Entity | Conceptual fields / responsibility |
|---|---|
| SkillDefinition | ID, category, XP curve, stage definitions, automatic stat growth, regular point interval, advancement rules |
| PlayerSkillState | Skill ID, current level, current/cumulative XP, unspent skill and advancement points, unlocked node IDs |
| StageDefinition | name, bounds, BaseExp, multiplier, extra rank rewards |
| UnlockDefinition | ID, description, required stage/level, point cost, effects, optional prerequisites |
| AdvancementDefinition | separate points, eligibility and dependencies, powerful capability effect |
| RecipeDefinition | recipe ID, output family, slot categories, prerequisites, ordinary XP |
| MaterialDefinition | ID, compatible categories, abstract base stat effects, optional intrinsic quality/trade-offs |
| ItemInstance | recipe ID, selected material IDs, resolved intrinsic/crafted stats, quality/craftsmanship, condition, mods, visual metadata |
| ModDefinition | compatibility, gameplay effect, optional visual prefab / variant and capability requirement |
| FirstActionTracking | first successful craft and first disassembly state by chosen discovery identity |
| Optional FamiliarityState | recipe/platform familiarity, if its distinct technical role is adopted |

```mermaid
erDiagram
    SKILL_DEFINITION ||--o{ PLAYER_SKILL_STATE : defines
    SKILL_DEFINITION ||--o{ UNLOCK_DEFINITION : offers
    SKILL_DEFINITION ||--o{ ADVANCEMENT_DEFINITION : offers
    RECIPE_DEFINITION ||--o{ RECIPE_SLOT : requires
    RECIPE_DEFINITION ||--o{ ITEM_INSTANCE : produces
    ITEM_INSTANCE ||--o{ MATERIAL_SELECTION : records
    MATERIAL_DEFINITION ||--o{ MATERIAL_SELECTION : selected
    RECIPE_SLOT ||--o{ MATERIAL_SELECTION : fills
    ITEM_INSTANCE ||--o{ INSTALLED_MOD : contains
    MOD_DEFINITION ||--o{ INSTALLED_MOD : defines
```

The entities are logical—not database tables the game is required to use. Unity ScriptableObjects or other serialized definitions, plus player/item save data, are plausible but not selected implementation commitments. No repository changes are part of this document.

### 9.3 Crafting action sequence — proposed

```mermaid
sequenceDiagram
    participant P as Player
    participant UI as Crafting UI
    participant E as Recipe Evaluator
    participant INV as Inventory
    participant S as Skill System
    participant O as Item Output
    P->>UI: Select recipe and material choices
    UI->>E: Request deterministic preview
    E->>INV: Check compatible ingredients and stock
    E->>S: Read Engineering capabilities
    E-->>UI: Project intrinsic stats and craftsmanship
    P->>UI: Confirm craft
    UI->>E: Validate requirements again
    E->>INV: Consume selected inputs
    E->>O: Create item with resolved attributes
    E->>S: Award crafting XP and first-craft bonus
    S-->>UI: Report progress and unlocks
    O-->>UI: Show result
```

This sequence highlights a useful invariant: the preview should agree with the resulting item unless explicitly disclosed randomness or a changed game state affects it. Validation at confirmation avoids stale or unavailable ingredient selections. Handle failure atomically to avoid lost resources, duplicated items or repeated first-time XP.

## 10. Rejected, superseded, and uncertain directions

| Idea | Decision or current disposition |
|---|---|
| One huge skill tree for each of the 100-level skills, +1 point every level | **Superseded** by automatic per-level improvement, periodic skill-specific points and small advancement trees. |
| Forced permanent early Engineering specialization | No final respec policy; user does not want all choices unlocked automatically. Avoid confusing single-player progression with competitive permanent builds. |
| Separate plasma unlock repeated for every weapon family | **Not favored**; shared technology unlock instead. |
| Engineering directly gives general pistol combat damage | **Not favored**; weapon proficiency should do that, while crafting stats can improve the item itself. |
| Strict Engineering cap on all weapon proficiency | Earlier suggestion reconsidered; not confirmed, and alienates found-weapon users. |
| Full weapon mesh modularity, freely swappable functional parts | **Not feasible now** given existing models and limited art capacity. Attachments, skins, VFX, kitbash modules instead. |
| Lower XP from a specific recipe just because player's level is higher | Discussed; user favored fixed reward model. |
| XP only for first disassembly | **Rejected** by user; repeat disassembly should award reduced XP. |
| Prohibit repeated craft/disassemble | **Rejected** by user; allowed with genuine material loss. |
| XP only for first repair | **Not selected**; small repeatable repair XP preferred. |
| Lose level-up excess XP | **Not favored**; overflow should not punish high-value accomplishments. |
| RNG-based rarity as primary crafted quality mechanism | **Not favored**; deterministic material selection/prediction is the latest direction. |
| Quality exactly equals damage; higher Engineering can erase material differences | **Superseded** by separate inherent material stats and craftsmanship. |
| Recipe mastery as a mandatory extra 0–10 grind | Preliminary idea; later platform proficiency and recipe-familiarity relationship not resolved. |
| Every platform/technology combination automatically exists | Earlier rhetorical suggestion, not a requirement; assets and compatibility determine support. |

## 11. Outstanding decisions, risks, and edge cases

### 11.1 Highest-priority design decisions

| ID | Question / decision | Why it matters |
|---|---|---|
| Q01 | Resolve XP row indexing and 128,000 Grandmaster special reward. | Prevents off-by-one leveling, cap bugs and invalid total XP calculation. |
| Q02 | Determine unlock cadence by skill category, points per advancement (1 or 2), prerequisites, total available choices, level-1 point policy. | Preserves meaningful rewards without overwhelming the player. |
| Q03 | Decide whether technical recipe familiarity is a separate stat, and how crafting/disassembly/repair affect combat mastery if at all. | Avoids duplicated progression and non-combat actions creating combat expertise. |
| Q04 | Define item stat and craftsmanship formulas and names; choose bounded extraction vs multiplier or another method. | Predictable crafting requires clear separation of base stats and quality. |
| Q05 | Define eligible materials per slot, base stat effects, compatible mods and the crafting preview. | Controls complexity and makes material choices meaningful. |
| Q06 | Define how technology and recipes are unlocked: research, advancement nodes, discoveries, or all combined. | Controls access and avoids redundant unlock branches. |
| Q07 | Balance XP/time/materials including inexpensive repeat recipes and recovery buffs. | Prevents one trivial task from dominating progression. |
| Q08 | Clarify first disassembly base and 80% XP cap; repair scaling with condition; rounding. | Correct reward accounting and anti-exploit behavior. |
| Q09 | Set auto-fill default and rare-resource safeguards. | Prevent accidental expenditure and confusing previews. |
| Q10 | Decide how optional crafting/Engineering is versus required for the story/endgame. | Non-engineer players must still have viable equipment. |
| Q11 | Decide attachment compatibility, craftsmanship-driven visual variants, and whether quality is recorded or recalculated. | Art pipeline and consistency. |
| Q12 | Determine respec, post-cap XP, and whether enough points exist to unlock a subset or all options. | Single-player progression identity, agency and long-term goals. |

### 11.2 Additional balancing and implementation risks

- A material recovery cap near 90% and craft-cost reductions can interact to create net resources, especially if refunds are based on nominal recipe costs rather than amounts actually spent.
- Integer material rounding: if a required quantity is one, rounding a 50–90% refund upward might yield the entire ingredient; if rounded down, tiny stacks may never recover anything. Track and test a clear policy.
- Recipe modifiers and material substitution: identify whether salvage returns actual selected inputs, a fixed list, or generic recovered materials. Do not silently grant a better material than used.
- Track first-time bonuses by a stable chosen identity. Does crafting with different metal count as a new recipe? Do technology variants count separately? Are several outputs in a batch all first crafts? Decisions needed.
- Ensure UI previews handle insufficient/incompatible materials, changing inventory, station availability, and hidden bonuses.
- Ensure award is tied to successful committed actions, not preview, canceled crafts, drop/pickup loops, repeated reloads, or duplicate event delivery.
- A deterministic quality score needs normalization when recipes use different slot counts; otherwise extra slots could inflate quality scores independently of skill.
- Mixing intrinsic stats, crafting quality, item mods, and combat skill requires explicit additive/multiplicative order, caps and rounding. Maintain separate UI explanations.
- Rate at which a player performs activities can differ greatly between combat and crafting. A single numerical curve might be shared, but XP reward scales by skill need separate balancing. No final real-time-to-level targets were chosen.
- The previous suggestion of ~30–50 hours for a main combat skill and ~80–150 hours for Engineering was illustrative, not agreed pacing. Most normal playthroughs need not hit level 100 in every skill.
- Availability of crafting materials and recipes across the ship is not defined. Late-game abundance may convert early recipes into an efficient grind.
- Determine whether used/found weapons can be disassembled or repaired without the same Engineering gates as crafting them, and what happens when an item cannot be restored.
- Promotion bonuses must feel powerful, but mandatory best-in-slot options could become false choices; balance between foundational access and specialization.
- If a player receives only a few points, large irreversible choices may feel more punishing than intended for a single-player exploration RPG.
- Do not require every potential platform × technology × material combination to have a bespoke model; test compatibility first and use abstract data when visual differentiation is impractical.

## 12. Development roadmap and current status

### 12.1 Current project status

This conversation is **design and brainstorming only**. The user reconstructed the lost skill-rank spreadsheet, refined XP formulas, selected a simplified reward structure, and endorsed abstract recipe material slots plus distinct craftsmanship. They have not supplied working code, an implemented Unity system, tested perk trees, an agreed catalogue of all recipes, or a finished combat economy. The prior chart is historical evidence; the new images are illustrative mockups, not shipped game assets.

### 12.2 Suggested implementation order — not a confirmed schedule

| Phase | Work | Validation goal |
|---|---|---|
| 1 — Resolve rules | Agree XP indexing, level cap, advancement award cadence and technical versus combat familiarity; freeze a baseline. | Unit tests for level-up, overflow and boundaries. |
| 2 — Minimal skill prototype | Build a data-driven skill definition and XP event system with Engineering and Pistol plus one non-combat activity. | Each action correctly trains relevant skills; no overflow loss before cap. |
| 3 — Basic crafting vertical slice | One simple weapon recipe and one non-weapon recipe (e.g. furniture), abstract slots, two material variants, deterministic preview. | Same recipe with different selections produces different base stats; preview matches output. |
| 4 — Maintenance and economy | Add disassembly, first-time tracking, material returns, repair and resource costs. | No infinite resources or excessively cheap XP via repeat loops, including rounding and buffs. |
| 5 — Unlocks and Advancements | Implement compact list/tab, mastery bonuses, few major nodes and prerequisites. | Every level and milestone is rewarding; no overwhelming point spam. |
| 6 — Weapon art proof | Use one existing complete base model and a few reusable external/integrated-looking visual variants. | Readable craftsmanship difference with no mesh replacement or clipping problems. |
| 7 — Wider progression | Additional platforms, shared technologies, recipes, materials, workbenches, and non-combat skills in small increments. | Early platforms remain viable; found equipment users can succeed. |
| 8 — Playtest and tune | Record XP/minute, costs, activities per level, time per rank, frequency of surplus items, material use and build diversity. | Adjust data rather than repeatedly redesign formula; confirm stage rewards are worth the effort. |

### 12.3 Recommended validation cases — proposals

- Craft the first 80 XP pistol at level 1: exactly 100 XP and level 2; three repeated crafts advance once and carry 40 XP.
- Test each rank transition against the final displayed table; verify selected level-100 policy and no level 101.
- Trigger a large XP reward; test multiple level-ups and multiple milestones crossed.
- First craft and first disassembly give independent bonuses only when intended, including saves and batch crafts.
- Compare iron vs steel with the same craftsmanship; different inherent damage can have equal quality labels.
- Compare two Engineering levels using the same materials; craftsmanship reflects proficiency but does not convert weaker material into stronger material.
- Compare found and crafted weapons: user can shoot both and earn relevant combat XP independently of Engineering.
- Compare specialist and generalist over the same playtime and enemy difficulty.
- Test repeat craft/disassemble at 50% and 90% recovery, with cost reducers and all proposed XP modifiers.
- Test repairs at full condition, minor damage and major damage.
- Test compatible slots, partial material stock, rare-resource selection, cancellation, preview and confirmation consistency.
- Test low/high Engineering visual versions on a full model, including attachment overlap and first-person visibility.
- Test technology research or unlock prerequisites where multiple families use the same technology.

## 13. Reference points discussed

These titles informed the discussion by analogy only. No external research or current game-documentation verification was needed for this retrospective; do not treat specific historical gameplay claims in the chat as independently verified.

| Reference | Concept discussed | How C.Ark differs |
|---|---|---|
| RuneScape | Use-based skills, fixed activity XP, high-level rewards and increasing XP requirements | Stage-local staircase curve, customizable crafting, separate advancement rewards |
| Skyrim | Practice-based progression; more difficult/value-rich crafting as higher XP examples | Deterministic material slots, compact skill-specific unlocks |
| Path of Exile | Spending points, incremental nodes, big milestone nodes | Large tree per skill abandoned; occasional small choices |
| Fallout 4 | Found weapons, mod access via crafting perks such as Gun Nut/Science!, separate use and modification | No dependence on swappable weapon meshes; abstract slots and generic attachments |
| Tainted Grail: The Fall of Avalon | User's reference to a small additional tree in water-region content | Separate compact original Advancements tab; not copied visually |
| World of Warcraft | Profession skill-up chance/gray recipes as contrast | Fixed craft XP is favored over level-based reward reduction |
| Kingdom Come: Deliverance, Monster Hunter, Elden Ring, Cyberpunk 2077, Minecraft mods | General comparisons to practice, specialization and progression | References only; no specific mechanics adopted solely from them |

## Appendix A. Final complete XP worksheet

The following values reproduce the user-selected final table. The `XP row` column is the rounded value generated by §2.2 (with 128,000 as the fixed row 100). Running total is a derived sum of all displayed rows, not an asserted “XP already earned at this level.” All rows are included so the design can be reconstructed without the original spreadsheet.

| Level | Stage | BaseExp | Multiplier | Stage start | XP row | Running sum |
|---:|---|---:|---:|---:|---:|---:|
| 1 | Beginner | 100 | 1 | 1 | 100 | 100 |
| 2 | Beginner | 100 | 1 | 1 | 200 | 300 |
| 3 | Beginner | 100 | 1 | 1 | 300 | 600 |
| 4 | Beginner | 100 | 1 | 1 | 400 | 1,000 |
| 5 | Beginner | 100 | 1 | 1 | 500 | 1,500 |
| 6 | Beginner | 100 | 1 | 1 | 600 | 2,100 |
| 7 | Beginner | 100 | 1 | 1 | 700 | 2,800 |
| 8 | Beginner | 100 | 1 | 1 | 800 | 3,600 |
| 9 | Beginner | 100 | 1 | 1 | 900 | 4,500 |
| 10 | Beginner | 100 | 1 | 1 | 1,000 | 5,500 |
| 11 | Apprentice | 130 | 1.01 | 11 | 1,430 | 6,930 |
| 12 | Apprentice | 130 | 1.01 | 11 | 1,576 | 8,506 |
| 13 | Apprentice | 130 | 1.01 | 11 | 1,724 | 10,230 |
| 14 | Apprentice | 130 | 1.01 | 11 | 1,875 | 12,105 |
| 15 | Apprentice | 130 | 1.01 | 11 | 2,029 | 14,134 |
| 16 | Apprentice | 130 | 1.01 | 11 | 2,186 | 16,320 |
| 17 | Apprentice | 130 | 1.01 | 11 | 2,346 | 18,666 |
| 18 | Apprentice | 130 | 1.01 | 11 | 2,509 | 21,175 |
| 19 | Apprentice | 130 | 1.01 | 11 | 2,675 | 23,850 |
| 20 | Apprentice | 130 | 1.01 | 11 | 2,844 | 26,694 |
| 21 | Apprentice | 130 | 1.01 | 11 | 3,016 | 29,710 |
| 22 | Apprentice | 130 | 1.01 | 11 | 3,191 | 32,901 |
| 23 | Apprentice | 130 | 1.01 | 11 | 3,369 | 36,270 |
| 24 | Apprentice | 130 | 1.01 | 11 | 3,551 | 39,821 |
| 25 | Apprentice | 130 | 1.01 | 11 | 3,736 | 43,557 |
| 26 | Journeyman | 180 | 1.01 | 26 | 4,680 | 48,237 |
| 27 | Journeyman | 180 | 1.01 | 26 | 4,909 | 53,146 |
| 28 | Journeyman | 180 | 1.01 | 26 | 5,141 | 58,287 |
| 29 | Journeyman | 180 | 1.01 | 26 | 5,378 | 63,665 |
| 30 | Journeyman | 180 | 1.01 | 26 | 5,619 | 69,284 |
| 31 | Journeyman | 180 | 1.01 | 26 | 5,865 | 75,149 |
| 32 | Journeyman | 180 | 1.01 | 26 | 6,114 | 81,263 |
| 33 | Journeyman | 180 | 1.01 | 26 | 6,368 | 87,631 |
| 34 | Journeyman | 180 | 1.01 | 26 | 6,627 | 94,258 |
| 35 | Journeyman | 180 | 1.01 | 26 | 6,890 | 101,148 |
| 36 | Journeyman | 180 | 1.01 | 26 | 7,158 | 108,306 |
| 37 | Journeyman | 180 | 1.01 | 26 | 7,430 | 115,736 |
| 38 | Journeyman | 180 | 1.01 | 26 | 7,707 | 123,443 |
| 39 | Journeyman | 180 | 1.01 | 26 | 7,989 | 131,432 |
| 40 | Journeyman | 180 | 1.01 | 26 | 8,276 | 139,708 |
| 41 | Journeyman | 180 | 1.01 | 26 | 8,568 | 148,276 |
| 42 | Journeyman | 180 | 1.01 | 26 | 8,865 | 157,141 |
| 43 | Journeyman | 180 | 1.01 | 26 | 9,167 | 166,308 |
| 44 | Journeyman | 180 | 1.01 | 26 | 9,473 | 175,781 |
| 45 | Journeyman | 180 | 1.01 | 26 | 9,786 | 185,567 |
| 46 | Journeyman | 180 | 1.01 | 26 | 10,103 | 195,670 |
| 47 | Journeyman | 180 | 1.01 | 26 | 10,426 | 206,096 |
| 48 | Journeyman | 180 | 1.01 | 26 | 10,754 | 216,850 |
| 49 | Journeyman | 180 | 1.01 | 26 | 11,088 | 227,938 |
| 50 | Journeyman | 180 | 1.01 | 26 | 11,428 | 239,366 |
| 51 | Expert | 270 | 1.02 | 51 | 13,770 | 253,136 |
| 52 | Expert | 270 | 1.02 | 51 | 14,321 | 267,457 |
| 53 | Expert | 270 | 1.02 | 51 | 14,888 | 282,345 |
| 54 | Expert | 270 | 1.02 | 51 | 15,472 | 297,817 |
| 55 | Expert | 270 | 1.02 | 51 | 16,074 | 313,891 |
| 56 | Expert | 270 | 1.02 | 51 | 16,694 | 330,585 |
| 57 | Expert | 270 | 1.02 | 51 | 17,332 | 347,917 |
| 58 | Expert | 270 | 1.02 | 51 | 17,988 | 365,905 |
| 59 | Expert | 270 | 1.02 | 51 | 18,665 | 384,570 |
| 60 | Expert | 270 | 1.02 | 51 | 19,360 | 403,930 |
| 61 | Expert | 270 | 1.02 | 51 | 20,077 | 424,007 |
| 62 | Expert | 270 | 1.02 | 51 | 20,814 | 444,821 |
| 63 | Expert | 270 | 1.02 | 51 | 21,573 | 466,394 |
| 64 | Expert | 270 | 1.02 | 51 | 22,354 | 488,748 |
| 65 | Expert | 270 | 1.02 | 51 | 23,157 | 511,905 |
| 66 | Expert | 270 | 1.02 | 51 | 23,983 | 535,888 |
| 67 | Expert | 270 | 1.02 | 51 | 24,834 | 560,722 |
| 68 | Expert | 270 | 1.02 | 51 | 25,708 | 586,430 |
| 69 | Expert | 270 | 1.02 | 51 | 26,608 | 613,038 |
| 70 | Expert | 270 | 1.02 | 51 | 27,534 | 640,572 |
| 71 | Expert | 270 | 1.02 | 51 | 28,486 | 669,058 |
| 72 | Expert | 270 | 1.02 | 51 | 29,465 | 698,523 |
| 73 | Expert | 270 | 1.02 | 51 | 30,471 | 728,994 |
| 74 | Expert | 270 | 1.02 | 51 | 31,506 | 760,500 |
| 75 | Expert | 270 | 1.02 | 51 | 32,571 | 793,071 |
| 76 | Expert | 270 | 1.02 | 51 | 33,665 | 826,736 |
| 77 | Expert | 270 | 1.02 | 51 | 34,790 | 861,526 |
| 78 | Expert | 270 | 1.02 | 51 | 35,947 | 897,473 |
| 79 | Expert | 270 | 1.02 | 51 | 37,136 | 934,609 |
| 80 | Expert | 270 | 1.02 | 51 | 38,358 | 972,967 |
| 81 | Master | 610 | 1.02 | 81 | 49,410 | 1,022,377 |
| 82 | Master | 610 | 1.02 | 81 | 51,020 | 1,073,397 |
| 83 | Master | 610 | 1.02 | 81 | 52,675 | 1,126,072 |
| 84 | Master | 610 | 1.02 | 81 | 54,376 | 1,180,448 |
| 85 | Master | 610 | 1.02 | 81 | 56,124 | 1,236,572 |
| 86 | Master | 610 | 1.02 | 81 | 57,920 | 1,294,492 |
| 87 | Master | 610 | 1.02 | 81 | 59,765 | 1,354,257 |
| 88 | Master | 610 | 1.02 | 81 | 61,661 | 1,415,918 |
| 89 | Master | 610 | 1.02 | 81 | 63,609 | 1,479,527 |
| 90 | Master | 610 | 1.02 | 81 | 65,611 | 1,545,138 |
| 91 | Master | 610 | 1.02 | 81 | 67,666 | 1,612,804 |
| 92 | Master | 610 | 1.02 | 81 | 69,778 | 1,682,582 |
| 93 | Master | 610 | 1.02 | 81 | 71,947 | 1,754,529 |
| 94 | Master | 610 | 1.02 | 81 | 74,175 | 1,828,704 |
| 95 | Master | 610 | 1.02 | 81 | 76,464 | 1,905,168 |
| 96 | Master | 610 | 1.02 | 81 | 78,814 | 1,983,982 |
| 97 | Master | 610 | 1.02 | 81 | 81,228 | 2,065,210 |
| 98 | Master | 610 | 1.02 | 81 | 83,706 | 2,148,916 |
| 99 | Master | 610 | 1.02 | 81 | 86,252 | 2,235,168 |
| 100 | Grandmaster | 128,000 (fixed) | — | 100 | 128,000 | 2,363,168 |

## Appendix B. Deliverable layout and image provenance

Extract the companion ZIP beside this Markdown file, so that each relative link resolves:

```text
project_summary.md
images/
    original_xp_curve.png
    final_xp_curve.png
    weapon_craftsmanship.png
    crafting_interface.png
    skill_progression_interface.png
```

| Image | Source | Status |
|---|---|---|
| `original_xp_curve.png` | Original chart shared by user earlier in this conversation, preserved as supplied | Historical screenshot of older parameter choices |
| `final_xp_curve.png` | Calculated from the confirmed final stage table | Derived visualization; display row indexing caveat applies |
| `weapon_craftsmanship.png` | Generated for this documentation | Conceptual visual mockup |
| `crafting_interface.png` | Generated for this documentation | Conceptual UI mockup |
| `skill_progression_interface.png` | Generated for this documentation | Conceptual UI mockup |

The generated concept illustrations convey ideas only. They are not approved production assets, accurate component layouts, finalized UI designs, or additional game requirements.

## Appendix C. Design in one paragraph

C.Ark uses a 1–100 practice-based progression system in which a player earns experience by performing relevant actions, gains small automatic improvements every level, periodically chooses skill-specific unlocks, and spends separate powerful Advancement Points at rank changes. Engineering enables crafting, maintenance, furniture construction, recipes, mods, and shared technologies, while combat proficiency improves the character's performance with a weapon family. The same blueprint can remain viable from early to late game through different compatible material selections, deterministic craftsmanship, personalized mods and actual player use. Repeat crafting, disassembly, and repair may award XP with meaningful costs and small first-time bonuses; the economy still requires balancing. Weapon models stay intact and are visually enhanced with feasible reusable attachments, with rough exposed electronics at low skill and refined enclosed modifications at high skill. The design prioritizes feeling real progression without giant trees, arbitrary weapons becoming obsolete, or requiring mastery in every skill.


