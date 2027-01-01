---
tags: []
color: "#f4dc7a"
---

# Minecraft Genetics Mod — Vanilla Mob Modification and Creeper Behavior

**Conversation summary and implementation design notes**  
**Target:** Minecraft Java Edition, Forge 1.18.x (1.18.2 used for the API review)  
**Document date:** 2027-01-01  
**Status:** Concept and technical exploration; no working mod implementation or test results were demonstrated in this conversation.

## 1. Scope and decision record

### 1.1. Project premise

The player can use a genetics system to alter **existing vanilla Minecraft mobs**, rather than simply encountering newly added mobs. The central examples were changing a mob's statistics (health, attack power, aggressiveness toward the player, lactation), adding advanced forms or combined mobs, and granting mob-inspired capabilities to the player.

The discussion then focused on what Forge can do to vanilla mob AI, using the creeper as a concrete example: make all creepers non-aggressive, make TNT attractive to them, breed them with TNT in the same gameplay pattern as cows with wheat, and transform their damaging explosion into a harmless item-producing event.

The original question asked for further content ideas **within Minecraft's modding restrictions**. The resulting technical discussion is primarily about Forge events, goals, entity state, and hooks into existing vanilla behavior.

### 1.2. Status legend

| Label | Meaning |
|---|---|
| **Confirmed** | Explicit user requirement, example requested by the user, or platform choice. Confirmed describes the discussion, not implemented code. |
| **Preliminary** | User idea under consideration or assistant suggestion; not an approved final feature. |
| **Superseded** | An earlier interpretation or approach replaced by a later clarification. |
| **Open** | Design choice or technical detail that remains unresolved. |
| **Technical correction** | A clarification added during this summary after inspecting version-specific API references; not a new game-design decision. |

### 1.3. Main decisions and requested examples

| Item | Status | Notes |
|---|---|---|
| Change vanilla mob attributes and behaviors | Confirmed | Health, attack power, aggression toward the player, lactation, and other traits were the original examples. |
| Use Forge | Confirmed | The user explicitly chose Forge rather than Fabric. |
| Support Forge 1.18.x | Confirmed | The user requested every prior example for this version family. This document checks 1.18.2 (Forge 40.2.1 documentation); exact installed build is not known. |
| Make all creepers non-aggressive | Confirmed | Example of a species-wide behavioral modification; whether the permanent game mechanic is per entity, species, world, player, or another scope remains open. |
| Creepers breed when fed TNT | Confirmed | The user clarified that following or heart particles alone was **not** what they meant; two creepers must reproduce. |
| Harmless creeper explosions that drop items | Confirmed | Neither terrain nor entities should be harmed by the explosion. Loot contents and balancing remain open. |
| TNT attraction analogous to cows following wheat | Preliminary | Feasibility and code were discussed; the user clarified that actual breeding is the essential behavior, but did not explicitly reject attraction as an accompanying feature. |
| Peak evolutions/super versions and combined mobs | Preliminary | User proposed these potential content directions. |
| Player gene-derived powers | Preliminary | User examples: flying, breathing underwater, eating grass. |
| Completely immobilize creepers | Preliminary | Optional assistant suggestion, not required for passivity and conflicts with a useful ranching/following loop. |
| Baby creeper visual growth | Open | Actual offspring is required; a visibly smaller baby with growth over time was suggested, not confirmed. |
| Harmless explosion drops exactly three gunpowder | Preliminary | Example implementation value only; no final item or quantity chosen. |
| Fabric, datapack-only, or Bedrock implementation | Superseded | Discussed before the user chose Forge; not target platforms. |
| Merely renaming a fed creeper or showing hearts instead of offspring | Superseded | Incorrect interpretation of the breeding request. |

### 1.4. Boundaries of this document

This document summarizes the conversation about vanilla mob statistics and behavior, content extensions, and the creeper case study. It does not import unconfirmed designs from other genetics-mod conversations. No repository was modified, no code was compiled or executed inside Minecraft, and no feature is represented as implemented. Images are newly generated conceptual illustrations, not in-game screenshots, texture assets, or approved designs.

---

## 2. Content directions beyond numeric mob statistics

### 2.1. Original proposed directions

| Content area | Examples raised in conversation | Status | Forge implementation implications |
|---|---|---|---|
| Numeric/physiological traits | Health, attack power, lactation | Confirmed examples | Some map onto existing attributes; behavior such as lactation needs custom state and interaction rules. |
| Behavioral traits | Aggressiveness toward player | Confirmed example | Modify goal/target selection or intercept behavior; ordinary numbers alone are insufficient. |
| Peak evolution | Stronger, super-version of a mob; alpha/elite forms | Preliminary | Attribute/behavior changes may reuse an existing entity. New visual identity needs synced data, a render layer, or custom entity/model. |
| Fusion or combined mobs | Blaze + skeleton as a fire archer | Preliminary | Logic can combine behavior modules; a hybrid model, attacks and animation may need bespoke implementation. |
| Player modifications | Fly, breathe underwater, eat grass | Preliminary | Player capabilities/effects/abilities, movement and food interactions; server authority and sync required. |

![Concept mockup of a voxel genetics laboratory with an enhanced creature, hybrid creature and genetically modified adventurer](images/genetics_evolution_and_traits.png)

