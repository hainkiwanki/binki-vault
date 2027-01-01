---
tags: []
color: "#f4dc7a"
---

# Genetics Mod — Research Node Retrieval and GUI Selection

**Conversation summary:** Java research-node loading, unlocked-node lookup, list iteration, and single-selection GUI buttons.  
**Project:** Minecraft Genetics Mod (`com.hainkiwanki.geneticsmod`).  
**Scope:** This conversation only. The wider mod's genetics, progression, networking, and game-design systems are outside its scope unless explicitly mentioned here.  
**Implementation status:** Code excerpts supplied; proposed changes discussed but not applied to a repository or verified in-game.

## 1. Overview

The conversation concerns a research-table screen where research nodes are retrieved from a cache and a player's research data, then represented by individual graphical buttons. The user wants to retrieve unlocked research nodes, iterate over a list in Java, and ensure that selecting one research node deselects any previously selected node.

The provided code uses Java, Gson, and Minecraft GUI APIs such as `PoseStack`, `Button`, `RenderSystem`, `TextComponent` and `ResourceLocation`. The wider project context identifies Minecraft/Forge 1.18.2; the exact build configuration was not supplied in this exchange.

### 1.1 Status and terminology

| Label | Meaning |
|---|---|
| **Provided** | Existing code or facts explicitly supplied by the user. |
| **Requirement** | Behavior explicitly requested by the user. |
| **Suggested** | An approach proposed in the conversation; adoption has not been confirmed. |
| **Follow-up recommendation** | A technical improvement identified during this summary, not an earlier confirmed decision. |
| **Open** | Missing information or a decision not yet made. |

### 1.2 Main requirements

| ID | Requirement | Status |
|---|---|---|
| R1 | Retrieve the complete `ResearchNode` objects corresponding to a player's unlocked research IDs. | Requirement; filtering approach suggested. |
| R2 | Iterate over a Java list of research nodes. | Requirement; enhanced for-loop example supplied. |
| R3 | Create a GUI button for each node returned by player research data. | Provided implementation. |
| R4 | Provide distinct normal, hovered, and selected visual states. | Provided implementation. |
| R5 | Selecting one research node must deselect the previously selected node. | Requirement; a shared button manager was suggested. |
| R6 | Preserve each button's association with its research node and click callback. | Provided implementation; retained in the suggested solution. |

## 2. Research-node data loading

### 2.1 Provided implementation: `ResearchNodeLoader`

The user supplied a static cache keyed by string IDs. Gson is instantiated, but the code that reads JSON or fills the cache was not provided.

```java
public class ResearchNodeLoader {
    private static final Gson GSON = new GsonBuilder().create();
    private static final Map<String, ResearchNode> researchNodeCache = new HashMap<>();

    public static ResearchNode getNodeById(String id) {
        return researchNodeCache.get(id);
    }

    public static List<ResearchNode> getAllNodes() {
        return researchNodeCache.values().stream().toList();
    }
}
```

| Member | Type | Purpose |
|---|---|---|
| `GSON` | `Gson` | JSON serialization/deserialization utility; initialization is shown but loading is not. |
| `researchNodeCache` | `Map<String, ResearchNode>` | Static index of research definitions by ID; backed by `HashMap`. |
| `getNodeById(String id)` | `ResearchNode` | Direct lookup by ID; may return `null` for an unknown or missing key. |
| `getAllNodes()` | `List<ResearchNode>` | Snapshot list of the cache values returned through a stream. |

### 2.2 Provided player research data

The user also supplied a set that stores unlocked node IDs:

```java
private Set<String> unlockedNodes = new HashSet<>();
```

The exact containing class was not shown in that initial snippet. The key distinction is that `unlockedNodes` stores **IDs**, not full research-node objects.

### 2.3 Architecture diagram

```mermaid
flowchart TD
    A["ResearchNodeLoader"] --> B["Static cache: ID to ResearchNode"]
    B --> C["getNodeById(id)"]
    B --> D["getAllNodes()"]
    E["Player research data"] --> F["Set of unlocked node IDs"]
    D --> G["Filter cached definitions"]
    F --> G
    G --> H["List of unlocked ResearchNode objects"]
    E --> I["getResearchNodes() shown later"]
    I --> J["Research table screen"]
    H -.->|Possible integration| I
    J --> K["ResearchNodeButton instances"]
```

