---
tags: []
color: "#f4dc7a"
---

# C.Ark — HoloClash and HoloTactics: Minigame Design Summary

**Project:** Centennial Ark (C.Ark)  
**Document scope:** Entire holographic-minigame brainstorming conversation, including the later visual references and documentation work.  
**Status:** Concept / pre-production. No playable minigame, combat simulator, balance model or multiplayer implementation was produced in this discussion.

## 1. Purpose, scope and design status

### 1.1 Original idea

The user wants an optional minigame within Centennial Ark, a science-fiction RPG set aboard a generation spaceship. The desired role is comparable to the way a good collectible side game encourages a player to seek opponents, build a collection and return to it throughout the main adventure. Gwent was cited as an example of a game that is simple to understand but has a satisfying learning curve; The Eye of Judgment was cited as inspiration for the physical-to-virtual presentation, not as rules to reproduce.

Players would interact with a real, in-world tabletop device. Placing a physical collectible — a card, chip, data shard or another item — onto or into the table causes a miniature battlefield unit to be projected holographically. The minigame should be easy to learn, strategic, exciting, replayable and integrated with the world of C.Ark rather than detached from the RPG.

![Concept sheet showing a recreational holographic table and three proposed HoloClash faction identities.](images/holographic-table-and-factions.png)

*Existing generated concept art. Upper left: a physical tabletop with red and cyan armies. Upper right: Military Corps. Lower left: Xenofauna. Lower right: Corporate Syndicate. The appearances and hardware are illustrative, not approved final designs.*

### 1.2 Requirements and design goals

| ID | Requirement or goal | Status |
|---|---|---|
| R1 | Include one or more enjoyable strategy minigames in C.Ark. | Confirmed direction |
| R2 | Use a table that holographically projects units or miniature battles based on physical collectibles. | Confirmed direction |
| R3 | Rules should be accessible, with a meaningful strategic learning curve. | Confirmed direction |
| R4 | Provide a compelling, satisfying reason to play repeatedly. | Confirmed direction |
| R5 | Include PvE or PvP competitive features, preferably supporting both if scope permits. | Confirmed direction; actual online PvP is not committed |
| R6 | Improve power and options through collectibles obtained during the main RPG. | Confirmed direction |
| R7 | Collectibles can come from quests, defeating NPCs, finding items or crafting them. | Confirmed requirement |
| R8 | Explore both HoloClash and HoloTactics rather than choosing only one. | Confirmed decision |
| R9 | Work on HoloClash first. | Confirmed priority |
| R10 | Support short, legible battles, multiple strategies, visual spectacle, meaningful counters and rewarding collection progression. | Proposed design goals, consistent with the requirements |

### 1.3 Decision terminology

- **Confirmed:** explicitly requested, accepted or rejected by the user as a direction for this conversation.
- **Proposed:** an assistant-generated design idea that was discussed but not separately approved as a final rule.
- **Illustrative:** an example, mockup, placeholder name, statistic, reward or timing that demonstrates possible behavior.
- **Open:** a decision that remains unresolved or requires testing.
- **Rejected:** an idea the user explicitly discarded.

The user asked to work out both games and focus first on HoloClash. They asked to see example matches and develop rarity and progression. Those requests indicate interest in the proposals, not blanket approval of every specific rule, number, faction or unit.

### 1.4 Concept history

| Concept | Core idea | Status |
|---|---|---|
| HoloTactics | Shared small board, adjacency, individual unit placement and in-match fusion. | Active secondary concept |
| Data Drift | Timing-based symbol capture and combo chaining in scrolling lanes. | Rejected |
| HoloClash | Collectible battle chips, energy-limited squad deployment, reveal and automated miniature battle. | Active primary concept |

The names HoloClash and HoloTactics are working titles. Neither game's final terminology, fiction or rules have been locked.

## 2. HoloClash — overall design

### 2.1 Gameplay identity

HoloClash is a proposed collectible squad-based auto-battler. The player builds a squad from a collection of battle chips, spends energy to deploy a formation, reveals it alongside the opponent's formation, and watches the simulated units fight automatically. The main decisions lie in preparation, positioning, squad construction and adaptation rather than direct unit micromanagement.

The brainstorming compared collection/world integration to Gwent, holographic presentation to The Eye of Judgment, automated squad combat to Auto Chess and Teamfight Tactics, and collectible variety/rarity to trading card games. These are broad inspirations, not specifications to reproduce their mechanics or assets.

![HoloClash tabletop gameplay concept: two competing armies and physical battle chips.](images/holoclash_table.png)

*New conceptual gameplay illustration. Placement and battlefield dimensions in artwork are illustrative; the schematic in Section 3 is the clearer proposed grid.*

### 2.2 Main RPG integration loop

```mermaid
flowchart TD
    A["Explore C.Ark and complete RPG activities"] --> B["Discover or earn battle chips"]
    B --> C["Expand and improve collection"]
    C --> D["Select squad and strategy"]
    D --> E["Challenge an opponent"]
    E --> F["Deploy units"]
    F --> G["Watch automated combat"]
    G --> H["Receive match results and eligible rewards"]
    H --> C
    H --> A
```

Exploration should remain valuable even to someone who is already experienced in HoloClash: a new chip or crafting component might unlock a previously impossible synergy, provide a new counter, or serve as a trophy for an accomplishment in the main game.

### 2.3 Physical collectible concept

The proposed term is **battle chip**: a physical, collectible device that contains the data for a particular simulated unit. The table reads it and projects a miniature holographic representation. Cards, shards and similar formats remain acceptable alternatives. Exact chip form factor, slot mechanics, inventory implementation, production technology and deck terminology are not decided.

