---
tags: []
color: "#f4dc7a"
---

# GeneticsMod — Research System: Conversation Summary & Technical Handoff

**Target:** Minecraft Java Edition 1.18.2 · Minecraft Forge 40.x · Java 17  
**Project:** GeneticsMod  
**Observed Java package:** `com.hainkiwanki.geneticsmod`  
**Scope:** This conversation's research tree, Research Points (RP), recipe gating, advancement integration, player data, Research Table GUI, and layout.  
**Status:** Design and implementation discussion; a partial menu/screen implementation was supplied by the developer. No complete source repository or running mod was inspected.

> This is a record of the conversation, not an assertion that all sample code works. Earlier answers mixed Forge/Minecraft versions and proposed several unsafe or incomplete patterns. Those are preserved as historical proposals and explicitly corrected below. New recommendations are marked as such. All artwork is conceptual, not an approved final texture or an actual screenshot.

## 1. Purpose, requirements and decision status

### 1.1 System objective

The GeneticsMod research system should let players accumulate Research Points by performing relevant activities, spend them on a branching research tree, and unlock content such as crafting recipes. A Research Table provides the graphical interface. The server host should be able to customize reward amounts or multipliers using JSON.

The developer is working specifically with **Forge 1.18.2**, not a later Forge or NeoForge API. The project already has a custom Research Table block entity, menu type, screen, and some player research data concepts.

### 1.2 Decision register

| Topic | Status | What is established |
|---|---|---|
| Forge version | Confirmed | Minecraft Forge 1.18.2. |
| Research system | Confirmed requirement | Research nodes, prerequisite relationships and unlocked player research. |
| Crafting progression | Confirmed requirement | Some recipes should become craftable only when required research is unlocked; multiple items/recipes must be supported. |
| Data-driven node definitions | Confirmed requirement | Store research nodes in JSON, read them and cache them. |
| RP acquisition | Confirmed requirement | Award RP for crafting, completing advancements and other game actions. |
| Additional actions | Confirmed requirement | Tool use on a correct mob and picking up items from the ground can award RP. |
| Server customization | Confirmed requirement | JSON-editable RP values and/or multipliers. |
| Anti-abuse | Confirmed requirement | Players must not repeatedly drop and collect items for unlimited RP. |
| Player persistence | Confirmed requirement | Retrieve and save the correct player's persistent research information. |
| Research Table UI | Confirmed direction | Custom container menu/screen; display research nodes on a panning canvas. |
| GUI modularity | Confirmed request | Extract node rendering into a separate `GuiComponent`. |
| Node placement | Open | Grid, hierarchical tree, freeform and automatic positioning were discussed; no final layout was selected. |
| Exact prices, research branches and item lists | Open | Numerical rewards and node names in examples are illustrative only. |
| Dedicated reward capability vs combined research capability | Open | Both patterns were discussed; consolidation is recommended, not confirmed. |
| Pickup protection strategy | Open | Cooldown and provenance tags were suggested, neither accepted as final. |
| Artwork | Preliminary | New concept images visualize possible interfaces and actions, not approved assets. |

### 1.3 Main components

```mermaid
flowchart TD
    A["Player actions"] --> B["Forge events or successful mod-tool actions"]
    B --> C["RP award service"]
    D["Server reward JSON"] --> C
    C --> E["Persistent player research capability"]
    F["Research node JSON"] --> G["Validated node registry cache"]
    G --> H["Unlock validation"]
    E --> H
    I["Research Table GUI"] --> J["Unlock request packet"]
    J --> H
    H --> E
    E --> K["Server-to-client sync"]
    G --> K
    K --> I
    E --> L["Recipe and feature gate"]
    G --> L
```

This diagram proposes how to connect the conversation's subsystems; not all connections have been implemented.

## 2. Research node model and tree

### 2.1 Data model discussed

The first suggested `ResearchNode` contained:

| Field | Type in original example | Purpose |
|---|---|---|
| `id` | `String` | Unique identifier for the node. |
| `name` | `String` | Display name. |
| `description` | `String` | Explanation of what the node unlocks. |
| `prerequisites` | `List<String>` | IDs of nodes required before unlocking. |
| `iconTexture` | `ResourceLocation` | Later GUI proposal for a custom icon image. |
| Node coordinates | `int x, y` | Later layout proposal; initially absent from model. |

RP cost, granted recipes, translation keys and graph layout metadata are sensible extensions, not fields that were finalized in the original model. Store stable IDs rather than relying on Java object identity. Namespaced IDs such as `geneticsmod:basic_research` are recommended to prevent collisions; the first example instead used unqualified IDs.

### 2.2 Prerequisites and unlock rules

The original manager was a map from research ID to node:

```java
private final Map<String, ResearchNode> researchNodes = new HashMap<>();

public void addNode(ResearchNode node) {
    researchNodes.put(node.getId(), node);
}

public ResearchNode getNode(String id) {
    return researchNodes.get(id);
}
```

The proposed `canUnlockNode` used:

```java
node.getPrerequisites().stream().allMatch(data::isNodeUnlocked);
```

This means **all** listed prerequisites must be unlocked (AND semantics), rather than at least one (OR). An empty prerequisite list passes. This was an example, not a confirmed choice about every future branch.

For a real RP purchase, the server should additionally verify node existence, whether it is already unlocked, whether the player has sufficient RP, and any extra requirements. RP deduction and unlock must happen atomically on the server thread. The screen does not grant research itself.

```mermaid
flowchart TD
    A["Player requests node unlock"] --> B{"Node exists?"}
    B -->|No| R["Reject with reason"]
    B -->|Yes| C{"Already unlocked?"}
    C -->|Yes| R
    C -->|No| D{"All prerequisites met?"}
    D -->|No| R
    D -->|Yes| E{"Enough RP and valid access?"}
    E -->|No| R
    E -->|Yes| F["Deduct cost and record unlock"]
    F --> G["Apply unlock effects"]
    G --> H["Synchronize player data"]
```

### 2.3 Example progression graph

The names below illustrate dependencies; no full genetics tree was finalized in this conversation.

```mermaid
flowchart LR
    A["Basic research"] --> B["DNA sampling"]
    A --> C["Basic tools"]
    B --> D["Sample analysis"]
    C --> D
    D --> E["Advanced research"]
```

A research tree with multiple prerequisites is technically a directed graph, ideally a directed acyclic graph (DAG). A node can have several parents. A simple recursive tree renderer is therefore not guaranteed to work.

### 2.4 Suggested node states

| State | Interpretation |
|---|---|
| Locked | One or more requirements are missing. |
| Available | Requirements and sufficient RP are satisfied. |
| Unaffordable | Prerequisites are satisfied but RP is insufficient. |
| Unlocked | The node is already recorded as unlocked. |

These UI states are recommendations, not new confirmed mechanics.

```mermaid
stateDiagram-v2
    [*] --> Locked
    Locked --> Unaffordable: Prerequisites met
    Locked --> Available: Requirements and RP met
    Unaffordable --> Available: Gain RP
    Available --> Unaffordable: Spend RP elsewhere
    Available --> Unlocked: Server accepts purchase
```

## 3. JSON definitions and caching

### 3.1 Original JSON format

The developer requested putting research nodes into a JSON file and loading/caching all of them. The original proposed `research_nodes.json` used a root object containing a `nodes` array:

```json
{
  "nodes": [
    {
      "id": "basic_research",
      "name": "Basic Research",
      "description": "Unlocks basic crafting recipes.",
      "prerequisites": []
    },
    {
      "id": "advanced_research",
      "name": "Advanced Research",
      "description": "Unlocks advanced crafting recipes.",
      "prerequisites": ["basic_research"]
    }
  ]
}
```

JSON does not support comments; an earlier example included a comment placeholder, which must be removed from real files.

### 3.2 Original file placement

```text
GeneticsMod/
  src/main/java/com/hainkiwanki/geneticsmod/
    cap/research/
      ResearchNode.java
      ResearchNodeLoader.java
  src/main/resources/
    assets/geneticsmod/
      research_nodes.json
      lang/
      models/
      textures/
    META-INF/
      mods.toml
```

The conversation originally recommended classpath loading from `/assets/yourmodid/research_nodes.json` using `ResearchNodeLoader.class.getResourceAsStream(...)`, `InputStreamReader` and Gson `JsonParser.parseReader`.

### 3.3 Loader behavior and reported compile error

The suggested loader:
1. Opens the bundled JSON.
2. Parses its root as a `JsonObject`.
3. Extracts the `nodes` array.
4. Iterates each `JsonElement` and reads ID, name, description and prerequisites.
5. Constructs a `ResearchNode`.
6. Stores it in a static `Map<String, ResearchNode>`.
7. Provides `getResearchNode(id)` and `getAllResearchNodes()`.
8. Loads at mod initialization.

The developer reported:

```text
C:\Users\Binki\Documents\Projects\Intelij\GeneticsMod\src\main\java\com\hainkiwanki\geneticsmod\cap\research\ResearchNodeLoader.java:23: error: illegal start of type
            for(JsonElement element : nodesArray) {
            ^
```

The likely cause was an incorrectly placed brace or loop outside a method/initializer, not necessarily the `for` syntax itself. The actual full loader was not provided, so the exact cause and resolution remain unverified.

### 3.4 Technical recommendations for robust loading

The original approach works for a fixed built-in resource if implemented correctly, but it does not automatically support server data-pack overrides or `/reload`.

| Placement | Use |
|---|---|
| `assets/geneticsmod/` | Client-facing textures, models, lang files; bundled classpath data is possible but not naturally a server datapack. |
| `data/geneticsmod/research/` | Recommended alternative for data-driven server gameplay definitions loaded via a server resource reload listener. |
| `config/geneticsmod/rp_config.json` | Suggested external host-editable reward settings. |
| World-specific server config/data | Possible alternative if settings must differ between saved worlds. |

For a reloadable server-side registry, consider `SimpleJsonResourceReloadListener` registered through Forge's `AddReloadListenerEvent`. Parse data into a temporary map, validate it, and publish an immutable snapshot only after successful validation. A classpath loader is adequate for an initial prototype but should handle missing streams, UTF-8, duplicate IDs and reload behavior.

Representative validation:

- All IDs are unique, nonempty and valid namespaced identifiers.
- Every prerequisite ID refers to a known node.
- No self-dependency or directed cycle.
- Every RP cost is nonnegative, within an acceptable numeric range.
- Texture IDs, recipe IDs and other referenced IDs are valid.
- Node coordinates do not unintentionally overlap.
- Unknown fields, malformed JSON and missing required keys produce clear logging.
- Reload is atomic: no half-filled registry from a failed parse.
- Cache definitions are separate from player-specific state.

```mermaid
flowchart LR
    A["Bundled JSON or server datapack"] --> B["Parse temporary registry"]
    B --> C{"All nodes and references valid?"}
    C -->|Yes| D["Publish immutable cache"]
    C -->|No| E["Log failure and retain last valid cache"]
    D --> F["Server lookup"]
    D --> G["Client definition sync"]
```

A map gives average constant-time lookup by ID. Do not construct a fresh node for every rendered frame. If definitions can be changed by the host, the client must receive the server's canonical definitions or a compatible synchronized representation.

## 4. Player research state and persistence

### 4.1 Data discussed

The original `PlayerResearchData` tracks a `HashSet<String>` of unlocked research IDs. It exposes:
- `isNodeUnlocked` / later `isResearchUnlocked`.
- `unlockNode` / later `unlockResearch`.
- `clearResearch`.
- Save/load methods.

The RP discussion also proposed a distinct `ResearchPoints` class holding an integer `points` with `getPoints`, `addPoints`, `setPoints`, and NBT serialization.

Those class and method names varied over the conversation. A future implementation should standardize names and choose between a single research capability and separate RP/research capabilities. A single capability may simplify transaction consistency and client synchronization, but keeping separate capabilities is also possible.

### 4.2 NBT save/load

Original example:
```java
public CompoundTag serializeNBT() {
    CompoundTag nbt = new CompoundTag();
    ListTag list = new ListTag();
    for (String id : unlockedResearch) {
        list.add(StringTag.valueOf(id));
    }
    nbt.put("UnlockedResearch", list);
    return nbt;
}

public void deserializeNBT(CompoundTag nbt) {
    unlockedResearch.clear();
    ListTag list = nbt.getList("UnlockedResearch", Tag.TAG_STRING);
    for (int i = 0; i < list.size(); i++) {
        unlockedResearch.add(list.getString(i));
    }
}
```

The earlier version used numeric tag type `8`; `Tag.TAG_STRING` is the clearer equivalent. RP serialization used `nbt.putInt("Points", points)` and `nbt.getInt("Points")`. Clear existing values before reading to avoid mixing old and new state. Guard negative/overflow values and decide how to treat unknown IDs when a modpack changes.

**Recommended extension for anti-abuse:** persist a history of claimed reward IDs (e.g. first pickup or first advancement). This was not in the original NBT schema and is not finalized.

### 4.3 Forge capability provider

The conversation proposed `PlayerResearchProvider` containing exactly one research-data instance and one cached `LazyOptional<PlayerResearchData>`, delegating save/load. The provider attaches to every eligible player via `AttachCapabilitiesEvent<Entity>`.

Correct registration pattern for Forge 1.18.2 (illustrative excerpt):

```java
public static final Capability<PlayerResearchData> PLAYER_RESEARCH =
    CapabilityManager.get(new CapabilityToken<>() {});

@SubscribeEvent
public static void registerCapabilities(RegisterCapabilitiesEvent event) {
    event.register(PlayerResearchData.class);
}
```

Registration belongs on the mod event bus. Attachment belongs on the Forge event bus:

```java
@SubscribeEvent
public static void attachCapabilities(AttachCapabilitiesEvent<Entity> event) {
    if (event.getObject() instanceof Player) {
        PlayerResearchProvider provider = new PlayerResearchProvider();
        event.addCapability(
            new ResourceLocation("geneticsmod", "research"), provider);
        event.addListener(provider::invalidate);
    }
}
```

Here `invalidate()` is a provider method to invalidate its cached `LazyOptional`. The provider can implement `ICapabilitySerializable<CompoundTag>` or the previously discussed interfaces `ICapabilityProvider` and `INBTSerializable<CompoundTag>`. Delegate `serializeNBT` and `deserializeNBT` to the stored data.

### 4.4 Lifecycle and multiplayer sync