The dashed connection is intentionally tentative: the conversation did not show that the later `getResearchNodes()` method is actually implemented using the earlier unlocked-node filtering example.

## 3. Retrieving unlocked research nodes

### 3.1 Suggested stream approach

The assistant recommended filtering all loaded definitions based on whether their IDs occur in the player's unlocked ID set.

```java
import java.util.List;
import java.util.Set;
import java.util.HashSet;
import java.util.stream.Collectors;

public class ResearchNodeManager {
    private Set<String> unlockedNodes = new HashSet<>();

    public List<ResearchNode> getUnlockedNodes() {
        return ResearchNodeLoader.getAllNodes().stream()
                .filter(node -> unlockedNodes.contains(node.getId()))
                .collect(Collectors.toList());
    }
}
```

The `HashSet` import above fills an omission in the original assistant example. The example class name `ResearchNodeManager` was illustrative, not confirmed as an existing class in the project.

### 3.2 Algorithm

1. Obtain every cached research definition from `ResearchNodeLoader.getAllNodes()`.
2. Read each node's ID.
3. Check membership in `unlockedNodes`.
4. Keep nodes with matching IDs.
5. Collect the matching `ResearchNode` objects into a list.

```mermaid
flowchart TD
    A["Get cached research definitions"] --> B["Read next node"]
    B --> C{"Node ID in unlockedNodes?"}
    C -->|Yes| D["Include node"]
    C -->|No| E["Skip node"]
    D --> F{"More nodes?"}
    E --> F
    F -->|Yes| B
    F -->|No| G["Return unlocked-node list"]
    A -.->|Empty cache| G
```

### 3.3 Assumptions and edge cases

- The original suggestion assumes a `ResearchNode.getId()` accessor. In the later GUI example, IDs are accessed as `node.id`. The actual class must determine which one to use; neither accessor form should be invented as confirmed.
- An empty unlocked set returns an empty list.
- IDs absent from the cache are omitted by the filtering implementation.
- Duplicate unlocked IDs are prevented by the set.
- A `HashMap` does not provide a guaranteed GUI ordering; a sort order or explicit list should be defined if research positions must stay stable.
- The shown loader creates a new list via `Stream.toList()` (Java 16+), which is unmodifiable. The collected filtered list is separate; `Collectors.toList()` itself does not guarantee a particular list implementation or mutability contract.
- No loading, reload, synchronization, serialization, or player-data persistence code was supplied.

### 3.4 Optional direct-lookup alternative

**Follow-up recommendation (not discussed or selected in the original exchange):** Because the cache already supports keyed lookup, a player who has unlocked only a small fraction of all research can instead iterate unlocked IDs and resolve them directly. This avoids scanning all cached definitions.

```java
public List<ResearchNode> getUnlockedNodes() {
    return unlockedNodes.stream()
            .map(ResearchNodeLoader::getNodeById)
            .filter(Objects::nonNull)
            .toList();
}
```

Requires `java.util.Objects`. This still has no guaranteed ordering if `unlockedNodes` is a `HashSet`, and returns an unmodifiable list. Unknown IDs are intentionally dropped; whether to log or preserve them is open.

| Approach | Work (average hash lookups) | Unknown IDs |
|---|---|---|
| Original cache-filter suggestion | O(N), N = total cached definitions | Automatically omitted |
| Optional direct-ID lookup | O(U), U = unlocked IDs | Explicit null filtering |

These are algorithmic estimates rather than measured performance. Both approaches need compatible access to the loaded cache.

## 4. Iterating over node lists

The user next asked how to loop over a Java list with a for-each loop.

### 4.1 Suggested enhanced for-loop

```java
List<ResearchNode> nodes = ResearchNodeLoader.getAllNodes();

for (ResearchNode node : nodes) {
    System.out.println("Node ID: " + node.getId());
}
```

The iteration variable `node` represents each list element. This can be used to call methods, read fields, or mutate the object if it is mutable. Structural modification of the list during enhanced iteration is generally unsafe; use an appropriate iterator or another collection-building strategy when removal is required.

### 4.2 Indexed iteration in the GUI