*Concept mockup: original voxel illustration of three possible directions. The visual designs, laboratory furniture, wings and mutation details are illustrative only.*

### 2.2. Additional brainstormed features

All items in this table were suggestions, not final requirements.

| Category | Ideas from the conversation |
|---|---|
| Elite variants | Alpha or elite creatures with special abilities. |
| Adaptive mutations | Adapt to a biome or damage received. |
| Active mob abilities | Dodging, teleporting, exploding, summoning/calling allies, poisoning, freezing. |
| Support abilities | Passive creatures regenerating or buffing nearby mobs. |
| Relationships | Tame hostile mobs using special items; befriend creatures that normally flee. |
| Mounting | Ride unusual mobs such as spiders and ghasts. |
| Player transformations | Transform into a mob and acquire its abilities; temporary buffs from defeating exceptional mobs. |
| Player senses | Night vision associated with spiders; bat-like echolocation. |
| World content | Mob-infested biomes and mob sanctuaries. |
| Resources | Unique mob drops used to unlock player abilities or craft special equipment. |
| Progression | Collect DNA from mobs to upgrade the player or create hybrids; edit mob stats using a lab/altar UI. |

### 2.3. Implementation feasibility and restrictions

The following analysis classifies the suggested features by likely implementation approach, not by whether they are approved for development. It is an engineering recommendation.

| Feature family | Likely technique | Relative complexity | Key restriction |
|---|---|---|---|
| Maximum health, movement speed, conventional attack damage | Existing `AttributeInstance` base values or modifiers where the entity has the relevant attribute | Low to medium | Not every mob has every attribute; modifying attack damage does not automatically change explosions or every custom attack. |
| Aggression, attraction, fleeing, cooperation | Goal selector edits, targeting hooks and custom goals | Medium | Some vanilla entities use the brain/behavior system instead of only ordinary goals. Avoid assuming every mob has the same AI. |
| Lactation, new feeding interactions, breeding hostile mobs | Events plus custom saved state, timers, interactions, custom goals | Medium | The underlying class may not implement the desired lifecycle mechanic. |
| Teleportation, poison, frost, dodge, ally calls | Events, goals or targeted method hooks | Medium to high | Must account for cooldowns, environment, entity-specific attacks and multiplayer. |
| Harmless explosion / resource conversion | Forge explosion event or targeted hook at the original method | Medium | Block damage, entity damage, knockback and follow-up effects are separate concerns. |
| Riding / taming | Interaction, ownership and mount logic | Medium to high | Existing mobs do not all inherit tameable or rideable behavior; control and animation can need custom code. |
| Peak forms and hybrids | Reusable trait modules; optionally custom renderers/models/entities | High | A numerical change alone cannot create a new model or native animation system. |
| Player powers and transformation | Player state, server hooks, ability management, packets and rendering | Medium to high | Flight interaction with creative/spectator modes, movement prediction and other mods; transformation is much larger than effect application. |
| New biomes, resources and progression | Registries, loot tables, world generation, state, UI | Varies | Broader content and persistence scope; no particular progression recipe was decided here. |

**Key design distinction:** a genetic trait can be numeric, behavioral, physiological, visual, or a player ability. These often need different underlying systems despite sharing a genetic interface.

---

## 3. Modifying vanilla entities in Forge

### 3.1. Technical answer to the original question

Yes. Forge can modify the behavior of existing entities through available events, changes to their AI goals, and, for behavior that is not exposed by events, a targeted Mixin or other compatible hook. Replacing the vanilla entity with a new entity type is not necessary for many changes.

The initial conversation compared approaches:

- **Forge/Fabric:** Java mod APIs and/or Mixins permit much deeper changes to existing behavior than a datapack can.
- **Datapacks only:** commands/functions can alter available attributes and certain NBT flags (e.g. `NoAI:1b`); they cannot arbitrarily inject new Java AI goals. Summoning replacements was mentioned as a workaround.
- **Minecraft Bedrock:** behavior packs are a different platform with their own limitations, outside this Forge Java project.
- **Forge 1.20.x/Fabric examples:** initial code used newer event/API names. They were superseded when the user requested Forge 1.18.x specifically.

### 3.2. Relevant Forge 1.18.2 components