Potential unit types:
- Infantry, security personnel and military robots.
- Combat and scout drones, heavy mechs, defense installations and artillery.
- Support, repair and shield machines.
- AI entities and corporate security or hacking units.
- Simulated alien creatures, biological weapons and experimental organisms.

The user wants power progression through collecting. Design suggestions emphasize that a stronger collection can offer better combinations, broader strategic choices and selectively stronger units without making equal-budget battles trivial.

## 3. HoloClash battlefield and deployment

### 3.1 Board layout

**Proposed:** a small 3×3 or 4×4 grid. The conversation did not settle whether this means the entire fighting space or the deployment area per player. Later diagrams illustrate two 3×3 zones with front, middle and back rows.

![Illustrative HoloClash battlefield with two 3-by-3 deployment areas and example round-three units.](images/holoclash-battlefield.png)

*Existing schematic, not a finalized game board. Red represents the NPC/opponent, cyan represents the player. The layout uses the example third-round squads.*

| Position | Possible role |
|---|---|
| Front row | Melee, tanks, damage absorption, blocking for fragile allies |
| Middle row | Hybrid/assault units, secondary damage, adjacency synergies |
| Back row | Snipers, artillery, healing and support |

A melee unit may advance to engage, while ranged or support units may stay back; exact movement, targeting, collision and attack range rules remain open. The grid may be purely a deployment tool or remain relevant during combat.

### 3.2 Unit properties

| Property | Meaning | Status |
|---|---|---|
| Attack | Damage inflicted by unit attacks | Proposed core stat |
| Health | Damage the unit can sustain | Proposed core stat |
| Energy Cost | Deployment cost paid from round budget | Proposed core stat |
| Ability | Unique passive, trigger or combat behavior | Proposed core stat |
| Attack speed | Frequency of attacks | Optional, not decided |
| Attack range | How far the unit can engage | Optional, not decided |
| Movement speed | How rapidly mobile units traverse battlefield | Optional, not decided |
| Armor | Damage reduction or additional defensive value | Optional, not decided |
| Shield capacity | A shield pool or defensive layer | Optional, not decided |

The initial design favors a limited number of readable statistics. Any additional attribute should justify its cognitive and implementation cost.

### 3.3 Deployment decisions

Players compare the available energy with their chips' costs, choose which chips to deploy, and position them on legal tiles. Possible considerations include:
- Spend on one expensive centerpiece or several cheaper units.
- Put a durable unit in front of fragile ranged attackers.
- Protect a healer or repair bot so it can sustain the formation.
- Use formation buffs on adjacent allies.
- Spread units to reduce area-damage exposure.
- Protect a slow-charging weapon with cheap blockers.
- Respond to the enemy's earlier strategy.

**Open:** chip copies, tile occupancy, valid placement rules, whether undeployed chips may be swapped, how many chips are available, hand size, draw rules, whether both players lock simultaneously, deployment timer and unused energy behavior.

## 4. HoloClash match flow and combat

### 4.1 Proposed match structure

Best of three rounds; first player to win two rounds wins the match. The third round is required only if the score is 1–1 under the no-draw example.

| Round | Both players' proposed deployment energy |
|---|---:|
| 1 | 6 |
| 2 | 8 |
| 3 | 10 |

The increase lets the opening battle focus on lower-cost options and the later battle showcase larger and more elaborate formations. These values are illustrative, not balanced.

```mermaid
flowchart TD
    A["Start match"] --> B["Allocate round energy"]
    B --> C["Secret deployment by both players"]
    C --> D["Reveal formations and project units"]
    D --> E["Automated battle"]
    E --> F["Determine round outcome"]
    F --> G{"A player has won two rounds?"}
    G -->|Yes| I["Match results"]
    G -->|No| H["Advance round and increase budget"]
    H --> C
    I --> J["Award eligible rewards"]
```

![Existing rendered HoloClash match flowchart.](images/match-flow.png)

The flowchart describes the proposed simple no-draw format. Any alternative draw and tie-break logic must be specified before treating this as a complete state machine.

### 4.2 Round phases

1. **Allocate energy.** Both sides receive the current round's budget.
2. **Secret deployment.** Each player places allowed chips on their side, within available energy.
3. **Reveal.** Both formations become visible and the units appear on the table.
4. **Auto-battle.** Units move, target, attack and use abilities automatically according to their defined behavior.
5. **Resolve.** Determine the winning side and update the match score.
6. **Adapt.** If the match is not over, advance to the next round and deploy again with more energy.
7. **Finish.** Return the result and grant rewards if eligible.

Earlier descriptions said surviving units remain at the end of a round. This could mean remaining on the battlefield for round scoring, not necessarily carrying over to the next round. The example uses a fresh deployment each round, including reusing the same chips. Persistence, destruction/exhaustion and carryover have **not** been finalized.

### 4.3 Combat behavior proposals

| Role | Example automatic behavior |
|---|---|
| Melee | Engage nearby enemies |
| Ranged | Attack at distance |
| Tank | Protect allied damage dealers or absorb attacks |
| Healer/repair | Restore damaged allied units |
| Support | Buff nearby allies or provide shields/armor |
| Control | Disrupt, temporarily disable or manipulate enemy units |
| Swarm | Spawn or deploy multiple small units |
| Heavy artillery | Fire high-power or piercing attacks |

Combat was described as automatically targeting the closest enemy and activating passive abilities. Exact AI logic, ability triggers and real-time vs turn-based simulation are undecided. The player has no direct unit control in the current core proposal, although potential intervention was left as an open question.

### 4.4 Victory and edge cases