| Event/time | Responsibility |
|---|---|
| Attach capability | Provide per-player instance on applicable sides. |
| Save/load | Forge serializes/deserializes attached provider NBT. |
| Login | Send server-authoritative snapshot to that client. |
| RP changes/unlock | Send updated RP and unlock state. |
| Player clone/respawn | Copy prior data if progression should persist on death; handle Forge lifecycle correctly. |
| Dimension change | Resync if required. |
| Open Research Table | Ensure GUI sees up-to-date player state and definitions. |
| Logout | Do not keep indefinite transient per-player caches. |

A persistence policy after death is still open; keeping permanent research is the natural recommendation, not an explicit confirmed decision.

The original network sample registered a `ResearchSyncPacket` as `PLAY_TO_CLIENT` through a `SimpleChannel` (protocol string `"1"`, channel resource ID `yourmodid:network`). It used `FriendlyByteBuf.writeNbt/readNbt`, `context.enqueueWork`, and `PacketDistributor.PLAYER.with(() -> player)`. However, it incorrectly accessed `context.getSender()` in the server-to-client packet's handler. A client-bound packet has no server sender player.

Correct direction pattern:
- Server sends snapshot to the intended `ServerPlayer`.
- Client handles the packet on the client main thread using its local player (`Minecraft.getInstance().player` inside client-only handling) or updates a client cache.
- Client-to-server unlock request contains only the requested node ID and any needed valid menu context, not a claimed RP balance.
- Server uses `context.getSender()` for a client-to-server request and verifies all conditions independently.
- Keep dedicated-server class loading safe by isolating client-only Minecraft screen classes.

```mermaid
sequenceDiagram
    participant P as Player
    participant UI as Research Table screen
    participant S as Logical server
    participant R as Research registry
    participant C as Player capability
    P->>UI: Click an available node
    UI->>S: Unlock request with node ID
    S->>R: Look up canonical definition
    S->>C: Check current RP and prerequisites
    alt Valid purchase
        S->>C: Deduct RP and record ID
        S-->>UI: Updated research snapshot
    else Invalid purchase
        S-->>UI: Reject or refresh state
    end
```

## 5. Research-gated crafting

### 5.1 Requirement and original approaches

The user wants recipes locked until corresponding research is unlocked, supporting multiple items rather than a single hard-coded entry.

The first sample registered a placeholder item:
```java
public static final RegistryObject<Item> LOCKED_ITEM =
    ITEMS.register("locked_item", () -> new Item(new Item.Properties()));
```

`LOCKED_ITEM` was simply a made-up registry entry for a normal mod item, not a built-in Forge constant or special item type. Its `.get()` retrieves the registered item. The user asked about multiple items, and the proposed improvement was an item-to-research map:
```java
Map<Item, String> lockedItems = new HashMap<>();
// Populate only when deferred registrations are available.
lockedItems.put(ModItems.BASIC_TOOL.get(), "geneticsmod:basic_research");
lockedItems.put(ModItems.ADVANCED_TOOL.get(), "geneticsmod:advanced_research");
```

The original examples also showed a conventional shaped recipe with a ring of eight iron ingots:
```json
{
  "type": "minecraft:crafting_shaped",
  "pattern": ["###", "# #", "###"],
  "key": {"#": {"item": "minecraft:iron_ingot"}},
  "result": {"item": "geneticsmod:locked_item"}
}
```

Recipe JSON normally belongs at `src/main/resources/data/geneticsmod/recipes/<recipe>.json`. A generated item model belongs at `assets/geneticsmod/models/item/<item>.json`, with texture at `assets/geneticsmod/textures/item/<item>.png`.

### 5.2 Important corrections to the original enforcement proposal

Earlier messages suggested a custom `ICondition` / `IConditionSerializer` called `research_unlock` inside the recipe JSON and canceling `PlayerEvent.ItemCraftedEvent` when research is missing.

**Do not implement player-specific crafting enforcement this way.**
- Forge's recipe loading conditions operate while loading data, not for individual players. Returning `true` for the custom condition cannot enforce per-player research.
- `PlayerEvent.ItemCraftedEvent` is a notification after a craft has occurred, not an appropriate cancellable gate. Attempting `setCanceled(true)` on a non-cancellable event can throw an exception.
- Do not award RP for a craft and then try to undo it in the same post-craft event; output/input and shift-click accounting can cause item loss or duplication.
- A static initializer that calls `RegistryObject.get()` before registry completion can fail. Use stable IDs or initialize after registration.
- Mapping by output item locks all recipes yielding that item, even if some should be allowed. Mapping recipe IDs is more precise when different routes produce the same output.

### 5.3 Candidate implementations to evaluate

| Strategy | Behavior and tradeoff |
|---|---|
| Custom machine or research-aware crafting menu | Recommended for mod-controlled crafting. When computing/taking output, verify the player's actual requirements server-side. Easy to reason about because player context is present. |
| Vanilla recipe book unlock plus limited crafting | Potential simple global policy: `doLimitedCrafting` with server-granted recipe knowledge. It changes normal crafting rules for the entire world; automatic vanilla recipe grants, commands and special recipes need careful testing. Merely granting/hiding a recipe without limited crafting does not prohibit manual crafting. |
| Vanilla crafting menu/result-slot integration | If the requirement includes standard 2x2 inventory crafting and 3x3 crafting tables while leaving unrelated recipes unchanged, inspect version-specific result calculation and extraction paths; a supported hook or carefully audited mixin may be needed. |
| Custom recipe serializer | Can carry requirement metadata, but ordinary recipe matching sees input inventory/world rather than necessarily the player. Cannot enforce alone without a player-aware execution path. |
| Restrict item use instead of acquisition | Alternative if trading/loot possession is allowed but use requires research. Different mechanic, not equivalent to recipe gating. |

No final enforcement approach was selected. A future implementation must decide whether gates apply only to crafting, also to smelting/other machines, and whether trading, loot, automation, creative mode or commands bypass research.

```mermaid
flowchart TD
    A["Craft attempt"] --> B["Resolve recipe ID"]
    B --> C{"Recipe has research requirement?"}
    C -->|No| D["Normal crafting"]
    C -->|Yes| E{"Player has required unlocks?"}
    E -->|No| F["Suppress or deny output"]
    E -->|Yes| G["Allow output"]
    D --> H["Successful craft reward event"]
    G --> H
```

## 6. Advancements and custom criteria

### 6.1 Specific advancement completion

The developer asked how to trigger actions when specific advancements are completed. The solution concept is to subscribe to a completion event and compare the advancement's `ResourceLocation` ID, e.g. `minecraft:adventure/root`, `minecraft:story/mine_stone` or `geneticsmod:specific_advancement`.

The earlier answer used `AdvancementEvent.AdvancementProgress`, which is not the appropriate 1.18.2 API. For Forge 1.18.2 the completion event is `AdvancementEvent` itself and the player getter is `getPlayer()`.

```java
@SubscribeEvent
public static void onAdvancementCompleted(AdvancementEvent event) {
    if (!(event.getPlayer() instanceof ServerPlayer player)) return;
    ResourceLocation id = event.getAdvancement().getId();
    // Look up configured RP reward and award on the server.
}
```

Use a map lookup rather than a long chain of branches. Advancement revocation/re-grant and recipe-discovery advancements may be exploitable; consider persisting first-completion claims and limiting rewards to explicitly configured IDs.