| Component | Purpose in this design |
|---|---|
| `@Mod.EventBusSubscriber(modid = "yourmodid", bus = Mod.EventBusSubscriber.Bus.FORGE)` | Example static Forge bus subscriber. Replace the placeholder mod ID with the actual mod ID. |
| `@SubscribeEvent` | Registers handler methods when used with the relevant event bus mechanism. |
| `EntityJoinWorldEvent` | Apply species/entity AI configuration as mobs enter the world; runs when existing entities are loaded as well as when new ones spawn. |
| `Mob.goalSelector` and `Mob.targetSelector` | Ordinary goals and target-selection goals. Public in the reviewed Forge 1.18.2 API; baseline vanilla mappings may differ in access. |
| `GoalSelector.addGoal(priority, goal)` | Add custom behavior. Lower numerical priority is higher precedence; conflicts depend on the goals' control flags. |
| `GoalSelector.removeGoal(goal)` | Remove an actual installed goal instance. Prefer the API over directly deleting wrapped entries. |
| `GoalSelector.getAvailableGoals()` | Inspect registered `WrappedGoal` objects to find relevant goals. |
| `TemptGoal` | Existing attraction/following goal usable with a `PathfinderMob` and an `Ingredient`. |
| `PlayerInteractEvent.EntityInteract` | Detect right-clicking a mob with an item. Use event cancellation/results consistently. |
| `LivingEvent.LivingUpdateEvent` | Per-living-entity update hook, useful for custom timers but potentially expensive. Not equivalent to injecting immediately before a particular subclass method. |
| `ExplosionEvent.Start` | Cancel a real explosion before it proceeds. |
| `ExplosionEvent.Detonate` | Modify the affected-block and affected-entity lists after calculation. Not cancelable. |
| `Entity#getPersistentData()` | Save mod-specific data on a mob. Does not by itself supply client synchronization or a native lifecycle. |
| `ServerLevel` | Authoritative world context for item consumption, entity spawning, loot, and particle dispatch. |

### 3.3. Suggested architecture

The following diagram is a proposed organization of the ideas, not a confirmed implementation.

```mermaid
flowchart TD
    G["Genetic modification or species rule"] --> C["Resolve applicable traits"]
    C --> A["Attribute modifiers"]
    C --> B["Behavior rules"]
    C --> P["Physiology and lifecycle"]
    C --> X["Special abilities"]
    B --> J["EntityJoinWorldEvent and AI goals"]
    P --> I["EntityInteract and saved state"]
    P --> T["Custom breeding goal or timed updates"]
    X --> E["Explosion events or targeted hook"]
    C --> V["Optional synchronized visual traits"]
    J --> M["Existing vanilla entity"]
    I --> M
    T --> M
    E --> M
    A --> M
    V --> M
```

A species-wide rule (e.g., all creepers are now passive) should be distinguished from an individual entity's genetics. Configuration on spawning/loading alone is not sufficient if a rule may change live while mobs are loaded. The exact data scope, persistence model and application semantics are open.

---

## 4. Case study: passive creepers

### 4.1. User requirement

> I want to for exaple make all creepers not aggressive anymore

All creepers should cease aggressive behavior according to the requested example. Being passive need not mean being motionless: wandering, looking around and optionally following food can remain.

![Concept mockup of a passive explosive-creature ranch, TNT-like bait, heart particles and offspring](images/passive_creeper_ranch.png)

*Concept mockup: illustrative cubical creatures in a ranch, not an actual implementation, vanilla texture, or finalized baby design.*

### 4.2. Historical approach discussed

The first examples tried removing target goals and attack goals on entity join. The Forge 1.18.x version used:

```java
@SubscribeEvent
public static void onEntityJoin(EntityJoinWorldEvent event) {
    if (!(event.getEntity() instanceof Creeper creeper)) return;

    creeper.targetSelector.getAvailableGoals().clear();
    creeper.goalSelector.getAvailableGoals().removeIf(goal ->
        goal.getGoal() instanceof MeleeAttackGoal
    );
}
```

The optional fully idle suggestion also cleared `goalSelector.getAvailableGoals()`. The initial Fabric example canceled `registerGoals()` altogether, and another attempted to remove a newly created target goal rather than the one installed on the mob. Those examples are historical and not reliable drop-in implementations.

### 4.3. Technical corrections and recommended behavior

- Creeper attacks are primarily driven by the swelling/fuse behavior (`SwellGoal`), not a conventional melee hit. Removing only `MeleeAttackGoal` is insufficient to guarantee passivity.
- Clearing all target goals is broader than removing targeting specifically toward players; it also removes other retaliation/targeting behavior. Which interactions should remain is a design choice.
- Remove installed `Goal` instances via `removeGoal` rather than clearing or filtering the collection directly, especially when goals may already be running. Use a copy when iterating.
- Clear any current target when passivity is enabled. Account for re-enabling rules, existing targets added by other mods, and the state of any running swelling goal.
- Preventing automatic hostile targeting does not necessarily prevent manual ignition, fall-related fuse changes, or mod-triggered explosions. Passivity and harmlessness are separate genetic features.
- Do not use `NoAI` or remove all movement goals if the creeper should still roam, follow TNT and breed.
- Reconcile changes idempotently; avoid adding duplicate goals on chunk reload or dimension transfer.
- Perform gameplay changes server-side. Join events can run before a chunk is fully ready; do not make unsafe world/chunk lookups there.

Illustrative 1.18.2-style fragment, assuming a policy of removing every target goal and the native automatic swelling goal; this is **a proposed implementation**, not compiled code:

```java
public static void makePassive(Creeper creeper) {
    for (WrappedGoal wrapped :
            new ArrayList<>(creeper.targetSelector.getAvailableGoals())) {
        creeper.targetSelector.removeGoal(wrapped.getGoal());
    }

    for (WrappedGoal wrapped :
            new ArrayList<>(creeper.goalSelector.getAvailableGoals())) {
        if (wrapped.getGoal() instanceof SwellGoal
                || wrapped.getGoal() instanceof MeleeAttackGoal) {
            creeper.goalSelector.removeGoal(wrapped.getGoal());
        }
    }

    creeper.setTarget(null);
    creeper.setSwellDir(-1);
}
```