The user later chose an indexed loop in the supplied code. That is useful here because the numeric index determines the button's horizontal position.

| Loop | Best fit |
|---|---|
| Enhanced `for (ResearchNode node : nodes)` | Iterating over node objects when the position is irrelevant. |
| Indexed `for (int i = 0; i < nodes.size(); i++)` | Creating a row of GUI components whose positions depend on the index. |

## 5. Research table: GUI button construction

### 5.1 Provided screen method

The user showed how the current screen builds buttons from the player's research data:

```java
private void renderPlayerNodes(PoseStack pPoseStack) {
    List<ResearchNode> playerDataNodes =
            this.menu.getPlayerResearchData().getResearchNodes();

    int x = (width - imageWidth) / 2;
    int y = (height - imageHeight) / 2;

    for (int i = 0; i < playerDataNodes.size(); i++) {
        ResearchNode node = playerDataNodes.get(i);

        ResearchNodeButton button =
                new ResearchNodeButton(node, x + i * 30, y, (btn) -> {
                    System.out.println(node.id);
                });

        this.nodeButtons.add(button);
        addRenderableWidget(button);
    }
}
```

### 5.2 Layout and interactions

| Property | Provided value or behavior |
|---|---|
| Data source | `this.menu.getPlayerResearchData().getResearchNodes()` |
| Container origin | `x = (width - imageWidth) / 2`, `y = (height - imageHeight) / 2` |
| X location | `x + i * 30` |
| Y location | Same `y` for every button |
| Button dimensions (constructor) | 28 × 28 GUI pixels |
| Horizontal spacing | 30 pixels between origins |
| Local collection | `this.nodeButtons` |
| Widget registration | `addRenderableWidget(button)` |
| On-press action | Prints `node.id` to standard output |

A 30-pixel pitch and a 28-pixel interaction width leave a nominal 2-pixel gap between button hit areas. The row does not wrap, scroll, or place nodes according to research prerequisites in the provided code.

![Concept mockup of a research table with one selected node in a horizontal row](images/research_table_selection_mockup.png)

*Concept illustration only.* This newly generated UI mockup demonstrates how exclusive selection could look inside a custom voxel-style genetics research panel. The detailed panel, icons, links between the tiles, color choices, and decorative arrangement are illustrative, not approved designs or implemented features. The actual row length and artwork depend on the existing mod assets.

## 6. ResearchNodeButton: existing widget

### 6.1 Class and dependencies

The provided class is in the package:

```java
package com.hainkiwanki.geneticsmod.gui.renderer.components;
```

It extends Minecraft's `net.minecraft.client.gui.components.Button` and refers to:

- `GeneticsMod`
- `ResearchNode`
- `RenderSystem`
- `PoseStack`
- `NarrationElementOutput`
- `GameRenderer`
- `TextComponent`
- `ResourceLocation`

The class associates each button with a research node, draws a portion of a GUI texture, and stores its own selection state.

### 6.2 Fields and constructor

```java
ResourceLocation buttonTexture = new ResourceLocation(
        GeneticsMod.MOD_ID, "textures/gui/research_table.png"
);
private boolean isSelected = false;
private ResearchNode researchNode = null;

private int u = 228, v = 0;
private final int textureWidth = 28;

public ResearchNodeButton(ResearchNode node, int x, int y,
                          Button.OnPress pOnPress) {
    super(x, y, 28, 28, TextComponent.EMPTY, pOnPress);
    this.researchNode = node;
}
```

| Member | Purpose / observation |
|---|---|
| `buttonTexture` | Texture atlas resource: `textures/gui/research_table.png`. |
| `isSelected` | Per-button persistent visual selection; initially false. |
| `researchNode` | Node associated with the widget; assigned from the constructor. |
| `u = 228, v = 0` | Declared texture coordinates but not used in the shown drawing method. |
| `textureWidth = 28` | Declared size constant but not used in the shown drawing method. |
| `TextComponent.EMPTY` | No text displayed by the standard button label. |
| `Button.OnPress` | Callback supplied by the screen. |

### 6.3 Rendering