### 6.2 Custom advancement JSON

The original example used the built-in `minecraft:impossible` trigger to construct an advancement whose criterion can be awarded directly by mod code.

```json
{
  "display": {
    "title": {"translate": "advancements.geneticsmod.specific_advancement.title"},
    "description": {"translate": "advancements.geneticsmod.specific_advancement.description"},
    "icon": {"item": "minecraft:diamond"},
    "frame": "task",
    "show_toast": true,
    "announce_to_chat": true,
    "hidden": false
  },
  "criteria": {
    "requirement": {"trigger": "minecraft:impossible"}
  }
}
```

Save to `src/main/resources/data/geneticsmod/advancements/specific_advancement.json`. Localized strings belong in `assets/geneticsmod/lang/en_us.json`. Commands can test the advancement; production mod logic may award the criterion through the server player's advancement manager.

### 6.3 Custom criteria and triggers

The user asked how to add custom criteria. The initial solution implemented the full `CriterionTrigger` interface with a map of player advancement listeners and a nested instance. That example used several incompatible class names/signatures and unnecessary manual listener tracking.

For 1.18.2, a simpler recommended approach is extending `SimpleCriterionTrigger<T>` and using `AbstractCriterionTriggerInstance`. A trigger can parse conditions (for instance, a research ID or sample type) and test them only after a real game action succeeds. Register the trigger through `CriteriaTriggers.register` during common setup on the appropriate thread (use `event.enqueueWork`); check access visibility in the particular Forge mappings.

Conceptual JSON:
```json
{
  "criteria": {
    "sample_collected": {
      "trigger": "geneticsmod:sample_collected"
    }
  }
}
```

The JSON key `sample_collected` is the criterion's local name in the advancement; the namespaced `trigger` identifies the registered trigger. For a trigger with custom conditions, the trigger parser must understand the corresponding JSON fields.

This is distinct from Forge's advancement-completion event: the custom trigger helps determine when a criterion is satisfied; `AdvancementEvent` reacts once the whole advancement is awarded. Avoid accidentally double-paying RP for the tool action and the advancement unless intentionally rewarding both.

## 7. Research Points system

### 7.1 Confirmed acquisition sources

| Source | Event or hook discussed | Identification |
|---|---|---|
| Crafting | `PlayerEvent.ItemCraftedEvent` | Output item ID (initial design) or recipe ID when available. |
| Advancement completion | `AdvancementEvent` | Advancement resource ID. |
| Using a tool on a suitable mob | `PlayerInteractEvent.EntityInteractSpecific` or tool success hook | Tool ID plus mob/entity type or a stable action ID. |
| Pick up item from ground | `PlayerEvent.ItemPickupEvent` | Item registry ID and actual collected quantity. |
| Other actions | Future Forge events or mod-specific methods | Stable event/action identifier. |

Other ideas included mining blocks, killing mobs and additional gameplay events. These were illustrative and not accepted as mandatory RP sources.

![Concept mockup — genetics workshop, DNA sampling and RP feedback](images/sampling_workshop_concept.png)

### 7.2 Proposed JSON configuration — original example values

The conversation used an editable `config/yourmodid/rp_config.json`, with a separate map per category and global/category multipliers.

```json
{
  "crafting": {
    "minecraft:diamond": 10,
    "minecraft:iron_ingot": 2
  },
  "advancements": {
    "minecraft:adventure/root": 50,
    "minecraft:story/mine_stone": 20
  },
  "interactions": {
    "use_diamond_on_cow": 15
  },
  "pickups": {
    "minecraft:diamond": 5,
    "minecraft:gold_ingot": 3
  },
  "multipliers": {
    "global": 1.0,
    "crafting": 1.0,
    "advancements": 1.0,
    "interactions": 1.0,
    "pickups": 1.0
  }
}
```

The diamond-on-cow interaction was purely an example used to show the code path, not an actual genetics tool requirement. A diamond itself can be obtained from crafting a diamond block into diamonds; the example is consequently exploitable if repeatedly rewarded without further checks. Likewise, iron ingots from iron blocks illustrate reversible recipes. The actual reward balance and allowlist must be decided.

### 7.3 Reward calculation and example defaults

The proposed `RPConfig` held static maps and multiplier fields. Each getter calculated:
```text
awarded RP = integer(base reward × category multiplier × global multiplier)
```

| Category | Original fallback RP |
|---|---:|
| Crafting | 1 |
| Advancements | 10 |
| Interactions | 0 |
| Pickups | 0 |

Java's cast to `int` truncated decimals toward zero. For example, 15 RP × 1.5 × 2 = 45 RP; 3 × 0.5 = 1.5, cast to 1. Multipliers in examples were all 1.0.

**Recommended change:** default to 0 for unspecified actions to prevent unintended mass awards, unless the developer deliberately chooses a default reward policy. Reject negative, non-finite, or unreasonably large multipliers and handle overflow. Decide rounding explicitly; whether reward per output quantity, per action or per first discovery is unresolved.

### 7.4 Config loader

Original implementation opened `config/yourmodid/rp_config.json` using `FileReader`, parsed maps and multipliers with Gson, called `RPConfig.loadConfig()` from `FMLCommonSetupEvent`, and read values from cached maps. It logged errors with `printStackTrace()`.

Recommended refinements:
- Obtain a deterministic config path from Forge's `FMLPaths.CONFIGDIR.get()`; create the `geneticsmod` subdirectory and populate a default file if missing.
- Read UTF-8.
- Validate a temporary complete config and swap it atomically; do not retain deleted entries accidentally.
- Add meaningful logging and define restart vs reload policy.
- Keep server settings authoritative; clients need only display data.
- Use default empty maps / multipliers of 1 for absent optional categories, but report malformed required content.
- Forge's standard config mechanism is TOML, not JSON. Custom JSON loading is appropriate to meet the stated JSON customization requirement; datapacks are another possible choice.

### 7.5 Central award service (recommended structure)

Rather than copy-pasting calculations, capability checks and chat messages in each event handler, keep event adapters thin. A central service receives an action category, stable ID, count/context and player, evaluates policy, calculates RP, updates capability data and syncs once.

```mermaid
flowchart TD
    A["Crafting"] --> S["Central RP award service"]
    B["Advancement completed"] --> S
    C["Successful tool action"] --> S
    D["Actual ground pickup"] --> S
    E["Future action"] --> S
    F["Server reward configuration"] --> S
    S --> G{"Configured and eligible?"}
    G -->|No| H["No award"]
    G -->|Yes| I["Apply reward and multipliers"]
    I --> J["Record claim and add RP"]
    J --> K["Sync player and show feedback"]
```

Suggested signatures, not final code:
```java
enum RewardCategory {
    CRAFTING, ADVANCEMENTS, INTERACTIONS, PICKUPS
}

// Call only after qualifying gameplay action actually succeeded.
ResearchRewardService.award(player, RewardCategory.INTERACTIONS,
    new ResourceLocation("geneticsmod", "collect_cow_sample"), 1);
```

Keep callers flexible for future genetics actions such as successful DNA sampling, analysis, or another valid lab process. The conversation did not define their costs or reward values.

### 7.6 Craft-event implementation notes