The original idea scores surviving units; a side being fully destroyed is an intuitive example of a round ending. A formal round-win condition has not been chosen.

| Scenario | Open rule to specify |
|---|---|
| One side has no surviving units | Whether immediate elimination ends the round |
| Both squads still alive at time limit | Survivor count, total remaining HP, draw or another score |
| Both squads eliminated simultaneously | Draw, deterministic tie-break or replay |
| Neither squad can defeat the other | Timeout/stalemate behavior |
| No valid deployment or zero deployed units | Pass, loss, legal empty squad or automatic fallback |
| Summons survive after parent unit dies | Whether summons count for scoring |
| Draw occurs in best-of-three match | Whether to replay, add rounds or award a match draw |
| Units survive a previous round | Reset, carry over, or exhaust for later rounds |
| Player has unused energy | Discard or carry it forward |

The pseudorules above intentionally do not resolve these questions. No fixed maximum combat duration was decided.

## 5. HoloClash example match

### 5.1 Overview

All example results are narrative illustrations, not calculated combat outcomes. All costs and health values are provisional.

| Round | Player budget | Player cost | NPC cost | Result | Match score (player–NPC) |
|---|---:|---:|---:|---|---|
| 1 | 6 | 5 | 6 | NPC wins | 0–1 |
| 2 | 8 | 8 | 7 | Player wins | 1–1 |
| 3 | 10 | 10 | 10 | Player wins | 2–1 |

### 5.2 Round 1

| Player formation | Cost | NPC formation | Cost |
|---|---:|---|---:|
| Drone Swarm (front) | 2 | Alien Beast (front) | 4 |
| Nano-Repair Bot (back) | 3 | Scout Drone (back) | 2 |
| **Total** | **5** | **Total** | **6** |

The player's Drone Swarm projects three small drones and inflicts some damage on the Alien Beast. The Beast destroys the drones; the repair unit cannot sustain them. The scout eventually reaches the repair bot. The NPC wins with the Beast still standing. The player has one unspent energy (no carryover rule established).

### 5.3 Round 2

| Player formation | Cost | NPC formation | Cost |
|---|---:|---|---:|
| Siege Walker (back) | 5 | Alien Beast | 4 |
| Drone Swarm | 2 | Nano-Healer (back) | 3 |
| Phase Wraith (front) | 1 | — | — |
| **Total** | **8** | **Total** | **7** |

The player adapts and protects a heavy ranged unit instead of focusing only on sustaining drones. The swarm delays the Beast; the Wraith dodges its first hit. The Walker charges and fires a beam that destroys the Beast. The enemy healer cannot salvage the fight. The player wins.

### 5.4 Round 3

| Player formation | Cost | NPC formation | Cost |
|---|---:|---|---:|
| Siege Walker | 5 | Alien Beast | 4 |
| Nano-Repair Bot | 3 | Alien Beast | 4 |
| Drone Swarm | 2 | Scout Drone | 2 |
| **Total** | **10** | **Total** | **10** |

Two Beasts destroy or overwhelm much of the player's swarm. The Walker destroys the first Beast, takes substantial damage, and is sustained by the repair bot. In the example it destroys the final Beast with only 1 HP remaining. Player wins 2–1.

The match demonstrates the intended tension: a predictable budget, readable roles, strategy adaptation and a dramatic close outcome rather than continuous manual commands. It does not prove that the proposed stats or unit abilities are balanced.

## 6. HoloClash example battle chips and strategic roles

### 6.1 Example visual mockups

![Four illustrative collectible chip cards: Drone Swarm, Nano-Repair Bot, Siege Walker and Prototype Titan.](images/battle-chips.png)

*Existing concept mockups. Numbers were introduced only to demonstrate a possible card presentation. They are not simulation-tested.*

| Chip | Rarity in prior example | Energy | Attack | Health | Example ability |
|---|---|---:|---:|---:|---|
| Drone Swarm | Common | 2 | 2 | 3 | Projects three miniature drones |
| Nano-Repair Bot | Rare | 3 | 1 | 5 | Repairs nearby allies |
| Siege Walker | Epic | 5 | 8 | 15 | Piercing laser |
| Prototype Titan | Legendary | 10 | 15 | 30 | Massive armored combat unit |

These visual values are distinct from the example match's narrative outcomes. For instance, total health/damage of a deployed swarm versus each individual drone is not defined. Another earlier description said the Titan drains all available energy; a fixed cost of 10 is only a mockup alternative, not a settled rule.

### 6.2 Full previously proposed unit list

| Unit | Proposed rarity | Role | Proposed ability or description |
|---|---|---|---|
| Drone Swarm | Common | Swarm | Deploy multiple small drones |
| Infantry Trooper | Common | Assault | Cheap, basic reliable frontline |
| Scout Drone | Common | Assault | Cheap mobile attacker |
| Shield Drone / Shield Bot | Uncommon or starter example | Defense | Adjacent allies gain +1 armor |
| Sniper Bot | Uncommon | Ranged | Pierce or bypass front row |
| Nano-Repair Bot | Rare | Support | Repair nearby or adjacent allies |
| Phase Wraith | Rare | Evasion | Dodge first incoming attack |
| EMP Drone | Rare | Control | Temporarily stun or disable enemies |
| Alien Beast | Unspecified | Melee | Heavy close-range threat |
| Nano-Healer | Unspecified | Support | Heal enemy formation in example |
| Siege Walker | Epic | Heavy ranged | Charge powerful long-range beam; piercing attack |
| Spore Crawler | Common | Swarm | Deal splash damage on death |
| Leech Beast | Uncommon | Melee | Heal when killing an enemy |
| Bio-Hydra | Epic | Swarm | Split into two weaker units when destroyed |
| Elder Broodmother | Legendary | Summoner | Spawn a minion each round (exact timing open) |
| Hack Drone | Common | Control | Steal 1 enemy energy when deployed |
| Credit Leech | Uncommon | Economy | Gain +1 energy next round if it survives |
| Corporate Hacker | Epic | Control | Steal enemy energy in one description; temporarily take control of a random enemy chip for one round in another |
| Prototype Titan | Legendary | Heavy | Colossal expensive mech; proposed to drain all energy |
| Alien Warbeast | Legendary | Heavy creature | Lore-linked centerpiece, no defined stats |
| Sentient AI Core | Legendary | Utility | Copy the ability of another Legendary unit |