This does not restore previously removed goals, clear manual ignition unconditionally, or address every mod interaction. Full code should keep reversible policy state if the player can toggle genetic behavior.

---

## 5. Case study: TNT attraction

### 5.1. Intended interaction

The conversation explored making a creeper react to TNT in the way a cow reacts to wheat. One part of this is attraction: when a player holds TNT, the creeper walks toward them. This is feasible because `Creeper` is a `PathfinderMob` and can be assigned a `TemptGoal`.

### 5.2. Historical Forge 1.18.x snippet

```java
@SubscribeEvent
public static void onEntityJoin(EntityJoinWorldEvent event) {
    if (!(event.getEntity() instanceof Creeper creeper)) return;

    creeper.goalSelector.addGoal(
        1, new TemptGoal(creeper, 1.0D, Ingredient.of(Items.TNT), false)
    );
}
```

| Parameter | Example value | Meaning |
|---|---|---|
| Priority | `1` | High-priority goal. Other goals with matching control flags may compete for movement. |
| Movement speed modifier | `1.0D` | Example movement speed multiplier, not a final tuning value. |
| Ingredient | `Ingredient.of(Items.TNT)` | TNT is the item that attracts a creeper. |
| Can scare | `false` | Player movement does not trigger the usual scare check for this goal. |

### 5.3. Limitations

This goal only handles following/temptation. It **does not** consume TNT, create love mode, choose a mate, create offspring, or change aggression by itself. Active hostile behavior could compete with it. Install only once, on the server, when the relevant genetic trait is enabled, and define how it coexists with breeding movement.

The user ultimately clarified that breeding, not merely attraction, was the required feature.

---

## 6. Case study: breed creepers with TNT

### 6.1. Confirmed interpretation

> i meant make creepers breed when fed tnt

Use TNT in place of wheat to reproduce creepers. Feeding must result in the possibility of actual offspring when two eligible creepers are fed. Hearts and attraction are ancillary feedback, not the complete feature.

Vanilla creepers do not extend the `Animal` or `AgeableMob` classes that implement ordinary animal breeding/age behavior. A Forge mod can still implement an equivalent lifecycle for vanilla creepers using its own data and logic. Adding `TemptGoal` alone is not enough; nor can vanilla `BreedGoal` simply be applied as if a creeper were an animal.

### 6.2. Earlier feeding-only interpretation (superseded)

The earlier Forge 1.18.x answer intercepted `PlayerInteractEvent.EntityInteract` for `Items.TNT`, temporarily called `setCustomName(new TextComponent("😊"))`, broadcast entity event `(byte) 18` for hearts, canceled the interaction and set cancellation result to `InteractionResult.SUCCESS`. The user subsequently clarified that the goal was breeding. The custom name was merely proposed feedback, and should not be treated as a requirement.

### 6.3. Historical breeding prototype

The following was the final implementation sketch in the conversation. It used the mob's persistent NBT to store the time at which it was fed:

```java
@SubscribeEvent
public static void onInteract(PlayerInteractEvent.EntityInteract event) {
    if (!(event.getTarget() instanceof Creeper creeper)) return;
    if (event.getItemStack().getItem() != Items.TNT) return;

    CompoundTag data = creeper.getPersistentData();
    data.putLong("LoveTicks", creeper.level.getGameTime());

    if (!event.getWorld().isClientSide) {
        event.getWorld().broadcastEntityEvent(creeper, (byte) 18);
        event.getItemStack().shrink(1);
    }

    event.setCanceled(true);
    event.setCancellationResult(InteractionResult.SUCCESS);
}
```

The living-update handler sketch then:

1. Checked the presence of the `LoveTicks` tag.
2. Compared the saved time to `creeper.level.getGameTime()`; after more than **200 ticks** (~10 seconds at 20 TPS), it removed the tag and returned.
3. Queried `getEntitiesOfClass(Creeper.class, creeper.getBoundingBox().inflate(3), ...)` for another creeper marked with `LoveTicks`.
4. Selected the first result.
5. Created a new entity with `EntityType.CREEPER.create(creeper.level)`, moved it to the first parent's position, and called `addFreshEntity(baby)`.
6. Removed the tag from both parents and broadcast event 18 for each.

The original values (200 ticks and three-block AABB inflation), first-partner selection, and the position of the child were **prototype suggestions** only. The method created a standard adult vanilla creeper; naming the variable `baby` did not make it a baby.

### 6.4. Suggested breeding state machine

```mermaid
stateDiagram-v2
    [*] --> Eligible
    Eligible --> InLove: Accepted TNT feeding
    InLove --> Eligible: Love period expires
    InLove --> Pairing: Eligible in-love partner found
    Pairing --> InLove: Partner unavailable or pair fails
    Pairing --> Cooldown: Offspring successfully spawned
    Cooldown --> Eligible: Cooldown expires
```

This diagram proposes robust state relationships; mating coordination and cooldown were not implemented in the conversation. A separate age state would be needed if immature children are introduced.

### 6.5. Proposed interaction and reproduction sequence