For Forge 1.18.2, `PlayerEvent.ItemCraftedEvent.getCrafting()` exposes the crafted stack; `getPlayer()` exposes the player. Use `player instanceof ServerPlayer` to avoid client-side duplicate credit and use `ForgeRegistries.ITEMS.getKey(stack.getItem())` to resolve IDs. Validate the returned key if null.

Be careful with shift-click, outputs that contain multiple items, recipe transformations, player-crafted items versus machine output, and NBT-variant items. The event is for awards, not denying crafting.

## 8. Tool interactions, pickups and anti-abuse

### 8.1 Right-clicking a tool on a correct mob

Original interaction example:
- Listen to `PlayerInteractEvent.EntityInteractSpecific`.
- Obtain `event.getPlayer()`, `event.getTarget()`, `event.getHand()`, and the player's held stack.
- Check server player, held item and entity type.
- If an example diamond is used on `minecraft:cow`, award `use_diamond_on_cow` RP (15 in sample config).
- Optionally consume one held item for non-creative players with `heldItem.shrink(1)`.
- Cancel default interaction if replacing it.

The intended real mechanic is using an appropriate genetics tool on the correct mob. A better approach for mod-owned tools is to grant RP in the successful tool interaction itself, after validating target, any sample validity, item consumption/durability and output. A raw interaction event may fire when a hand interaction is merely attempted; if another hook runs too, a player may be rewarded twice. Do not award on misses, invalid mob, canceled action or client prediction.

If using a Forge interaction event, filter hand, side and cancellation outcome as appropriate; set the cancellation result if deliberately replacing the vanilla interaction. Forge 1.18.2 API names differ from newer versions.

### 8.2 Actual ground pickup

The proposed listener used `PlayerEvent.ItemPickupEvent`, `event.getStack()` and config lookup by item ID. In Forge 1.18.2, the pickup event's stack is a copy containing the amount that was picked up; `getOriginalEntity()` exposes the source item entity, potentially with a remaining stack. Award only after successful pickup, not on collision or unsuccessful inventory insertion. A chest transfer is not the same event.

### 8.3 Exploit problem

If a player receives RP whenever an item moves from ground to inventory, that player could drop a diamond, pick it back up, drop it again and repeat. Multiplayer trading can create the same issue. The requirement is to prevent this loop.

Two approaches were proposed:

| Proposal | Implementation discussed | Limitations |
|---|---|---|
| Cooldown | Static nested map `Map<UUID, Map<String, Long>>`; player UUID and item ID map to last awarded timestamp. Example cooldown: 30,000 milliseconds (30 seconds). | Merely slows the exploit. A player can wait and repeat, cycle items or restart/reconnect depending on persistence. Memory growth and cooldown messages require care. |
| Item source / owner NBT | Store `OriginalOwner` UUID as string and `PickupTime` as milliseconds in stack NBT; permit new untagged items or items from other owners after the cooldown. Add source tags on drop/craft/pickup. | Not a reliable guarantee: trading between players, resets, crafting conversions, death/drop handling and tag loss can bypass. NBT can prevent normally stackable items from merging. Pickup event stack is a copy, so tagging it may not affect the inventory stack. |

The historical eligibility predicate was:
```java
return !ownerUUID.equals(playerUUID.toString())
    && (System.currentTimeMillis() - pickupTime) > cooldown;
```
An absent owner tag returned true. The same owner is blocked indefinitely, but another owner after cooldown is allowed; two players could alternate. Neither solution was selected or demonstrated to defeat abuse.

### 8.4 Recommended policies to consider

| Policy | Exploit resistance | User experience |
|---|---|---|
| First discovery per player/item ID | High against repetitive pickups; persist a claimed key. | One-time reward for discovering a type of resource, even if obtained via trade. Does not distinguish source. |
| One-time reward for truly new world-generated item | Stronger if every creation path and stack merge/split is tracked correctly. | Higher complexity and potentially incompatible with other mods; legitimate discoveries can be missed. |
| Reward source action instead of pickup | High against drop/re-pickup for events such as sampling a mob or mining a natural block (placed blocks must be handled). | Most conceptually appropriate when RP represents learning rather than item ownership. |
| Repeatable with cooldown only | Low; slows but never prevents repeated farming. | Simple and supports deliberate repeatable actions. |
| Consumable, meaningful research action | High if the action consumes a real sample/resource and cannot be reversed profitably. | Encourages genetics gameplay; may be more grindy. |

A first-discovery policy is a simple recommendation for pickup RP. Persist `claimedPickupIds` or general reward claim keys in the research capability, never tag the pickup copy as a substitute for tracking authoritative state. Explicitly decide whether a player should earn a first discovery reward from someone else's dropped item.

```mermaid
flowchart TD
    A["Successful ground pickup"] --> B{"Reward configured?"}
    B -->|No| R["No RP"]
    B -->|Yes| C{"First-discovery claim already present?"}
    C -->|Yes| R
    C -->|No| D{"Other eligibility requirements met?"}
    D -->|No| R
    D -->|Yes| E["Record claim in player capability"]
    E --> F["Award RP and synchronize"]
```

Apply similarly considered safeguards to reversible crafts, repeating mob sampling, advancements that are revoked/re-granted, multi-hand interactions, creative mode and automated farming. No final policy was confirmed.

## 9. Research Table menu and GUI

### 9.1 Developer-provided code and actual dimensions

The developer pasted a partial `ResearchTableMenu extends AbstractContainerMenu`:
```java
private final ResearchTableBlockEntity blockEntity;
private final Level level;

public ResearchTableMenu(int windowId, Inventory inv, FriendlyByteBuf extraData) {
    this(windowId, inv, inv.player.level.getBlockEntity(extraData.readBlockPos()));
}

public ResearchTableMenu(int windowId, Inventory inv, BlockEntity entity) {
    super(ModMenuTypes.RESEARCH_TABLE_MENU.get(), windowId);
    this.blockEntity = (ResearchTableBlockEntity) entity;
    this.level = inv.player.level;
}

@Override
public boolean stillValid(Player pPlayer) {
    return stillValid(ContainerLevelAccess.create(level, blockEntity.getBlockPos()),
        pPlayer, ModBlocks.RESEARCH_TABLE.get());
}
```

The developer's `ResearchTableScreen extends AbstractContainerScreen<ResearchTableMenu>` had:
- Texture: `textures/gui/research_table.png` under `GeneticsMod.MOD_ID`.
- Tiled background texture: `textures/gui/bg.png`.
- `imageWidth = 252`, `imageHeight = 140`.
- Title rendered at relative coordinates (8, 6), color decimal 4210752.
- `xOffset = 0`, `yOffset = 0`, `dragging = false`, `dragX = 0`, `dragY = 0`.
- `renderBg`: calls `renderBackground`, `renderInside` and `renderWindow`.
- Content translation uses centered GUI position plus (9, 18).
- Scissor computed from GUI scale with `leftPos + 9`, `topPos + 10`, nominal content width 234 and height 113.
- Tiled 16 × 16 background; loops from -1 to 15 horizontally and -1 to 8 vertically.
- Variables for background offsets currently generated from `Mth.floor(0)` and modulo 16, so dragging does not yet move the tiles.
- Window frame binds `TEXTURE`, sets shader and blend state, blits 252 × 140.
- Left mouse click starts drag and remembers mouse minus offsets; release stops drag.
- `mouseDragged` updates offsets when dragging and button is 0; otherwise calls superclass.

