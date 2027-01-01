---
tags: []
color: "#f4dc7a"
---

# Minecraft Mod — Progression-Locked Survival

## 1. Overview

A Forge or NeoForge mod that transforms vanilla survival into a progression-driven sandbox. Players initially have access to the forest biome, basic resources such as stone, and a limited underground depth (for example Y = -10). Leveling gradually unlocks additional biomes, resources and underground layers. The world can generate normally; access restrictions change as players progress.

The Minecraft version, loader, mod name and exact progression rules remain undecided.

## 2. Design goals

- Make exploration and resource acquisition meaningful rewards.
- Prevent immediate rushing to endgame equipment.
- Preserve sandbox freedom within unlocked areas.
- Encourage varied gameplay rather than repetitive grinding.
- Avoid progression deadlocks and unnecessary world regeneration.
- Make restrictions configurable and understandable.

## 3. Core gameplay loop

```mermaid
flowchart TD
    A[Spawn in forest] --> B[Gather basic resources and establish base]
    B --> C[Perform available activities]
    C --> D[Earn progression XP]
    D --> E[Level up]
    E --> F{New unlocks}
    F --> G[New biomes]
    F --> H[Deeper underground layers]
    F --> I[New resources]
    F --> J[Additional gameplay mechanics]
    G --> K[Expanded gameplay]
    H --> K
    I --> K
    J --> K
    K --> C
```

## 4. Biome progression

Only the forest is initially accessible. Other biomes exist but are restricted until unlocked. The starting region must provide sufficient food, wood, stone and other resources necessary for progression.

![Biome progression concept](images/biome_progression.png)

### Restriction options

| Method | Advantages | Drawbacks |
| --- | --- | --- |
| Virtual barriers | Hard restriction without modifying terrain | Irregular boundaries and collision complexity |
| Indestructible blocks | Simple mining restriction | Does not prevent travel, loot or mob interactions |
| Movement validation | Per-player restrictions without physical blocks | Possible rubber-banding |
| Environmental effects | Allows risky exploration | Not a strict lock |

### Illustrative unlock order

| Level | Biome |
| ---: | --- |
| 1 | Forest |
| 5 | Plains |
| 10 | Birch Forest |
| 15 | Taiga |
| 20 | Swamp |
| 25 | Desert |
| 30 | Jungle |
| 35 | Savanna |
| 40 | Snowy biomes |
| 45 | Badlands |
| 50 | Deep Dark |

Biome variants could share requirements through tags. Underground biomes need separate consideration. Locked biomes may surround a starting region, so spawn selection and unlock ordering must prevent deadlocks.

## 5. Underground progression

Players start with a minimum accessible Y-coordinate, such as -10. Deeper layers become available with progression. Restrict both movement and block interactions if the intention is a hard lock; natural caves otherwise bypass mining restrictions.

![Underground progression concept](images/depth_progression.png)

| Level | Minimum accessible Y (example) |
| ---: | ---: |
| 1 | -10 |
| 10 | -20 |
| 20 | -40 |
| 30 | -60 |
| 40 | No additional restriction |

Modern vanilla Overworld terrain extends to Y = -64. The concept image shows deeper values that are not valid for standard vanilla terrain; those would require custom world generation. Ore distribution must be considered when balancing depth and resource unlocks.

Possible enforcement: virtual horizontal barriers, movement interception, returning to the last valid position, and cancelling mining or placement below the limit. Height restrictions are a possible extension.

## 6. Block and resource progression

Even in an accessible biome and depth range, individual blocks can remain locked. Initially, stone and essential survival resources would be available. Locked ores should ideally behave as indestructible rather than being destroyed without drops.

| Level | Resource unlock (example) |
| ---: | --- |
| 1 | Wood, dirt, stone |
| 3 | Coal |
| 5 | Copper |
| 10 | Iron |
| 15 | Lapis Lazuli |
| 20 | Redstone |
| 25 | Gold |
| 30 | Diamond |
| 40 | Emerald |
| 50 | Ancient Debris |

Vanilla tool requirements still apply. A player must meet biome, depth, resource and tool requirements independently.

```mermaid
flowchart TD
    A[Attempt to mine block] --> B{Biome unlocked?}
    B -->|Yes| C{Depth unlocked?}
    C -->|Yes| D{Block unlocked?}
    D -->|Yes| E{Correct tool?}
    E -->|Yes| F[Harvest resource]
    B -->|No| G[Prevent mining]
    C -->|No| G
    D -->|No| G
    E -->|No| H[Apply vanilla tool rules]
    G --> I[Display missing requirements]
    F --> J[Award progression XP if eligible]
```

## 7. Leveling and experience

A separate progression XP system is a proposed approach, allowing vanilla enchanting XP to remain independent. Alternatives include vanilla XP, replacement XP or multiple skill levels.