```mermaid
sequenceDiagram
    actor P as Player
    participant H as Forge interaction handler
    participant A as Creeper A
    participant B as Creeper B
    participant S as Server breeding system
    P->>H: Feed TNT to A
    H->>A: Validate and enter love mode
    H-->>P: Consume item and show feedback
    P->>H: Feed TNT to B
    H->>B: Validate and enter love mode
    S->>A: Find eligible mate
    S->>B: Validate live love state
    Note over A,B: Optional approach AI and mating delay
    S->>S: Reserve pair and create offspring once
    alt Spawn succeeds
        S->>A: Clear love state and set cooldown
        S->>B: Clear love state and set cooldown
        S-->>P: Hearts and offspring
    else Spawn fails
        S->>S: Release pair and resolve retry policy
    end
```

### 6.6. State data and edge cases

| State field | Origin | Purpose |
|---|---|---|
| `LoveTicks` | Original prototype | Stored a game-time timestamp, despite its name implying an elapsed duration. |
| Namespaced trait and love expiry timestamp | Suggested correction | Avoid tag collisions and clarify lifetime; save authoritative data. |
| Breed cooldown | Suggested correction | Stop immediate repeated reproduction and item abuse. |
| Partner reservation or deterministic initiator | Suggested correction | Prevent multiple births from one pairing and duplicate processing. |
| Age / maturity | Optional, open | Gate immature creepers from breeding and support baby growth if selected. |
| Genetic inheritance data | Open | Decide whether offspring copy, mix, mutate or otherwise inherit modified parent traits. |
| Persistence flag | Open | Decide whether ranch-bred creepers should resist normal hostile-mob despawning. |

### 6.7. Technical corrections to the prototype

| Issue | Why it matters | Recommended correction |
|---|---|---|
| State written before side check | Runs on client and server; can cause divergent state. | Mutate saved state, consume items and spawn entities on server only. |
| Every fed TNT is consumed | Original code has no checks for already being in love, cooldown, age, eligibility, alive status, ignition or creative mode. | Accept only valid feeding; consume one TNT only on successful feeding and only when appropriate for creative mode. |
| Event 18 hearts | Animal breeding particles are handled by the relevant animal event logic; a vanilla creeper is not an animal. | Send heart particles explicitly using `ServerLevel.sendParticles(ParticleTypes.HEART, ...)`. |
| First nearby partner | The other creeper might have expired love state, be removed, or be reserved. AABB inflation also includes corners beyond an exact radius. | Verify both live, loaded, eligible, in-range and unexpired; use a distance check if a spherical range is required. |
| Immediate reproduction | A nearby mate triggers immediately, unlike the usual animal approach behavior. | Add a dedicated approach/mating goal if cow-like movement and timing are desired. |
| Per-tick scan | Each in-love creeper could search neighbors every tick, becoming costly in a large ranch. | Check only active entities and consider spaced scans or a custom goal. |
| Duplicate offspring | Parent processing, failure paths and nearby partners need consistent pair ownership. | Use deterministic pair handling, validate/revalidate state, reserve pair, and commit cooldown only once on successful spawn. Server simulation is single-threaded; duplicates are principally a state/order problem. |
| Spawn result ignored | `addFreshEntity` can fail or be canceled. | Check successful creation/insertion before committing successful reproduction. |
| New standard creeper | Vanilla creepers lack ordinary animal breeding age and baby rendering. | A standard offspring is sufficient for an initial reproduction prototype; implement growth separately if wanted. |
| Timing and unloads | Absolute game-time expiry and countdowns differ when chunks unload; server TPS affects real-world duration. | Specify the timer model, same-world pairing and save/load behavior. |
| Hostile despawn / Peaceful | Altering targeting does not automatically change monster-category spawning or despawning behavior and may conflict with Peaceful mode. | Establish ranch persistence and difficulty policies separately. |
| Genetic rule scope | Children may not automatically retain individual traits. | Define inheritance or apply current species policy on spawn. |
| Multi-handler interaction | Entity interaction events run on both sides and may interact with other item/entity hooks. | Handle the correct event(s) and return appropriate cancellation/results; ensure a single accepted interaction. |

### 6.8. Baby appearance and growth

A true baby creeper with a smaller body, different hitbox and maturation is optional. Vanilla `EntityType.CREEPER.create(...)` produces an ordinary creeper. A native ageable animal can use age/baby facilities; the same functionality is not implemented for vanilla creepers. Calling `setBaby(true)` is not a valid general solution for a normal creeper.

Possible routes, still open:

- Reuse the vanilla entity type with custom saved and synchronized age, custom scale/renderer and carefully refreshed entity dimensions.
- Register a custom baby-creeper entity type with its own age, behavior, renderer/model and conversion or growth logic.

The first route better preserves the existing vanilla entity identity; the second may be easier for full control but adds a custom entity. Neither route was selected.

---

## 7. Case study: harmless, resource-producing explosion

### 7.1. User requirement

> make creepers explosion not hurt anything (terrain or entities) and instead drop items?

The blast must not damage terrain or entities and should generate loot instead. It may keep the visual/sound feedback of an explosion. The user did not specify the trigger, whether the creeper survives, which items drop, or quantities.

![Concept mockup of a harmless resource-producing burst with intact terrain and unharmed nearby creatures](images/harmless_resource_burst.png)