```java
@Override
public void renderButton(PoseStack pPoseStack, int pMouseX, int pMouseY,
                         float pPartialTick) {
    pPoseStack.pushPose();
    RenderSystem.setShader(GameRenderer::getPositionTexShader);
    RenderSystem.setShaderTexture(0, buttonTexture);

    if (this.isSelected) {
        this.blit(pPoseStack, x, y, 0, 178, 26, 26);
    } else {
        if (this.isHovered) {
            this.blit(pPoseStack, x, y, 0, 204, 26, 26);
        } else {
            this.blit(pPoseStack, x, y, 0, 230, 26, 26);
        }
    }

    pPoseStack.popPose();
}
```

| State | Condition | Texture U | Texture V | Draw width × height |
|---|---|---:|---:|---|
| Selected | `isSelected` | 0 | 178 | 26 × 26 |
| Hovered | Not selected and `isHovered` | 0 | 204 | 26 × 26 |
| Normal | Neither selected nor hovered | 0 | 230 | 26 × 26 |

Selected state takes precedence over hover. The texture atlas content was not provided, so visual details and valid texture bounds have not been independently checked.

![Concept illustration of normal, hovered, and selected research-button states](images/research_button_states_mockup.png)

*Concept illustration only.* The sample colors and DNA icon are newly generated visual examples; the real button uses the texture-region coordinates above. The source texture was not available in this conversation.

### 6.4 Existing mouse and selection methods

```java
@Override
public boolean mouseClicked(double pMouseX, double pMouseY, int pButton) {
    if (pButton == 0) {
        this.isSelected = this.clicked(pMouseX, pMouseY);
    }
    return super.mouseClicked(pMouseX, pMouseY, pButton);
}

public void isSelected() {
    this.isSelected = true;
}

public void deselect() {
    this.isSelected = false;
}

@Override
public void updateNarration(NarrationElementOutput pNarrationElementOutput) {
}
```

The original mouse method makes individual buttons selected or unselected based on whether that button's hit test succeeds. However, the buttons cannot reliably coordinate exclusive selection through their own local flags: screens may dispatch clicks only to certain children or stop dispatch after a widget consumes the event.

The method named `isSelected()` is a mutating void method rather than a conventional boolean getter. This can be confusing, especially once the state must be read by the rest of the screen.

## 7. Exclusive selection requirement

### 7.1 Desired behavior

The user's final question asks how to make selecting one research-node button disable its selected appearance when another research-node button is clicked.

The apparent requirement is a **single-selection group**: at most one button has `isSelected == true` at a time. Here, deselection refers to the visual selection state, not disabling the button's clickability. The original wording did not fully settle whether clicking the currently selected button should toggle it off or whether clicking empty space should clear selection.

| Interaction | Behavior under the assistant's suggested approach |
|---|---|
| Open screen | No selected node (initial manager pointer is null). |
| Click button A | A is selected. |
| Click button B | A is deselected; B is selected. |
| Click B again | B stays selected (not a toggle). |
| Click outside buttons | No selection change. |
| Click with another mouse button | No change from the custom left-click selection logic. |

The last three behaviors are properties of the proposed code, not independently confirmed user requirements.

### 7.2 Selection flow

```mermaid
flowchart TD
    A["Left click on a research button"] --> B{"Button hit test succeeds?"}
    B -->|No| C["Leave selection unchanged"]
    B -->|Yes| D["Request selection from shared manager"]
    D --> E{"Previously selected button exists?"}
    E -->|Yes| F["Set previous button selected = false"]
    E -->|No| G["Store newly selected button"]
    F --> G
    G --> H["Set new button selected = true"]
    H --> I["Invoke normal button press handling"]
    I --> J["Existing callback prints node ID"]
```

### 7.3 Proposed solution: shared ButtonManager

The assistant suggested introducing a shared controller to track the selected button. All buttons in the same logical selection group receive the same manager instance.

```java
import java.util.ArrayList;
import java.util.List;

public class ButtonManager {
    private ResearchNodeButton selectedButton = null;
    private List<ResearchNodeButton> buttons = new ArrayList<>();

    public void registerButton(ResearchNodeButton button) {
        buttons.add(button);
    }

    public void selectButton(ResearchNodeButton button) {
        if (selectedButton != null) {
            selectedButton.setSelected(false);
        }

        selectedButton = button;
        selectedButton.setSelected(true);
    }
}
```