Potential XP sources include mining, combat, crafting, smelting, farming, fishing, breeding, taming, quests, advancements, exploration and boss defeats.

Anti-abuse options include diminishing returns, excluding recently placed blocks, preventing craft/uncraft loops, first-time bonuses and limiting automated XP. Exact rewards, maximum level, XP curve and death behavior are undecided.

Unlocks could be automatic at a level or additionally require milestones, quests, previous unlocks or progression points.

## 8. Progression overview and future categories

```mermaid
flowchart LR
    A[Player progression] --> B[World access]
    A --> C[Resource access]
    A --> D[Gameplay access]
    B --> E[Biomes]
    B --> F[Depth]
    B --> G[Dimensions]
    C --> H[Blocks]
    C --> I[Ores]
    D --> J[Crafting]
    D --> K[Equipment]
    D --> L[Farming]
    D --> M[Automation]
```

![Progression tree concept](images/progression_tree.png)

```mermaid
flowchart TD
    A[Level 1] --> B[Forest]
    A --> C[Stone]
    A --> D[Y -10]
    B --> E[Level 5: Plains]
    C --> F[Level 5: Copper]
    E --> G[Level 10: Birch Forest]
    F --> H[Level 10: Iron]
    D --> I[Level 10: Y -20]
    G --> J[Level 20: Swamp]
    H --> K[Level 20: Redstone]
    I --> L[Level 20: Y -40]
```

The branches above illustrate level milestones, not confirmed prerequisite dependencies.

| Category | Possible restrictions |
| --- | --- |
| Crafting | Specific recipes and crafting stations |
| Equipment | Tools, weapons and armor |
| Items | Usage, possession or equipping |
| Mobs | Attacking, taming and breeding |
| Farming and fishing | Crops, catches and harvesting |
| Structures | Entry and interactions |
| Dimensions | Nether and End access |
| Enchanting and brewing | Enchantments, potions and ingredients |
| Transportation | Boats, minecarts and elytra |
| Trading | Villager trades and professions |
| Automation | Redstone and modded machinery |
| Building | Block placement and altitude |

These are optional extensions, not confirmed requirements. Item usage restrictions could prevent bypassing mining through loot or trading. Dimension unlocks might occur at levels 30 (Nether) and 50 (End), for example.

## 9. Technical implementation

The concept is feasible with Forge or NeoForge. Exact APIs depend on the target version. No implementation has been completed.

### Persistent progression data

Store player level, XP, explicit unlocks if needed, milestones and accessible depth. Forge capabilities or modern NeoForge data attachments are potential mechanisms. Save across disconnects and server restarts, and handle respawn and dimension changes. Synchronize necessary data to the client.

### Central progression manager

A single service should evaluate requirements consistently. Conceptual methods:

- `canEnterBiome(player, biome)`
- `canEnterPosition(player, position)`
- `canMineBlock(player, block, position)`
- `canPlaceBlock(player, block, position)`
- `canUseItem(player, item)`
- `canEquipItem(player, item)`
- `canCraftRecipe(player, recipe)`
- `canEnterDimension(player, dimension)`
- `getMinimumDepth(player)`
- `getUnlockRequirements(content)`
- `addExperience(player, amount)`

### Enforcement

Use server-side block-breaking and interaction events (such as `BlockEvent.BreakEvent`, depending on version). Cancelling the final break alone may not produce seamless indestructible behavior; earlier mining checks and client feedback may be necessary.

For movement, a player tick check and last valid position are suitable for a prototype. More seamless virtual collision may require movement interception or mixins. Validate player bounding boxes, teleport destinations and vehicles. Avoid permanent barrier blocks for individual progression.

The server is authoritative for XP, unlocks, movement and interactions. The client handles rendering, HUD and notifications.

```mermaid
flowchart LR
    A[Player action] --> B[Server event or movement hook]
    B --> C[Progression manager]
    D[Persistent player data] --> C
    E[Datapack rules] --> C
    C --> F{Allowed?}
    F -->|Yes| G[Execute action]
    F -->|No| H[Reject action]
    H --> I[Client feedback]
    G --> J[Eligible XP reward]
    J --> D
```

### Data-driven configuration

JSON or datapack rules could define biome, block, item, recipe, dimension and depth requirements, XP rewards and curves. Tags can group logs, ores, tools and biome variants. Define override precedence and defaults for unconfigured content.

Conceptual JSON examples:

```json
{"biome":"minecraft:desert","requirements":{"level":25}}
```

```json
{"block":"minecraft:diamond_ore","requirements":{"level":30}}
```

```json
{"depth_progression":[{"level":1,"minimum_y":-10},{"level":10,"minimum_y":-20},{"level":20,"minimum_y":-40},{"level":30,"minimum_y":-60}]}
```

## 10. User interface