Naming consistency (Shield Bot vs Shield Drone, Nano-Healer vs Nano-Repair Bot) and conflicting example abilities require clarification. These may be separate units, synonyms or earlier working names.

### 6.3 Strategic counterplay

| Strategy | Illustrative counter or tradeoff |
|---|---|
| Large expensive damage dealer | Control effects, strong early pressure, swarms or focused damage |
| Many cheap swarm units | Area damage |
| Tanks protecting backline | Piercing attacks, flank or backline targeting |
| Healer sustaining a tank | Disruption or concentrated damage |
| Adjacent units sharing buffs | Spread formations or area attacks |
| Heavy beam charging slowly | Protect it with inexpensive blockers; opponent can disrupt it |
| Energy manipulation | Timing restrictions and meaningful counterplay are required |

## 7. HoloClash rarity, collection and upgrades

### 7.1 Rarity tiers

Five rarity tiers were proposed. Higher rarity should offer interesting capabilities and acquisition satisfaction rather than guarantee victory. Energy cost and counterplay can help low-rarity units remain viable.

| Tier | Traits | Potential sources | Examples |
|---|---|---|---|
| Common (C) | Basic, reliable, typically inexpensive | Starter set, early quests, basic opponents, loot, merchants | Drone Swarm, Infantry Trooper, Scout Drone, Spore Crawler, Hack Drone |
| Uncommon (U) | Specialized roles or simple abilities | Intermediate opponents, early quests, crafting, merchants | Shield Drone, Sniper Bot, Leech Beast, Credit Leech |
| Rare (R) | Conditional effects, synergy pieces, control/support | Difficult opponents, bosses, quests, hidden locations, crafting | Nano-Repair Bot, Phase Wraith, EMP Drone |
| Epic (E) | Strategy-altering ability, often costly | Major quests, difficult opponents, advanced crafting, tournaments | Siege Walker, Bio-Hydra, Corporate Hacker |
| Legendary (L) | Exceptional availability, lore-linked or distinctive centerpieces | Major story quests, secret encounters, rare recipes, champions | Prototype Titan, Elder Broodmother, Alien Warbeast, Sentient AI Core |

### 7.2 Acquisition and crafting

Confirmed acquisition methods are quests, defeating NPCs, discovery and crafting. Other suggestions include:
- Starter packages, containers, secret rooms and boss rewards.
- Merchants and tournaments.
- Unit-specific blueprints and research data.
- Crafting with rare technological components, materials and Data Shards obtained through dismantling.
- Signatures obtained from unique NPC opponents.

```mermaid
flowchart TD
    A["Main RPG"] --> B["Quests"]
    A --> C["Exploration and discovery"]
    A --> D["Enemies and bosses"]
    A --> E["Merchants"]
    B --> F["Chip collection"]
    C --> F
    D --> F
    E --> F
    F --> G["Build squad"]
    F --> H["Fuse duplicates"]
    F --> I["Dismantle unwanted chips"]
    I --> J["Data Shards"]
    J --> K["Craft chosen chips"]
    H --> F
    K --> F
    G --> L["Play HoloClash"]
    L --> M["Earn rewards"]
    M --> F
```

![Rendered collection-progression flowchart.](images/collection-flow.png)

**Proposed crafting subsystem:** dismantle undesired chips into Data Shards, then combine the shards with recipe requirements to craft particular units. This would give duplicates and unwanted finds a purpose while offering a non-random way to target desired collection pieces. Exact recipes, economy, material taxonomy, unlock requirements and interaction with C.Ark's Engineering skill remain open.

### 7.3 Permanent duplicate fusion

One proposal: merge three identical chips to create an upgraded variant of the same unit family.

- 3 Common Drone Swarms → 1 Advanced Drone Swarm (Uncommon, example: +1 Attack).
- 3 Advanced Drone Swarms → 1 Enhanced Drone Swarm (Rare, example: spawns another drone).
- An Overcharged Siege Walker could hit two targets rather than one.

Possible rewards from upgrades: higher attack/health, additional summons, stronger or altered abilities and targeting capabilities.

```mermaid
flowchart LR
    A["3 Common Drone Swarms"] --> B["1 Advanced Uncommon"]
    C["3 Advanced Uncommons"] --> D["1 Enhanced Rare"]
    B -.-> C
    D -.-> E["Further upgrades not decided"]
```

![Duplicate fusion progression showing recursive 3-to-1 upgrade costs.](images/duplicate-fusion.png)

| Target tier if recursion continues | Original Common copies needed |
|---|---:|
| Common | 1 |
| Uncommon | 3 |
| Rare | 9 |
| Epic | 27 |
| Legendary | 81 |

The original upgrade progression mentioned Common through Epic, not an approved Legendary upgrade. The final row is a mathematical hypothetical if a 3-to-1 ratio applies through every tier. The cost curve, caps, copy consumption, tradeoffs, energy changes, and alternative upgrade materials are not defined. This mechanic should not accidentally make collection progress excessively grind-heavy.