This tracks a single selected button reference. When selecting a different widget, the manager clears the previous flag before setting the new one. The list registration was included in the original proposal, but is unused by `selectButton`; it is not necessary for this specific selection algorithm.

The package and import for `ResearchNodeButton` would have to match the actual file placement.

### 7.4 Proposed modifications to ResearchNodeButton

The proposed class preserves the original texture rendering and extends the constructor to accept a shared manager. The replacement portions are:

```java
private ButtonManager buttonManager;

public ResearchNodeButton(ResearchNode node, int x, int y,
                          Button.OnPress pOnPress,
                          ButtonManager buttonManager) {
    super(x, y, 28, 28, TextComponent.EMPTY, pOnPress);
    this.researchNode = node;
    this.buttonManager = buttonManager;
}

@Override
public boolean mouseClicked(double pMouseX, double pMouseY, int pButton) {
    if (pButton == 0 && this.clicked(pMouseX, pMouseY)) {
        buttonManager.selectButton(this);
    }

    return super.mouseClicked(pMouseX, pMouseY, pButton);
}

public void setSelected(boolean selected) {
    this.isSelected = selected;
}

public boolean isSelected() {
    return this.isSelected;
}
```

Key changes:

- Pass `ButtonManager` into every `ResearchNodeButton`.
- On a successful left-click hit test, delegate selection to the manager.
- Replace the mutating `void isSelected()` method with a conventional boolean getter.
- Add a setter for the manager to control the state.
- Keep the superclass click handler so the supplied on-press callback still runs.
- The original proposed class no longer uses a separate `deselect()` method; `setSelected(false)` provides equivalent functionality.
- Keep the existing empty narration override unless a proper implementation is later provided.

### 7.5 Proposed screen integration

The assistant suggested constructing one manager before the indexed loop:

```java
private void renderPlayerNodes(PoseStack pPoseStack) {
    List<ResearchNode> playerDataNodes =
            this.menu.getPlayerResearchData().getResearchNodes();

    int x = (width - imageWidth) / 2;
    int y = (height - imageHeight) / 2;

    ButtonManager buttonManager = new ButtonManager();

    for (int i = 0; i < playerDataNodes.size(); i++) {
        ResearchNode node = playerDataNodes.get(i);

        ResearchNodeButton button =
                new ResearchNodeButton(node, x + i * 30, y, (btn) -> {
                    System.out.println(node.id);
                }, buttonManager);

        buttonManager.registerButton(button);
        this.nodeButtons.add(button);
        addRenderableWidget(button);
    }
}
```

### 7.6 Sequence diagram

```mermaid
sequenceDiagram
    actor Player
    participant A as Research button A
    participant B as Research button B
    participant M as Shared ButtonManager
    Player->>A: Left click
    A->>M: selectButton(A)
    M->>A: setSelected(true)
    A-->>Player: Selected texture
    Player->>B: Left click
    B->>M: selectButton(B)
    M->>A: setSelected(false)
    M->>B: setSelected(true)
    B-->>Player: Selected texture
    Note over A,B: Only B remains selected
```

### 7.7 State machine

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Hovered: Pointer enters
    Hovered --> Normal: Pointer leaves
    Normal --> Selected: Manager selects node
    Hovered --> Selected: Manager selects node
    Selected --> Selected: Pointer movement or same-node selection
    Selected --> Normal: Another node selected and pointer outside
    Selected --> Hovered: Another node selected and pointer over this node