![Progression interface concept](images/progression_gui.png)

A dedicated progression screen could show current level, XP, upcoming unlocks, locked and unlocked content, biome access, depth limits and resource requirements. A lightweight HUD could display XP and context-sensitive restrictions.

Example messages:

- Diamond Ore requires Level 30.
- Desert requires Level 25.
- Your minimum accessible depth is Y = -10.
- You have not unlocked the Nether.

Visual feedback options include transparent walls, grids, fog, particles and colored outlines. Show barriers only nearby if appropriate. Rate-limit repeated messages and notify players when new content becomes available.

The GUI mockup is illustrative and contains inconsistent sample counts and unlock states; it is not an authoritative specification.

## 11. Multiplayer

| Model | Benefits | Drawbacks |
| --- | --- | --- |
| Individual | Independent progress and achievements | Players may be separated; resource sharing bypasses |
| Shared world | Cooperative exploration and consistent restrictions | New players can skip early progression |
| Team-based | Groups progress together | More complex team membership and synchronization |

No model has been selected. Decide how to handle shared bases, new players, administrator bypasses, riding other entities and resource sharing.

## 12. Bypasses and edge cases

| Bypass | Possible mitigation |
| --- | --- |
| Natural caves | Enforce movement limits |
| TNT and explosions | Protect restricted blocks |
| Pistons | Restrict movement of protected blocks |
| Loot and mob drops | Restrict usage if necessary |
| Trading and other players | Restrict trades, crafting or equipment |
| Ender pearls and portals | Validate destinations |
| Boats, minecarts and elytra | Validate vehicle and flight movement |
| Automated farms | Limit XP exploitation |
| Silk Touch | Enforce mining requirements independently |
| Commands | Define administrator exemptions |
| Water and lava | Consider boundary interactions |
| Modded machines | Compatibility hooks or explicit integrations |

Not every bypass must be prohibited. Finding a locked resource early may create anticipation if its use remains restricted.

## 13. Mod compatibility

Potential support includes modded blocks, items, biomes, dimensions and recipes through tags and datapack configuration, plus public progression APIs and custom events. Automated machinery may require explicit integrations. Decide whether unconfigured modded content is locked or accessible by default.

## 14. Development roadmap

```mermaid
flowchart TD
    A[1. Progression foundation] --> B[2. Block and resource restrictions]
    B --> C[3. Underground restrictions]
    C --> D[4. Biome restrictions]
    D --> E[5. HUD and progression screen]
    E --> F[6. Additional gameplay restrictions]
    F --> G[7. Multiplayer and compatibility]
    G --> H[8. Balancing and polish]
```

1. Select version and loader; implement persistence, XP, levels, rules and synchronization.
2. Implement mining restrictions, feedback and vanilla tool interactions.
3. Enforce depth limits for mining and movement; test natural caves.
4. Implement biome restrictions, spawn selection, boundaries, teleportation and vehicles.
5. Implement HUD, unlock notifications and progression screen.
6. Expand to crafting, items, equipment and dimensions if desired.
7. Finalize multiplayer behavior, compatibility and public APIs.
8. Balance XP and unlocks; test seeds, deadlocks, performance and multiplayer.

## 15. Minimum viable product

Focus on the three original mechanics: biome access, underground depth and block mining. Include custom or selected XP and leveling, persistent progression data, configurable unlock rules, basic feedback and automatic unlocks. A complex skill tree, custom world generation, quests, custom mobs, ores and dimensions are not necessary for the initial prototype.

## 16. Outstanding decisions

- General: name, Minecraft version, Forge versus NeoForge, existing-world support, singleplayer versus multiplayer.
- Leveling: XP system, maximum level, curve, reward sources, death behavior, automatic versus manual unlocks, quests and prerequisites.
- Biomes: starting biome variants, unlock order, hard versus soft barriers, underground biome handling, spawn guarantees and disconnected accessible regions.
- Depth: initial limit, milestones, dimension-specific limits, movement and block enforcement, possible altitude limits.
- Resources: initial blocks, ore order, loot possession and usage, placement, explosions and automation.
- Multiplayer: individual, shared or team progression; sharing and administrator exemptions.
- Configuration: tags, datapacks, defaults, compound conditions, precedence and integration APIs.

## 17. Current status

Confirmed concept: progression-locked Minecraft survival, preferably Forge/NeoForge, initially forest access, limited underground depth (e.g. Y = -10), limited mining (e.g. stone), and level-based unlocks. Barriers and indestructible blocks are candidate mechanisms.

All example tables, architecture, GUI designs, additional mechanics and roadmap phases are preliminary suggestions. No code has been implemented or tested. The concept images are visual references, not exact gameplay specifications.

The Markdown diagrams require a Mermaid-compatible viewer. Extract the accompanying image ZIP beside this Markdown file to resolve its relative image links.