*Concept mockup: the particles and resource pellets illustrate the behavior, not finalized loot or exact in-game effects.*

### 7.2. Historical Forge 1.18.x proposal

The conversation proposed canceling the default explosion:

```java
@SubscribeEvent
public static void onExplosionStart(ExplosionEvent.Start event) {
    if (event.getExplosion().getExploder() instanceof Creeper) {
        event.setCanceled(true);
    }
}
```

A second handler used `LivingEvent.LivingUpdateEvent` and checked:

```java
if (creeper.getSwellDir() > 0
        && creeper.getSwell() >= creeper.getMaxSwell()) {
    // Server side:
    creeper.level.explode(null, creeper.getX(), creeper.getY(),
        creeper.getZ(), 0.0F, Explosion.BlockInteraction.NONE);

    ItemEntity itemDrop = new ItemEntity(creeper.level,
        creeper.getX(), creeper.getY(), creeper.getZ(),
        new ItemStack(Items.GUNPOWDER, 3));
    creeper.level.addFreshEntity(itemDrop);
    creeper.discard();
}
```

The intended outcome was a fake explosion (sound/particles if desired), **three gunpowder** as an example drop, and removal of the creeper. The example used a radius of `0.0F` and `Explosion.BlockInteraction.NONE`.

### 7.3. Technical corrections

- The reviewed 1.18.2 Creeper API exposes `getSwellDir()`, `setSwellDir(int)` and `getSwelling(float)`, but not the proposed raw `getSwell()` and `getMaxSwell()` public methods. The underlying `swell` and `maxSwell` fields are private.
- A generic living-update handler is not guaranteed to execute immediately before `Creeper#explodeCreeper()`. The subclass may run its own explosion logic before the update hook.
- `Explosion.BlockInteraction.NONE` is not an entity-safety switch. It governs block interaction, not all entity damage or knockback.
- Calling a zero-radius vanilla explosion just for visuals is unnecessary and may still invoke other mods' explosion handlers. Use explicit sound and particle effects when exact harmlessness is required.
- The cancellation hook prevents the normal explosion but does not guarantee that the creeper will remain alive. The caller's explosion method is separate, and post-explosion discard or lingering effects must be considered.
- `discard()` removes an entity without following normal death/loot paths. Decide whether custom output is exclusive and avoid duplicating ordinary death loot.
- Both `getExploder()` and `getSourceMob()` appear in the reviewed Forge 1.18.2 Explosion API; the first identifies the direct exploding entity and is useful for filtering creeper-origin explosions.

### 7.4. Candidate implementation paths

| Approach | How | Advantages | Caveats |
|---|---|---|---|
| Modify `ExplosionEvent.Detonate` | For matching creeper source, clear affected blocks and entities; emit custom loot once. | Reuses vanilla visual/sound pipeline; simple Forge event approach. | Test fire, knockback, indirect effects, lingering cloud, other mods and event ordering. Not cancelable. |
| Cancel `ExplosionEvent.Start` and produce loot/visuals in the same authoritative handler | Detect applicable creeper source, cancel and use custom particles, sound, loot. | Avoids polling the private fuse timer and creating a second explosion. | Vanilla caller may still remove the creeper and spawn lingering effects. Need once-only handling, and test compatibility. |
| Targeted Mixin into `Creeper#explodeCreeper()` | Replace only the behavior of genetically modified creepers with controlled resource burst. | Precise control over damage, effects and survival. | Extra version/mapping complexity and compatibility risk. Reserve for behavior events cannot guarantee. |

Illustrative alternative using the Forge detonation event (not compiled or tested):

```java
@SubscribeEvent
public static void onCreeperDetonate(ExplosionEvent.Detonate event) {
    if (!(event.getExplosion().getExploder() instanceof Creeper creeper)) {
        return;
    }
    if (!(event.getWorld() instanceof ServerLevel level)) return;

    // Apply only if this creeper has the resource-burst trait.
    // Replace this placeholder with the actual genetics rule check.

    event.getAffectedBlocks().clear();
    event.getAffectedEntities().clear();

    // Example quantity from the conversation, not final balancing.
    ItemEntity loot = new ItemEntity(level,
        creeper.getX(), creeper.getY(), creeper.getZ(),
        new ItemStack(Items.GUNPOWDER, 3));
    level.addFreshEntity(loot);
}
```

This fragment addresses affected lists, but is **not a complete unconditional guarantee of harmlessness** from secondary effects or interacting mods. Production code needs a real trait check, exactly-once loot control and testing. If a potion-effect creeper can leave a lingering cloud, that cloud must be prevented or made harmless as well to meet the user's broad requirement.

### 7.5. Proposed behavior routing

```mermaid
flowchart TD
    A["Creeper explosion begins"] --> B{"Resource-burst trait enabled?"}
    B -->|No| C["Continue ordinary explosion"]
    B -->|Yes| D["Suppress terrain and entity effects"]
    D --> E["Suppress harmful secondary effects"]
    E --> F["Produce harmless visual and sound feedback"]
    F --> G["Generate configured loot once"]
    G --> H{"Should creeper survive?"}
    H -->|No| I["Remove creeper according to policy"]
    H -->|Yes| J["Reset fuse and apply cooldown"]
```