```

This represents the intended visible state hierarchy, not additional actual state fields. Hover is independently computed by the widget and selection overrides its display.

## 8. Implementation review and technical risks

### 8.1 Existing issues and suggested improvements

| Priority | Risk / limitation | Explanation and proposed verification |
|---|---|---|
| High | Repeated widget creation | The method is called `renderPlayerNodes` and accepts a `PoseStack`. If it runs each frame, it will repeatedly create and register widgets, accumulating copies and resetting grouping. Its invocation frequency was not supplied. |
| High | Manager lifetime | The proposed manager is a local variable inside the creation method. It works for one batch; if widgets are regenerated, separate managers can allow multiple selected buttons across batches unless old widgets are removed and their state deliberately rebuilt. |
| High | Selection vs acceptance | The suggested custom mouse method delegates selection before `super.mouseClicked` decides whether to accept the event. Exact widget gating and event dispatch must be checked against the actual Minecraft version. |
| Medium | Keyboard and accessibility | Selection only occurs in the custom mouse handler; another activation path could invoke the original press callback without updating the selection. Narration is currently empty and the label has no text. |
| Medium | No guaranteed ordering | The loader uses `HashMap`; unlocked IDs use `HashSet`. A stable GUI order must be expressly defined if it matters. |
| Medium | Long node rows | Horizontal-only placement may exceed the GUI width for larger lists; wrapping, scrolling, and clipping are not shown. |
| Medium | Click and sprite size mismatch | Buttons have a 28 × 28 hit box but render a 26 × 26 rectangle. This may be intentional, but the two-pixel difference should be checked. |
| Low | Unused fields | `u`, `v`, `textureWidth` and the manager's registered list are not used in the shown logic. |
| Low | Null and reload handling | Unknown IDs can be skipped, but behavior for changing research definitions, revoked unlocks, or stale selection after a reload was not established. |

### 8.2 Recommended screen lifecycle

**Follow-up recommendation, not a confirmed implementation:** Create/register buttons in the screen's widget initialization or an explicit refresh routine rather than in a per-frame drawing method. If the screen size or available nodes change, rebuild the widgets deliberately, clear previous registrations where appropriate, and preserve or reset selection according to the chosen UX.

A shared selection controller should have the same lifetime as the button group. If selection must survive reconstruction, consider storing the selected node ID instead of only a widget object.

### 8.3 Simpler alternative using the existing nodeButtons list

**Follow-up recommendation, not part of the original proposed manager implementation:** If the screen owns all research buttons, a separate manager class may be unnecessary. Selection can be controlled from the already-supplied on-press callback. This also aligns selection with the button's normal activation path. Remove the custom `mouseClicked` override when using this design.

In the button class:

```java
public void setSelected(boolean selected) {
    this.isSelected = selected;
}

public boolean isSelected() {
    return this.isSelected;
}
```

In a screen helper method:

```java
private void selectResearchNodeButton(ResearchNodeButton selected) {
    for (ResearchNodeButton button : this.nodeButtons) {
        button.setSelected(button == selected);
    }
}
```

Inside the existing button-construction loop:

```java
ResearchNodeButton button =
        new ResearchNodeButton(node, x + i * 30, y, (btn) -> {
            selectResearchNodeButton((ResearchNodeButton) btn);
            System.out.println(node.id);
        });