### 7.4 Collection completion and faction rewards

Collecting an entire faction could unlock cosmetic table effects, faction achievements, new challenges, special chips or passive bonuses. Earlier examples:
- Military full set: +1 starting energy.
- Alien full set: +1 Health regeneration per round.
- Cosmetic changes: golden holograms, neon treatments or glitch effects.

Whether set completion grants gameplay advantages or cosmetics only is **open**. Permanent starting-energy advantages can affect every subsequent deployment and create an outsized advantage, especially in PvP.

## 8. Proposed HoloClash factions

### 8.1 Military Corps (Humans)

Theme: order, human military personnel, armored vehicles, defense systems, reliable robots and heavy firepower.

| Unit | Rarity | Ability |
|---|---|---|
| Infantry Trooper | C | Basic cheap frontliner |
| Shield Drone | U | +1 armor to adjacent allies |
| Siege Walker | E | Powerful long-range laser, potentially pierces front row |
| Prototype Titan | L | Extremely expensive colossal mech |

Playstyle: durable frontline, support and heavy ranged fire. Strengths include survivability and predictable output; weaknesses may include high energy costs, numerical disadvantage against swarms and vulnerability to control.

### 8.2 Alien Swarm / Xenofauna

Theme: biological creatures, mutations, swarms, experimental organisms, summoning and regeneration.

| Unit | Rarity | Ability |
|---|---|---|
| Spore Crawler | C | Area damage upon death |
| Leech Beast | U | Heal upon kill |
| Bio-Hydra | E | Split into two weaker creatures on destruction |
| Elder Broodmother | L | Spawn minions |

Playstyle: numerical superiority, cheap or regenerating units, on-death effects and synergistic summoning. Weaknesses are individual fragility and susceptibility to area damage. Alien-themed simulated units do **not** establish extraterrestrial contact as canonical C.Ark lore; they could depict imaginary organisms, classified experiments or other simulations.

### 8.3 Corporate Syndicate (Megacorporations)

Theme: AI, network manipulation, cyber technology, energy generation and disruption.

| Unit | Rarity | Ability |
|---|---|---|
| Hack Drone | C | Steal 1 enemy energy on deployment |
| Credit Leech | U | +1 energy next round if surviving |
| Corporate Hacker | E | Temporary control of an enemy unit or energy theft; variants proposed |
| Sentient AI Core | L | Copy another Legendary's ability |

Playstyle: economy, interference, clever control and indirect advantages. Weaknesses may include weaker straightforward combat and dependence on the timing of conditional abilities. Energy changes at reveal are problematic if an opponent already deployed a legal army; this requires an explicit rule.

An early brainstorm also mentioned a possible Mercenary faction, but no units, rules, or faction identity were developed for it. These factions and unit assignments are illustrative starter identities. Mixing factions, faction restrictions or bonuses, and final fiction are undecided.

## 9. HoloClash PvE, PvP and integration aboard the ship

### 9.1 PvE NPC opponents

Different NPCs can challenge the player in recreation rooms, cantinas, barracks, security stations, residential areas, research labs, entertainment spaces or dedicated tournament areas.

| Example NPC | Possible preferred approach |
|---|---|
| Security officer | Military formations and sturdy defense |
| Scientist | Experimental biological units |
| Engineer | Robots, drones, repairs |
| Corporate employee | Hacking and energy manipulation |
| Champion | Advanced mixed formations, unusual synergies |

NPCs can have distinct personalities, dialogue, collections, rewards, skills and strategies. Stronger NPCs can teach advanced tactics. An individual NPC may have a signature chip obtainable on defeating them, creating a collection objective tied to exploration. Scaling difficulty, fixed opponent decks, adapting to the player, and rematch rules require decisions.

### 9.2 Rewards

| Source | Suggested rewards |
|---|---|
| NPC victory | New battle chips, signature chips, Data Shards, crafting materials |
| Major quest or boss | Rare, Epic or Legendary chips, blueprints, research/lore |
| Exploration and merchants | Specific chips, components, recipes |
| Tournaments | Special challenges, rare rewards, achievements or cosmetics |
| Casual PvP | Cosmetic holograms and friendly competition |
| Potential Ranked PvP | Seasonal cosmetic effects, rare crafting materials, possible exclusive chips (balance risk) |

Reward policy should prevent exploitative repeat farming while still making rematches worthwhile; no exact first-win versus repeat-win formula exists. Losing physical chips after a defeat, trading and missable chips were raised as questions, not established features.

### 9.3 Multiplayer possibility

HoloClash could use the same secret deployment and simultaneous reveal for human PvP:
- Friendly local/direct challenges and casual practice.
- Optional competitive rankings or seasons.
- Spectating and NPC reactions to close victories, legendary deployments or tournaments.
- Possible normalized competitive stats, rarity caps or separate casual/ranked rules; none selected.

Actual online multiplayer is not a confirmed C.Ark feature. It would require separate decisions on networking, synchronization, matchmaking, player identity, disconnects, anti-cheat, timing enforcement and collection fairness. These are implementation implications, not technical solutions chosen during the conversation. Ranked-exclusive power could make later competition unfair to new players.

### 9.4 Illustrative player progression

| RPG stage | Time example | Collection / learning |
|---|---|---|
| Early | First 0–5 hours | Starter Infantry Trooper, Drone Swarm, Scout Drone, Shield Bot; basic energy, roles and placement; Common/Uncommon rewards |
| Mid | 5–20 hours | Rare units, crafting and fusion; discover faction strategies; stronger NPCs; optional tournaments/casual PvP |
| Late | 20+ hours | Epic/Legendary chips, upgrades, faction collection completion, hidden champions; optional high-level tournaments/ranked play |