The survival branch and cooldown are unconfirmed design choices. The original code proposed removing the creeper; the user only explicitly required harmlessness and item output.

### 7.6. Important interactions

- Passivity alone does not ensure a creeper's explosion is harmless if ignited by some other means. Harmlessness alone does not prevent it chasing the player.
- If passive creepers do not naturally initiate explosions, the resource-burst system needs a way to trigger them. Manual ignition, genetic interaction or another game action are possible choices; no trigger was agreed.
- A TNT-fed breeder combined with item-producing explosions could establish a renewable resource farm. Loot, feeding cost, cooldown and offspring rules should be balanced to prevent easy unintended duplication loops.
- Charged creepers, potion-effect creepers, nearby TNT, other explosives, players, mobs, item entities and terrain are important regression cases.
- Unmodified vanilla creepers and unrelated explosions should continue to behave normally unless a species-wide rule explicitly applies.

---

## 8. Proposed integrated gameplay loop

The following is a synthesis of the discussed systems rather than an approved progression design.

```mermaid
flowchart LR
    A["Obtain mob DNA"] --> B["Analyze or research trait"]
    B --> C["Install genetic modification"]
    C --> D["Modified mob behavior or physiology"]
    D --> E["New resource or capability"]
    D --> F["Optional breeding"]
    F --> G["Offspring and possible inherited traits"]
    G --> D
    E --> B
    B --> H["Optional player abilities or advanced forms"]
```

For the creeper case study, the player would potentially create a non-hostile population, lure it with TNT, breed it, and obtain resources from controlled harmless bursts. The DNA acquisition and research mechanism, specific recipes, inheritance rules, and unlock order are not defined by this conversation.

---

## 9. Development roadmap and current status

### 9.1. What is complete

- Platform confirmed: Forge 1.18.x.
- Core design direction and concrete creeper examples identified.
- Preliminary event/AI-based implementation sketches discussed.
- References checked for the version-specific technical corrections.

There is **no evidence in this conversation** of a completed implementation, a working repository, a successful build, a multiplayer playtest, or finalized balancing. All code remains illustrative.

### 9.2. Suggested implementation order

| Phase | Deliverable | Acceptance criteria |
|---|---|---|
| 1 — Target setup | Confirm actual Minecraft 1.18.2, Forge 40.x build, mappings, Java and event bus wiring. | Dev client and dedicated server launch; trait registration works. |
| 2 — Trait state | Decide per-entity vs species-wide rules and persistence; apply/remove changes without duplicating goals. | New, saved and currently loaded creepers receive consistent behavior. |
| 3 — Passivity | Remove relevant hostile targeting and automatic swelling logic while retaining ambient AI. | Modified creepers no longer initiate attacks on players; unmodified entities are unchanged. |
| 4 — TNT attraction | Add conditional, idempotent `TemptGoal`, if selected. | Creeper follows TNT and stops appropriately; no conflicting movement/attack goals. |
| 5 — TNT breeding | Implement server-authoritative feeding, pairing, spawning, expiry/cooldown and explicit particles. | Two eligible creepers fed TNT spawn exactly one child; invalid interactions do not consume items. |
| 6 — Resource bursts | Select explosion hook; prevent terrain/entity/secondary harm and generate configured loot. | No direct block damage, damage to entities or knockback if defined as harmful; only the intended drop is created once. |
| 7 — Lifecycle and balance | Decide persistence, age, growth, inheritance, resource quantities and abuse prevention. | Farms work reliably across save/load and are appropriately balanced. |
| 8 — Generalize traits | Extract reusable behavior modules for other vanilla mobs; explore hybrid/evolution/player abilities. | New traits can be introduced with entity-specific adapters instead of duplicated hard-coded logic. |

The ordering is recommended; it was not specified by the user.

### 9.3. Suggested acceptance test matrix

| Test | Expected outcome |
|---|---|
| Natural-spawn and loaded passive creepers | Passivity is applied consistently; no duplicate goals. |
| Turn passivity on while a creeper already has a target | Current hostile target cleared and automatic swelling prevented. |
| Turn passivity off again, if allowed | Normal behavior restored correctly without duplicate goals. |
| Hold and remove TNT | Attraction starts/stops; neither action itself produces offspring. |
| Feed one eligible creeper | One TNT consumed in survival; visible feedback; no offspring without an eligible mate. |
| Feed two eligible creepers near each other | Exactly one new offspring for the successful pairing. |
| Three or more eligible nearby creepers | Single valid parent use per cooldown; no duplicate offspring from the same pairing. |
| Expired, immature, dead, ignited or cooling-down partner | Not eligible according to chosen policy; no incorrect reproduction. |
| Creative-mode feeding | Does not consume items unless the design expressly chooses otherwise. |
| Failed spawn/addition | No silent successful-breeding state; chosen retry or refund behavior works. |
| Reload/dimension shift/dedicated server | Trait state and breeding rules persist; client remains synchronized. |
| Harmless blast near blocks, entities, items and TNT | No unintended terrain alteration, injury, harmful knockback or chain effects; correct loot appears once. |
| Charged/potion-effect creeper | Effects remain harmless under resource-burst rule. |
| Unmodified mobs/explosions | Vanilla behavior unchanged except where expressly configured globally. |
| Large ranch | Partner queries and tick costs remain acceptable without excessive scans. |