this.nodeButtons.add(button);
addRenderableWidget(button);
```

This assumes that `nodeButtons` is a collection of the current group's `ResearchNodeButton` instances and that the callback receives the widget instance created above. It requires the original four-argument constructor, not the manager-accepting version. The list-based solution changes all button flags each time, O(B) for B buttons; the manager switches only the previous and current reference in O(1).

| Option | Selection ownership | Advantages | Trade-offs |
|---|---|---|---|
| Suggested shared ButtonManager | Dedicated group controller | Explicit single-selection tracking; O(1) updates | Extra class and instance lifetime to manage |
| Optional screen callback | Screen, using existing button collection | Less code and no separate class; updates selection on normal press handling | O(B) on each press; current collection must be maintained correctly |

Only one approach should be selected, not both applied concurrently.

## 9. Decisions, alternatives, and unresolved matters

### 9.1 Confirmed requirements and supplied implementation

- Java-based research nodes are indexed by string ID.
- Unlocked-node IDs are stored in a set.
- Research-table buttons are built from player research data.
- The provided GUI implementation creates one horizontal button row with 30-pixel pitch.
- The widget displays existing atlas regions corresponding to selected, hovered, and normal visuals.
- Clicking a research-node button currently logs its ID.
- User wants single-selection behavior managed across buttons.

### 9.2 Suggestions discussed, not confirmed as implemented

- Filter all cached nodes by their unlocked IDs.
- Use the enhanced for-loop for node-list iteration without index requirements.
- Use a shared `ButtonManager` and pass it to the constructor.
- Have the manager deselect the last button and select the new one.
- Replace the mutating `isSelected()` method with `setSelected(boolean)` and a boolean getter.

### 9.3 Rejected or superseded ideas

No suggestion was explicitly rejected by the user. The original per-widget mouse-click assignment is the implementation targeted for replacement because it does not reliably coordinate exclusive selection. The original mutating `isSelected()` method and separate `deselect()` method were superseded in the proposed manager example; whether that refactoring was accepted is unknown.

### 9.4 Outstanding questions

1. Does `ResearchNode` actually expose `getId()`, public `id`, or both?
2. Which class owns `unlockedNodes`? What does `getResearchNodes()` return — all nodes, unlocked nodes, or some broader subset such as available nodes?
3. Where and when is `renderPlayerNodes` invoked?
4. Is the screen intended to have zero or one selected button, or exactly one by default?
5. Does clicking the selected node toggle it off?
6. Should clicking blank space clear a selection?
7. Should selection persist when a screen is resized or reopened, after player-data refresh, or after a resource reload?
8. Should the row be ordered by a defined research progression, ID, or some other property?
9. Are locked nodes visible, and if so, should they be selectable?
10. What information should appear for the selected node beyond the current debug log?
11. Should keyboard activation or narration be supported?
12. Should the interaction bounds match the 26 × 26 sprite rather than the current 28 × 28 widget?
13. Where is the cache loaded and how do data reload or client/server synchronization affect it?

## 10. Development roadmap

All stages below are recommendations for continuing work, not claims that changes have already been applied.

| Stage | Task | Completion condition |
|---|---|---|
| 1 | Verify the research data API and node ID accessor. | Filter returns the correct full node objects without unknown/null entries. |
| 2 | Determine whether the widget-creation method is invoked per frame. | Node widgets are registered once per appropriate screen init or refresh. |
| 3 | Choose a single-selection architecture. | Shared manager or screen callback used consistently within each group. |
| 4 | Verify selection transitions. | Clicking B always clears A; repeated clicks and background clicks follow chosen UX. |
| 5 | Verify rendering and layout. | Correct atlas regions, hit boxes, deterministic ordering, and handling of large lists. |
| 6 | Integrate selected-node details if desired. | The screen exposes the selected node and updates details without relying solely on debug output. |
| 7 | Validate in Minecraft. | Build and manual interaction tests pass; no duplicate widgets or unexplained selection changes. |

### 10.1 Proposed manual test cases

| Test | Expected outcome under the currently proposed manager behavior |
|---|---|
| Empty player research list | No buttons; no selection. |
| Player with one node | One normal button; it becomes selected on click. |
| Click A then B | A becomes unselected; B becomes selected. |
| Click selected B again | B remains selected. |
| Move pointer over a different unselected button | Hovered styling appears without changing selection. |
| Move pointer away from selected B | B remains selected. |
| Click blank space | Selection remains unchanged. |
| Click non-left mouse button | Custom selection behavior does not change. |
| Resize or refresh screen | No duplicate widgets; selection behavior matches the eventual persistence decision. |
| Unknown unlocked ID | The unlocked-node retrieval does not return a null node. |
| Load many nodes | Evaluate clipping and define layout behavior if row exceeds bounds. |
| Keyboard activate a button | Verify expected selection and callback behavior, or explicitly document unsupported behavior. |

## 11. Deliverables and limitations

- The Markdown document captures this conversation's code, requests, assistant proposals, distinctions between provided and proposed behavior, and relevant technical risks.
- Two newly generated concept mockups accompany the GUI discussion. There were no existing images in this conversation to include.
- The five Mermaid diagrams describe data flow, filtering, exclusive selection, selection sequencing, and widget states. All five passed Mermaid syntax parsing; they were not visually rendered as part of this validation.
- No source repository was accessed, edited, committed, or built. No runtime tests were run.
- Existing texture pixels, actual research-node schema, cache initialization, player data persistence, and GUI lifecycle are not visible in the supplied excerpts. Visual mockups therefore use original illustrative styling, not a reconstruction of actual assets.
- Optional implementation improvements in sections 3.4, 8.2, and 8.3 are specifically distinguished from earlier conversation content.
- Extract the accompanying image archive beside this Markdown file so that the images resolve using relative paths.