The estimates are provisional, not approved pacing. Early players should understand the game with a small starter set, and later unlocks should open new strategic possibilities rather than invalidate all early items.

### 9.5 Satisfaction and replayability

- **Collection:** find a hidden chip, obtain a signature unit, complete a faction set.
- **Progression:** improve favorite components and craft units that enable a specific build.
- **Combat:** survive with a tiny health pool, win through a precise counter, see an impressive ability resolve.
- **Strategy:** learn from a defeat, adapt between rounds, discover inexpensive combinations.
- **Presentation:** holographic materialization, miniature explosions, shield shimmer, repair beams, spawn/destruction effects, victory animation, rare reward reveals.

The user wanted an engaging, “one more match” experience; reliable feedback and understandable outcomes should drive that interest. Visual effects should not unnecessarily prolong combat.

## 10. HoloTactics — separate tactical placement game

### 10.1 Concept and board identity

HoloTactics was the first suggested concept and remains active. Players place collectible shards representing units onto one shared small battlefield. Unlike HoloClash, the focus is on selecting a single placement or upgrade, nearby interactions, scarce spaces and predicting the opponent.

![HoloTactics tabletop mockup with stationary opposing projections and a shared compact grid.](images/holotactics_table.png)

*New conceptual illustration. Exact cell count and interactions are represented schematically in the comparison graphic below; any differences in concept-art geometry are not rule changes.*

### 10.2 Battlefield and shards

- Originally proposed shared 3×3 board.
- Units generally remain on their assigned tiles.
- A shard represents a soldier, mech, drone, biological creature, support unit or similar simulation.
- Basic properties: Attack, Health, Special ability.
- Orthogonal or diagonal adjacency may depend on unit type or faction.
- Owning an important space, using limited space effectively, and reacting to local tactical threats are primary decisions.

### 10.3 Proposed turn structure

1. Both players draw one shard.
2. Choose one action: place a shard in an empty tile, or stack the same shard onto an existing matching unit to fuse/upgrade it.
3. When both actions are complete, units automatically attack or interact with adjacent tiles. The first pitch described simultaneous automatic attacks, but no full resolution order was specified.
4. Reassess the board and repeat until the round ends.

```mermaid
flowchart TD
    A["Start HoloTactics round"] --> B["Each player draws one shard"]
    B --> C{"Select an action"}
    C --> D["Deploy onto empty tile"]
    C --> E["Stack identical shard onto existing unit"]
    D --> F["Resolve both players' actions"]
    E --> F
    F --> G["Resolve adjacency interactions"]
    G --> H{"Board full or no legal action?"}
    H -->|No| B
    H -->|Yes| I["Score surviving units"]
    I --> J{"A player has won two rounds?"}
    J -->|No| A
    J -->|Yes| K["Match ends"]
```

This diagram follows the original proposal and intentionally omits unresolved tie and simultaneous-action conflict resolution. A player being unable to move, a completely full board with legal stack actions, and empty hands all need clear rule distinctions.

### 10.4 Adjacency, actions and fusion

| Mechanic | Possible effect |
|---|---|
| Orthogonal adjacency | Affect neighbors in cardinal directions |
| Diagonal adjacency | Allows different attack/support patterns |
| Attack | Damage neighboring enemy |
| Heal/repair | Restore neighboring ally |
| Aura | Increase nearby ally attack or armor |
| Defense | Block or absorb attacks |
| Death trigger | Activate effect when neighbor is destroyed |
| Stack identical shard | Enhance unit rather than claim another tile |

Stacking is an **in-match** fusion concept. It creates a tradeoff between occupying extra space and strengthening an existing position. Exact costs, maximum stack size, ability behavior and whether stacking counts as a separate unit remain undecided.

### 10.5 Round and match resolution

Original proposal: round ends when the board is full or one player cannot play. Award points from surviving units. Best of three, first to two round wins. Actual points, ties, how destroyed spaces are reused, pass rules, unit movement and whether both actions resolve simultaneously are open. Contested placement is especially important: two players may choose the same last empty tile.

### 10.6 Special shards and collection

Suggested special shards/events (not finalized): EMP, Nanite Swarm, Black Hole, Defensive Barrier and Repair Field. They can affect board state without being ordinary units.

HoloTactics should also offer collectible variety: different adjacency patterns, tactical effects, counters, thematic sets, and unit combinations. This concept emphasized strategic variety and quicker play over the more extensive permanent power progression proposed for HoloClash. Exact rarities, crafting and permanent upgrades remain open. It can support NPC matches and potential PvP, quick duels or tournaments.

## 11. HoloClash versus HoloTactics

![Comparison of separate HoloClash deployment zones and shared HoloTactics 3-by-3 board.](images/holoclash-vs-holotactics.png)

| Feature | HoloClash | HoloTactics |
|---|---|---|
| Genre | Squad-based auto-battler | Tactical placement board game |
| Board | 3×3 or 4×4 proposed; separate zones illustrated | Shared 3×3 proposed |
| Decision unit | Multiple units per deployment phase | Usually one placement or upgrade per turn |
| Core question | Which army should I deploy and where? | Which piece should I place and on which tile? |
| Main resource | Energy budget | Board space; no energy system established |
| Combat | Automated battle phase; movement possible | Automatic local interactions; units stationary |
| Progression | Rarity, crafting, permanent upgrades | Tactical variety, in-match stacking; long-term system open |
| Match format | Best of 3; 6/8/10 energy proposed | Best of 3 proposed |
| PvE | NPC challenges with distinctive squads | NPC quick matches |
| PvP | Potential human opponents | Potential human opponents |
| Target experience | Strategic collectible meta-game | Quicker recreational board game |