---

## 10. Outstanding design questions

| ID | Question |
|---|---|
| Q01 | Are genetic changes global by species, local to individual entities, player-specific, world-wide, or a combination? How does the player unlock/apply them? |
| Q02 | Does passive mean only “not hostile to players,” or no hostile targets/retaliation at all? What happens on manual ignition? |
| Q03 | Is TNT-based following independently unlockable, or bundled with breeding? |
| Q04 | What are actual love duration, mating delay, attraction range, breeding range and cooldown? Is the original 200 ticks / three-block AABB prototype useful? |
| Q05 | Do creepers produce standard-sized offspring, or visible small babies that grow? |
| Q06 | How are parental attributes and behavioral traits inherited? Are mutations possible? |
| Q07 | Do bred creepers despawn naturally, persist permanently, or require ranch/ownership conditions? How should Peaceful difficulty behave? |
| Q08 | How are harmless bursts initiated if creepers no longer attack automatically? |
| Q09 | Does the creeper disappear after the burst, die normally, or stay alive and recover? |
| Q10 | Which items and quantities drop? Is three gunpowder merely a test value, or part of final design? How do charged or modified variants affect drops? |
| Q11 | Should knockback, sound, flash, lingering clouds and secondary effects be disabled, preserved or modified? Broad harmlessness requires preventing harmful outcomes. |
| Q12 | Will traits be configurable/data-driven, hard-coded, or both? How are other mods' entity modifications reconciled? |
| Q13 | Which of the suggested elite forms, fusions, player abilities, world content and progression mechanics should actually ship? |
| Q14 | Which exact Forge 1.18.x build/mappings is the project using? Have Mixins already been configured? |

---

## 11. Technical references and verification notes

These references were consulted during the summary to distinguish version-specific API facts from earlier speculative code. They describe the Forge 1.18.2 (40.2.1) API or Minecraft 1.18.2 mappings rather than proving the examples work in the user's project.

1. [Forge 1.18.2 EntityJoinWorldEvent](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.18.2/net/minecraftforge/event/entity/EntityJoinWorldEvent.html)
2. [Forge 1.18.2 Mob](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.18.2/net/minecraft/world/entity/Mob.html)
3. [Forge 1.18.2 GoalSelector](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.18.2/net/minecraft/world/entity/ai/goal/GoalSelector.html)
4. [Forge 1.18.2 TemptGoal](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.18.2/net/minecraft/world/entity/ai/goal/TemptGoal.html)
5. [Forge 1.18.2 PlayerInteractEvent.EntityInteract](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.18.2/net/minecraftforge/event/entity/player/PlayerInteractEvent.EntityInteract.html)
6. [Forge 1.18.2 LivingEvent.LivingUpdateEvent](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.18.2/net/minecraftforge/event/entity/living/LivingEvent.LivingUpdateEvent.html)
7. [Forge 1.18.2 ExplosionEvent](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.18.2/net/minecraftforge/event/world/ExplosionEvent.html)
8. [Forge 1.18.2 ExplosionEvent.Detonate](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.18.2/net/minecraftforge/event/world/ExplosionEvent.Detonate.html)
9. [Forge 1.18.2 Explosion](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.18.2/net/minecraft/world/level/Explosion.html)
10. [Minecraft 1.18.2 Creeper mappings](https://mappings.dev/1.18.2/net/minecraft/world/entity/monster/Creeper.html)
11. [Forge 1.18.2 Creeper API](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.18.2/net/minecraft/world/entity/monster/Creeper.html)

---

## 12. Deliverable layout and image inventory

Place this Markdown file next to the extracted `images/` directory. Markdown viewers with relative image support will show the illustrations; Mermaid diagrams require a Mermaid-compatible viewer. When viewing raw text, the Mermaid source remains readable and editable.

```
project_summary.md
images/
    genetics_evolution_and_traits.png
    passive_creeper_ranch.png
    harmless_resource_burst.png
```

| Filename | Section | Meaning |
|---|---|---|
| `genetics_evolution_and_traits.png` | 2 | Advanced forms, hybrids and player modifications. |
| `passive_creeper_ranch.png` | 4–6 | Passive mobs, TNT-like attraction and breeding. |
| `harmless_resource_burst.png` | 7 | Non-destructive explosion converted into item output. |

All illustrations are concept mockups generated for this document. No earlier images were present in this specific conversation. The images communicate the discussed gameplay ideas, not finished game assets or exact vanilla Minecraft geometry.

### 12.1. Final packaging validation

- All five Mermaid blocks passed the Mermaid 11.12.2 parser (three flowcharts, one state diagram and one sequence diagram).
- All three PNG files were inspected, validated as readable 1536 × 1024 images, and packed with their exact relative paths underneath `images/`.
- ZIP integrity and the byte-for-byte match of the archived images were checked.
- The Markdown and ZIP are separate deliverables; extract the ZIP alongside the Markdown file to resolve the image references.
- The Java examples have not been compiled or run against a mod project. The references verify relevant API names and signatures, not complete code correctness or gameplay compatibility.