This is observed code, not a verified working screen. It does not show slots or actual research nodes yet. The code names and values matter for integrating the next stage.

![Concept mockup — framed Research Table with a panning node canvas](images/research_table_tree_concept.png)

### 9.2 Access the correct player's research data

The constructor receives the inventory of the player who opened the menu. Thus the relevant capability lookup is `inv.player.getCapability(PlayerResearchProvider.PLAYER_RESEARCH)`.

Earlier suggestion:
```java
private final PlayerResearchData researchData;

public ResearchTableMenu(int windowId, Inventory inv, BlockEntity entity) {
    super(ModMenuTypes.RESEARCH_TABLE_MENU.get(), windowId);
    this.blockEntity = (ResearchTableBlockEntity) entity;
    this.level = inv.player.level;
    this.researchData = inv.player
        .getCapability(PlayerResearchProvider.PLAYER_RESEARCH)
        .orElseThrow(() -> new IllegalArgumentException("Research capability missing"));
}

public PlayerResearchData getResearchData() {
    return researchData;
}
```

The screen can call `menu.getResearchData()`. The significant caveat: server and client have different player instances and capabilities. The client cannot read the server's live persistent instance just by obtaining the capability; it needs the synchronized client data. Safely handle a missing capability or missing block entity, and avoid holding a stale reference after capability invalidation if that lifetime is possible.

A shared block entity is not the correct location for an individual player's permanent research. Multiple players can use the same table with different research states.

### 9.3 Coordinate systems and scissor correction

The supplied code uses screen GUI coordinates, local content coordinates, framebuffer pixels, a `PoseStack` and RenderSystem's model-view stack. They must be kept consistent.

Recommended transform, matching the developer's proposed content origin:
```text
screenX = leftPos + viewportX + nodeX + xOffset
screenY = topPos  + viewportY + nodeY + yOffset
```

Use exactly the same transform for rendering, hit testing, tooltips and drag restrictions. The original scissor top offset (`+10`) differs from content translation (`+18`); decide on a single viewport rectangle. OpenGL scissor uses framebuffer pixels with bottom-left origin, so the vertical position normally requires conversion using framebuffer height. Example in GUI units:

```java
double scale = minecraft.getWindow().getGuiScale();
int sx = (int) Math.floor((leftPos + viewportX) * scale);
int sw = (int) Math.ceil(viewportWidth * scale);
int sh = (int) Math.ceil(viewportHeight * scale);
int sy = minecraft.getWindow().getHeight()
    - (int) Math.ceil((topPos + viewportY + viewportHeight) * scale);
RenderSystem.enableScissor(sx, sy, sw, sh);
```

For perfect clipping at fractional scales, compute both scaled rectangle endpoints, then derive width/height. Balance every `pushPose()` with `popPose()`; original `pPoseStack.pushPose()` inside `renderInside` has no matching pop. Restore render states consistently and disable scissor even if content drawing fails. Use pan offsets in tiles and nodes; `Math.floorMod(offset, 16)` is useful for repeating tiles without negative-modulo surprises.

### 9.4 Rendering layers

A practical order is:
1. Screen dim/background.
2. Enable viewport clipping.
3. Draw tiled canvas with panning offset.
4. Draw connectors behind nodes.
5. Render node components.
6. Disable clipping, restore transforms and render states.
7. Render outer frame, labels and RP counter.
8. Render hover tooltip outside the clip as appropriate.

Avoid starting a drag when clicking a node or outside the content viewport. If hover/click happens in a visible portion of a partially clipped node, use viewport-aware hit testing. Distinguish click from drag (movement threshold is a suggestion).

## 10. Separate research node component

### 10.1 Original rendering approach

The original `drawResearchNode` drew:
- A node background texture `textures/gui/research_node.png`.
- An example card at 100 × 50 pixels.
- Icon at (x + 5, y + 5), size 40 × 40 pixels.
- Name at (x + 50, y + 10), white text.
- Description at (x + 50, y + 25), gray text, with an excessive 95-pixel wrap width.

It was then refactored at the user's request into `ResearchNodeComponent extends GuiComponent`, with fields for research node, x and y, a `render(PoseStack)` method, and `isMouseOver()`. The screen initialized example nodes `node1` and `node2` at GUI-relative positions +20 and +140 in X and +20 in Y; it rendered them and routed mouse events to `onResearchNodeClick`.

The extraction is a confirmed direction, while the large card dimensions, offsets, visual styling, and text placements were just examples. In a 234 × 113 viewport, several such cards plus labels fit poorly. Smaller icon nodes with detailed hover information may work better.

![Concept mockup — completed, available and locked nodes with an unlock tooltip](images/research_node_states_concept.png)

### 10.2 Component responsibilities and caveats

```java
public class ResearchNodeComponent extends GuiComponent {
    private final ResearchNode node;
    private final int treeX;
    private final int treeY;

    public ResearchNodeComponent(ResearchNode node, int x, int y) {
        this.node = node;
        this.treeX = x;
        this.treeY = y;
    }

    public ResearchNode getNode() {
        return node;
    }

    // Render with current viewport origin/pan and derived unlock state.
    // Hit testing must use the exact same transform.
}
```

Recommended separation:
- ResearchNode: immutable gameplay/display definition.
- ResearchNodeComponent: visual representation and hit box.
- ResearchTableScreen: owns layout, pan, clipping, render order, tooltips and input routing.
- Research manager/client snapshot: exposes unlock state and RP.
- Server: validates clicks/transactions.

In 1.18.2, extending `GuiComponent` provides drawing utilities; it does not by itself implement full screen widget behavior or automatically register events. Either explicitly call the component's render/input functions or implement the appropriate interfaces/use a suitable widget class. The historical screen used `nodeComponent1.getNode()` without defining that accessor in the original component; it must be added. In the 100-pixel-wide example, text starting at x+50 has only about 45 pixels before the right margin—not 95. Use a tooltip, clipping, text wrapping or a wider node.

The earlier example called a screen tooltip helper from the component; protection/visibility and version-specific overloads should be checked. Rendering tooltips from the owning screen after the clipped canvas is generally simpler. On 1.18.2, use `TextComponent` or `TranslatableComponent` where applicable (not later `Component.literal` examples). If rendering item icons instead of PNG textures, a node can reference a registered item ID and the screen can use the existing item renderer; choosing texture IDs vs item IDs is open.

## 11. GUI textures larger than 256 × 256

The user asked whether a GUI texture can exceed 256 × 256. Yes: Minecraft can render larger custom textures such as 512 × 512 provided hardware supports them. Larger images use more texture memory. Example uncompressed RGBA sizes before mipmaps: 256 × 256 ≈ 256 KiB, 512 × 512 ≈ 1 MiB, 1024 × 1024 ≈ 4 MiB.

Important correction: the short vanilla `blit` overload historically assumes a 256 × 256 texture coordinate system. For larger GUI texture sheets, explicitly supply the actual texture dimensions.

```java
RenderSystem.setShader(GameRenderer::getPositionTexShader);
RenderSystem.setShaderTexture(0, LARGE_TEXTURE);

// Draw 252x140 region from a 512x512 sheet, at leftPos/topPos.
GuiComponent.blit(poseStack, leftPos, topPos,
    0.0F, 0.0F, 252, 140, 512, 512);
```