The distinction is important. Both share the tabletop projection and collectible fantasy, but they should not collapse into two names for the same gameplay. The user wants to develop both concepts, not discard HoloTactics merely because HoloClash is the current focus.

## 12. Rejected idea — Data Drift

Data Drift was a proposed arcade hacking/symbol-matching game.
- 3–5 scrolling lanes.
- A cursor or reticle selects a lane.
- Press lock to capture three fragments; matching patterns earn points.
- Chains/combinations and increasingly fast scrolling provide arcade feedback.
- Example fragments: virus clears combo; key doubles next capture score; shift rotates captures.
- Win by reaching a score target in a limited time or play an endless survival mode.

The user explicitly said to scrap this idea because they wanted competitive PvE/PvP with collectibles that improve power and can be found, crafted or earned in the main game. Data Drift is not an active development target.

## 13. Technical implementation status and roadmap

### 13.1 Scope boundary

A sample 10–12-chip player deck and its early-to-late evolution were suggested as a possible next discussion topic, but that deck was not designed. No Unity/Godot implementation, code, architecture, schemas, combat simulator, networking protocol, balance tests or verified playable build were created in this conversation. The developer context is C.Ark, but the game minigames' actual engine-specific implementation was not discussed in detail. It would be inaccurate to present the following design decomposition as a selected architecture or committed implementation.

The previous discussion recommended prototyping with approximately 10–15 basic units, a simple deployment grid, automated combat, deterministic targeting (as a **prototype suggestion**, not a final combat RNG decision), simple abilities, basic opponent AI and round resolution. Graphical presentation should initially remain minimal so the rules can be tested independently.

### 13.2 Preliminary system breakdown

| System to develop | Responsibility | Status |
|---|---|---|
| Chip/shard definitions | Unit stats, costs, rarity, role and abilities | Suggested |
| Collection/inventory integration | Owned items, duplicates, unlocks, recipes | Suggested |
| Deployment rules | Legal tiles, energy or actions, formation validation | Suggested |
| Match controller | Phases, reveal, rounds, score, termination | Suggested |
| Combat or interaction resolution | Unit targeting, damage, abilities, outcome | Suggested |
| Opponent AI | Formation/placement choices and difficulty | Suggested |
| Rewards and crafting | Acquisition, dismantling, fusion, quest hooks | Suggested |
| Presentation | In-world table, projected miniatures, effects, readable UI | Suggested |
| Optional multiplayer | Competitive synchronization and validation | Unscoped |
| HoloTactics distinct interaction rules | Shared board, adjacency and stacking | Suggested |

The dependency diagram below describes conceptual implementation ordering, not a pre-existing runtime architecture.

```mermaid
flowchart TD
    A["Define unit and collectible data"] --> B["Define deployment legality and energy"]
    A --> C["Define combat or adjacency behavior"]
    B --> D["Match rules and state"]
    C --> D
    D --> E["Basic NPC opponent"]
    D --> F["Minimal playable prototype"]
    E --> F
    F --> G["Playtest and balance"]
    G --> H["Collection, crafting and rewards"]
    G --> I["Holographic visuals and readable UI"]
    H --> J["RPG quest and world integration"]
    I --> J
    G -.-> K["Evaluate optional online PvP"]
```

Shared assets and supporting collection/reward systems might reduce duplication across the two minigames, but the rule engines should preserve their different identities. No shared-store model, file format or data schema has been finalized.

### 13.3 Development roadmap

| Phase | Goal | Proposed output / exit consideration |
|---|---|---|
| 1 | Finalize HoloClash rules | Board size, energy, deck/squad availability, combat victory criteria and legal deployment |
| 2 | Create small prototype collection | 10–15 units spanning tanks, melee, ranged, swarm, healing, support, control and area damage |
| 3 | Build minimal playable match | Grid, automatic combat, simple ability triggers, opponent AI and score |
| 4 | Evaluate strategic depth | Several formations work; cheap units matter; player understands why they win or lose; combat is short and legible |
| 5 | Design collection progression | Rarity, crafting, duplicate handling, acquisition, caps and reward rules |
| 6 | Build PvE content | Distinct NPCs, unique signatures, quests, hidden opponents and possible tournaments |
| 7 | Develop holographic presentation | Physical chips, table, projected units, animations, effects and readable stats |
| 8 | Evaluate PvP scope | Decide whether actual multiplayer is worth development and balance cost |
| 9 | Continue HoloTactics separately | Validate adjacency/placement as a genuinely different loop |

The roadmap prioritizes working core gameplay before a large catalogue of units or complex presentation. The user's confirmed design priority is HoloClash first; the specific development phases above are recommendations, not an agreed schedule.

## 14. Outstanding decisions, inconsistencies and potential problems

### 14.1 HoloClash rules and state

- Board size and separate vs shared combat areas.
- Deck size, hand size, availability, draw mechanics, duplicate deployment requirements.
- Unit reuse between rounds, exhaustion or carryover, surviving chip destruction.
- Energy leftover, carryover, repeat deployment and passes.
- Deployment timing and timer; opponent information; faction mixing and rarity restrictions.
- Runtime combat timing, movement, collision, targeting, range, attack frequency, armor, shields and ability activation.
- Randomness versus deterministic outcomes; optional player intervention.
- Summon behavior, simultaneous deaths, stalemate, overall combat duration, ties and match termination.

### 14.2 Progression and balancing