The size of the PNG sheet is distinct from the drawn region and GUI-scaled dimensions. For a tiled 16 × 16 standalone texture, provide 16 × 16 source dimensions as the developer did. Texture filtering, pixel alignment, resource packs, atlas use and GUI scale can affect sharpness; test on multiple resolutions.

## 12. Node positioning and graph layout

### 12.1 Layout strategies discussed

| Layout | Strengths | Limitations |
|---|---|---|
| Grid | Easy implementation, predictable spacing and hit tests. | Does not inherently reflect dependencies; arbitrary list order can be confusing. |
| Hierarchical/tree | Visually communicates progression from parent to child. | Naive recursive layout breaks on shared prerequisites and overlaps subtrees. |
| Freeform/manual | Designer controls branch grouping and the visual composition. | Manual spacing/maintenance, especially across many nodes. |
| Automatically layered DAG | Good for large graphs with multiple prerequisites. | Additional algorithm and edge routing complexity; proposed here as refinement, not a confirmed choice. |

The earlier grid example used:
```java
int row = i / gridSize;
int col = i % gridSize;
int xPos = xOffset + col * (nodeWidth + 20);
int yPos = yOffset + row * (nodeHeight + 20);
```

Here `gridSize` is the number of columns and the gap is 20 pixels. The previous answer proposed mutating `node.setPosition`, though the original node definition had no such method. Prefer storing calculated positions in client layout objects rather than forcing mutable GUI state into server gameplay data.

The tree example recursively assigned each child one layer lower, with children centered:
```java
int childY = y + ySpacing;
int childX = x - (children.size() - 1) * xSpacing / 2;
```
It recursively moved each child right by `xSpacing`. This simple method does not account for descendants' widths; siblings' subtrees can overlap, a multi-parent node may be laid out repeatedly, disconnected roots might be omitted, and cycles recurse forever.

### 12.2 Recommended manual JSON coordinates for first prototype

A practical option is to define node locations in graph-space grid units, then render with consistent cell spacing and pan offsets:

```json
{
  "id": "geneticsmod:basic_research",
  "name": "Basic Research",
  "description": "Unlocks basic crafting recipes.",
  "prerequisites": [],
  "position": {"column": 0, "row": 0}
}
```

This extends the original schema; it is **not** an already agreed file format. Coordinates are independent of screen resolution/panning. Use descriptive branch grouping and render connectors according to prerequisite IDs, not inferred neighboring positions.

### 12.3 Recommended algorithm for an automatic DAG

1. Build forward edges from each prerequisite to dependent node.
2. Validate every referenced node and detect cycles with topological sort.
3. Set depth 0 for roots. Set each other node's depth to one plus maximum prerequisite depth.
4. Group nodes by depth; establish a deterministic ordering (ID, explicit order, or branch grouping).
5. Assign each node a non-overlapping cell at its depth and row.
6. Optionally reorder rows using predecessor barycenters to reduce line crossings.
7. Resolve explicit coordinate overrides and overlap conflicts.
8. Calculate bounds for initial centering and panning.
9. Render connectors first; render nodes afterward.
10. Recompute the layout on definition changes or relevant resize, not every frame.

```mermaid
flowchart TD
    A["Load validated nodes and edges"] --> B["Topological sort"]
    B --> C{"Directed cycle detected?"}
    C -->|Yes| D["Reject invalid graph"]
    C -->|No| E["Assign longest prerequisite depth"]
    E --> F["Group by depth and order rows"]
    F --> G["Assign coordinates and check collisions"]
    G --> H["Calculate bounds and connector anchors"]
    H --> I["Render using viewport transform"]
```

A hybrid scheme—explicit x/y positions for important nodes and automatic placement of others—can combine creative control and scaling, but adds complexity. The final placement algorithm remains open.

### 12.4 Interaction edge cases

- Shared prerequisites need multiple connectors and one rendered node.
- Multiple roots and disconnected branches should remain visible/reachable.
- Unknown or duplicate nodes should never crash the renderer.
- Node click must not unlock an unrelated node when dragging.
- Pan bounds should make all nodes reachable while avoiding a lost canvas; zoom/minimap are optional future ideas.
- Screen resize/GUI scaling must recenter the viewport while preserving intentional pan.
- Keep connectors within the same scissor and account for node dimensions.
- Tooltip names/descriptions should be localized; long translated text must fit.

## 13. Forge 1.18.2 version audit

This conversation included illustrative code from multiple Minecraft/Forge generations. The following corrections are critical before using snippets in a project.

| Historical example/problem | Correct direction for target |
|---|---|
| JDK 8 and `setupDecompWorkspace` | Minecraft 1.18.2 uses Java 17 and a modern ForgeGradle MDK; the old setup command is obsolete. |
| `loaderVersion="[36,)"` / Forge 36 | Forge 36 corresponds to 1.16.5. For 1.18.2 use matching 40.x Forge/MDK metadata. |
| `class YourMod extends net.minecraftforge.fml.common.Mod` wording | `@Mod("geneticsmod")` annotates a normal main mod class. |
| Old `net.minecraft.client.gui.screen.Screen`, `MatrixStack`, `TranslationTextComponent` | Mojang mappings in 1.18.2 use `net.minecraft.client.gui.screens.Screen`, `PoseStack`, `TranslatableComponent` (and `TextComponent`). |
| `CompoundNBT`, old `Capability.IStorage` and `CapabilityManager.INSTANCE.register(...)` | Use `CompoundTag`, `CapabilityToken`, `RegisterCapabilitiesEvent`, and provider serialization. |
| `AdvancementEvent.AdvancementProgress` | On this target use `AdvancementEvent` and `getAdvancement()`. |
| `Player player = event.getEntity()` | Use `getPlayer()` in relevant Forge 1.18.2 player events; `getEntity()` is typed as a broader entity. |
| `Component.literal(...)` and later system-message signatures | Use appropriate 1.18.2 component and messaging signatures; e.g. `player.displayClientMessage(new TextComponent("..."), true)` for action-bar feedback. |
| `ItemCraftedEvent.setCanceled(true)` | Post-craft notification, not cancellation gateway. |
| Recipe JSON `conditions` based on a player | Loading conditions do not have per-player context. |
| Client packet handler calls `context.getSender()` | Sender exists for client-to-server requests, not an S2C packet. |
| Full custom criterion trigger with incompatible signatures | Prefer version-matched `SimpleCriterionTrigger` plus `AbstractCriterionTriggerInstance`. |
| `getAllResearchNodes()` returns mutable static map | Publish validated immutable snapshot or read-only interface. |
| Static registry dereference prior to registration | Use namespaced IDs or deferred initialization. |
| `blit(..., 512, 512)` short overload | Pass actual texture dimensions explicitly for non-256 sheets. |
| Pickup tag added to event's copied stack | Persist per-player claims or track real item provenance at authoritative lifecycle points. |