- Maximum rarity/level, whether every unit can upgrade, possible Legendary evolution.
- Whether power increases should raise energy cost or add drawbacks.
- Upgrade material costs, recipes, dismantling eligibility and trading.
- Permanent loss, missable chips, collection size and collection-completion rewards.
- NPC repeat rewards, fixed vs scaled difficulty, adaptation and opponent count.
- Whether ranked and casual modes use identical stats; how to prevent unfair collection advantages.
- Reward availability and whether tournament/ranked-exclusive power is appropriate.

### 14.3 HoloTactics rules

- Orthogonal/diagonal interaction rules and targeting order.
- Simultaneous/alternating turns and conflict resolution for contested cells.
- Deck size, draw availability, legal tile selection, pass and empty hand behavior.
- Unit movement, stack restrictions, effects, limits and destroyed tiles.
- Whether board fullness ends play even if fusion is legal.
- Scoring, ties and best-of-three resolution.
- Whether rarity, energy or permanent progression should exist.
- Shared vs independent collection and how to keep games distinct.

### 14.4 In-world fiction

- Who created the games? Was it entertainment, training or a military simulator before launch?
- Were chips created on Earth or manufactured aboard the C.Ark?
- Do some chips represent real ship technology, classified experiments or imaginary creatures?
- Can chips reveal lore, research information or secrets?
- Are tournaments official, recreational or underground?
- Can the player's Engineering skill be used for crafting chips?
- Are corrupted or modified chips a thing?
- How do social groups and NPCs choose factions?

These questions remain open and must not be used to silently alter established C.Ark story canon.

### 14.5 Risks and design tensions

| Risk or inconsistency | Why it matters | Candidate mitigation (not approved rule) |
|---|---|---|
| Rarity power creep | Stronger rarities may invalidate Common units | Cost tradeoffs, situational counters, avoid strictly superior options |
| Recursive duplicate grind | 3-to-1 can require 81 original copies at Legendary | Cap upgrades, alternate ingredients or less exponential recipes |
| Collection vs competitive fairness | Long-term upgrades can overpower new players | Consider normalized competitive play or separate modes |
| Auto-battle passivity | Player may spend too long watching | Short, readable fights; meaningful preparation; test optional interaction separately |
| Repetitive optimal formations | Unlimited reuse promotes same army in every round | Investigate hand limits, exhaustion or varied opponents |
| Energy theft timing | Stealing after deployment may invalidate a legal squad | Define timing and what happens to already spent energy |
| Permanent +1 energy completion perk | Can create substantial recurring PvP advantage | Prefer cosmetic sets or carefully balance perks |
| Summoning, death splitting, copying effects | Recursive spawning or ability copying can create loops | Specify triggers, limits and interaction order |
| Victory definition ambiguity | Survivor count may favor swarms despite low power | Decide scoring and tie-breaks through playtesting |
| Round persistence vs example | Earlier wording implies survivors remain; example redeploys fresh | Explicitly choose reset, persistence or exhaustion |
| Titan energy ambiguity | Draining all energy and fixed 10-energy mockup are different rules | Choose when formalizing stats |
| Corporate Hacker ability ambiguity | Energy theft and temporary control are both described | Select one behavior or distinguish variants |
| Shield/Nano naming inconsistencies | Similar working names may confuse inventory and rules | Define stable IDs and final naming later |
| HoloTactics contested tiles and full board | Simultaneous placement collision; full board may still allow fusion | Clarify turn order, fallback and legal action termination |
| Two minigames expand scope | AI, UI, VFX, rules, content, integrations and possibly networking | Prototype HoloClash first; share support systems only as useful |
| Concept art vs formal rules | Illustrative grids and chip visuals may differ from final layout | Use diagrams as explanatory aids, not requirements |

## 15. Current status summary

### 15.1 Confirmed direction
- Create world-integrated, collectible holographic strategy minigames for C.Ark.
- Include competitive PvE/PvP features and collectible power progression through quests, NPC victories, discovery and crafting.
- Keep rules accessible with a meaningful learning curve.
- Continue both HoloClash and HoloTactics; work on HoloClash first.
- Discard Data Drift.

### 15.2 Proposed HoloClash mechanics
- Battle chips, squad deployment and automated combat.
- Small grid; secret deployment and simultaneous reveal.
- Best-of-three, energy 6 → 8 → 10.
- Unit Attack, Health, Energy Cost and Ability.
- Common through Legendary, duplicate fusion, crafting, faction varieties.
- NPC signature chips and potential PvP.

### 15.3 Proposed HoloTactics mechanics
- Shared 3×3 grid, one draw/action per turn.
- Adjacency-based attack/support effects.
- Stationary pieces and in-match stacking.
- Survivor scoring, full/no-action end condition and best-of-three proposal.
- Collectible tactical variety, NPC challenges and potential PvP.

### 15.4 What is not finished
Rules, balance, statistics, final names, combat behavior, rarity economics, decks, NPC lists, lore, audiovisual art direction, technical implementation and multiplayer scope are unresolved. The concept is not a tested or implemented game. The sample matches are narrative examples.

## 16. Visual documentation and provenance

The images referenced above include six existing explanatory diagram/mockup exports from the earlier archive, its original concept-art sheet, and two new conceptual illustrations created for this documentation. Earlier dynamically retrieved web-image references in the chat were not available as original downloaded files and are represented by original concept artwork rather than being included verbatim.

All numeric gameplay values and art are provisional. The six Mermaid blocks were syntax-checked with a Mermaid parser; the diagrams were not tested in every Markdown renderer. The ZIP is organized with an `images/` directory, which should be extracted alongside this Markdown file. Mermaid diagrams are embedded inline as editable source and rendered by a compatible Markdown viewer. PNG versions of earlier match and collection diagrams are also supplied for viewers without Mermaid support.