Reference checks (version-specific documentation; these are supporting references for the audit, rather than links to project files):
- [Forge 1.18.x capabilities documentation](https://docs.minecraftforge.net/en/1.18.x/datastorage/capabilities/)
- [Forge 1.18.x getting started](https://docs.minecraftforge.net/en/1.18.x/gettingstarted/)
- [Forge 1.18.2 RegisterCapabilitiesEvent Javadoc](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.18.2/net/minecraftforge/common/capabilities/RegisterCapabilitiesEvent.html)
- [Forge 1.18.2 AdvancementEvent Javadoc](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.18.2/net/minecraftforge/event/entity/player/AdvancementEvent.html)
- [Forge 1.18.2 ItemCraftedEvent Javadoc](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.18.2/net/minecraftforge/event/entity/player/PlayerEvent.ItemCraftedEvent.html)
- [Forge 1.18.2 ItemPickupEvent Javadoc](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.18.2/net/minecraftforge/event/entity/player/PlayerEvent.ItemPickupEvent.html)

Snippet status: these samples are technical handoff excerpts and design illustrations, not a compiled drop-in mod. Imports, package names, exact mappings, registration timing and dependencies must be verified against the actual project.

## 14. Outstanding decisions and edge cases

| Decision/question | Why it matters |
|---|---|
| Which research nodes and costs exist? | Determines content balance, progression and GUI layout. |
| Exact ID namespace and schema? | Affects data-driven loading, save compatibility and multiplayer sync. |
| Should RP and research live in one capability? | Affects lifecycle, atomic purchases and networking. |
| Are all prerequisites mandatory, or do some support OR groups? | Changes tree semantics and unlock validator. |
| Can research be reset/refunded or lost on death? | Changes persistence and downstream prerequisites. |
| Are awards repeatable, first-time only, consumable or limited per target? | Determines exploit protection and progression speed. |
| Per stack, per item count, per output or per event? | Critical for balancing batch crafts and partial pickup. |
| Are vanilla or modded items and advancements default-rewarded? | Unrestricted reward defaults create farming loopholes. |
| What happens after config reload or removal of a node? | Existing unlock IDs, missing recipe mappings and sync must be handled. |
| Can another player trade a gated item? | Recipe unlock and item possession/use are separate restrictions. |
| Does crafting gating include vanilla 2x2/3x3, other machines or automation? | Determines enforcement approach. |
| What is the actual tool/mob compatibility model? | Avoids awarding RP for invalid or repeatedly attempted interactions. |
| Server-wide or per-world JSON? How does reload happen? | Host customization and save behavior. |
| Which final UI layout, node size, icons and visual states? | Current GUI only has a preliminary frame/canvas implementation. |
| Should nodes use texture images or item stacks as icons? | Determines asset loading and rendering method. |

## 15. Development status and roadmap

### 15.1 Current project status

| Subsystem | Observed state |
|---|---|
| Research Table menu/screen | Actual partial Java code provided by developer; rendering frame/background and drag variables exist. |
| Research loader | Developer attempted implementation and reported a compile error; no subsequent success was established. |
| Data model and caching | Example code discussed; not verified against actual classes. |
| Player capability and persistence | Design and snippets discussed; implementation status unverified. |
| RP and JSON rewards | Requirements and examples established; code not tested or confirmed. |
| Craft gating | User requested it; early mechanism was incorrect for target, implementation unresolved. |
| Advancements/custom criteria | Concepts and examples discussed; version corrections required. |
| Node component/rendering | Requested modular refactor; example component proposed, integration unverified. |
| Node layout | Multiple approaches discussed; final approach unresolved. |
| Anti-abuse | Problem identified; proposals not sufficient as originally written; final policy open. |

### 15.2 Recommended implementation order

| Phase | Deliverable | Acceptance criteria |
|---|---|---|
| 1 | Forge version and registry cleanup | Build and run in 1.18.2/Java 17; eliminate incompatible API snippets. |
| 2 | Research node definitions and cache | Parse valid JSON, reject duplicates/cycles/dangling refs, deterministic node IDs. |
| 3 | Player data capability | Save/load RP and unlock IDs; correct per-player isolation, clone policy and sync. |
| 4 | Central RP service + config | Server-owned editable JSON, validation, multiplier math and clear award results. |
| 5 | Event adapters and anti-abuse | Correctly award crafting, advancement, pickup and successful tool interactions; prevent drop/pickup loops. |
| 6 | Unlock transaction | One atomic server-side purchase, prerequisite checks and client update. |
| 7 | Research Table GUI | Read correct synchronized data, render cached nodes/connectors, pan and clip, support hover/click. |
| 8 | Recipe gating | Select and verify pre-output gating strategy across desired crafting paths. |
| 9 | Balance/compatibility | Define costs and content, test multiplayer, dedicated server, resource/config reload, UI scaling and edge cases. |

### 15.3 Suggested test matrix

| Test | Expected outcome |
|---|---|
| Missing or malformed JSON | Clear error; no partial cache. |
| Duplicate node or missing prerequisite | Build/reload rejects invalid graph. |
| Dependency cycle | Detected before layout or unlock. |
| Player A and player B use same table | Independent RP and unlocked nodes. |
| Relog and restart | Player data restored. |
| Death and respawn | Matches selected persistence policy; no duplicated claims. |
| Forge dedicated server launch | No accidental client class loading. |
| Client attempts unlock without enough RP | Server rejects. |
| Rapid duplicate unlock clicks | Only one deduction/purchase. |
| Unlisted action | No award under recommended explicit-allowlist policy. |
| Partial stack pickup | Award based on intended policy and actual pickup. |
| Drop and reclaim same item | No repeated RP under selected protection. |
| Two players trade/drop repeatedly | No unlimited rewards under selected protection. |
| Craft, uncraft and repeat | No unintended infinite farming. |
| Valid tool on valid mob succeeds | Correct configured reward once. |
| Wrong mob, wrong hand, canceled interaction | No accidental or double reward. |
| Advancement revoke/re-grant | Matches once-per-advancement policy. |
| Locked craft via inventory/table/shift-click | No output or consumed ingredients before permission. |
| Unlocked craft | Normal output and intended reward. |
| Drag beyond node bounds | No offscreen accidental clicks; all nodes still reachable. |
| Change GUI scale or window size | Correct clipping and hit testing. |
| Resize texture to 512 × 512 | Correct UVs and rendered dimensions. |

## 16. Deliverables and limitations

The accompanying ZIP contains three original concept illustrations:
```text
project_summary.md
images/
    research_table_tree_concept.png
    sampling_workshop_concept.png
    research_node_states_concept.png
```

Extract the ZIP into the same folder as this Markdown file so that the relative links resolve. No earlier images were generated or attached within the research-system conversation itself; the included artwork is newly generated, illustrating the concepts in this conversation. Examples of RP amounts, nodes, sampling equipment, aesthetic and tooltips in mockups are not confirmed balancing decisions or final resource files. The mockups also depict speculative branch labels, traits, indicators and node states; apparent dependencies are illustrative and not a validated progression graph.

This summary is based on the provided conversation. It does not claim to reconstruct the complete wider GeneticsMod design, nor does it assume any suggested code has already been implemented. Actual compilation, game execution, server sync, recipe enforcement and RP balance require integration testing in the project's Forge 1.18.2 workspace.

### 16.1 Validation performed

- Compared the document against the conversation's topics and concrete examples.
- Parsed all 10 Mermaid blocks with a Mermaid syntax parser (headless syntax-only check; diagram rendering was not tested).
- Checked JSON examples for valid JSON syntax.
- Checked that the three relative image links exactly match the three PNG files in the accompanying ZIP.
- No repository files were changed, and no Minecraft build was attempted.
