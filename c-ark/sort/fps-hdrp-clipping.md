---
tags: []
color: "#f4dc7a"
---

# Unity HDRP — First-Person Weapon Rendering, Shadows and Clipping

**Conversation summary and implementation reference**  
**Date:** 2027-01-01  
**Status:** Research / proposed rendering architecture; not implemented or tested in the user's Unity project.

## 1. Scope and objective

The conversation concerns how to render a first-person weapon so that it receives the scene's lighting and environmental shadows while remaining visible when the player approaches geometry such as a wall.

The user quoted a Unity Discussions response about a weapon rendered by a separate overlay camera and asked what “draw the gun using the RenderObjects renderer feature” means. After an initial URP-specific explanation, the user clarified that their project uses **HDRP (High Definition Render Pipeline)**, not URP.

The core recommendation was therefore translated to HDRP: use a **Custom Pass Volume** containing a **Draw Renderers** custom pass and render the first-person weapon late in the main camera's rendering process.

This is a technical subsystem summary, not a complete game design document. No game assets, scene hierarchy, screenshots, scripts, render captures, profiler results, HDRP package version or repository were supplied in this conversation. The concept images are illustrative mockups, not actual Unity captures or approved art designs.

## 2. Decision and evidence register

| Item | Status | Notes |
|---|---|---|
| Unity rendering pipeline | **Confirmed by user** | HDRP. |
| Understand the quoted Render Objects feature | **Confirmed user request** | The term refers to a URP Renderer Feature. |
| Shadow compatibility between environment and first-person weapon | **Discussion objective** | Motivated by the forum example; the user's own exact shadow symptoms were not separately demonstrated. |
| Avoid visual intersection with nearby environment | **Discussion objective** | Keep the viewmodel visible independently of world depth. |
| Single main camera with an HDRP custom pass | **Proposed** | Assistant's recommended alternative; not accepted as a final architecture by the user. |
| GameObject layer named `Weapon` | **Proposed** | Example organizational name, not a required or existing layer. |
| `BeforePostProcess` injection point; Global volume; Draw Renderers | **Proposed** | Initial HDRP configuration to test. |
| `Depth Test = Always` | **Proposed** | Intended to ignore world depth; requires careful testing of viewmodel self-occlusion. |
| Separate weapon camera / overlay stacking | **Deprioritized by recommendation** | The quoted reply recommends removing the gun camera. The user has not rejected all secondary cameras or confirmed how their own cameras are currently implemented. |
| URP Render Objects as the literal HDRP solution | **Not applicable** | URP was the wrong pipeline for the user's project. The conceptual ordering remains relevant. |
| Separate weapon FOV | **Unresolved** | Mentioned by the assistant as a possible next topic, not designed or implemented. |
| Source code and actual validation | **Unresolved** | No C# implementation, custom shader, production profiling or scene test was completed. |

## 3. Original problem and forum explanation

### 3.1 Source of the question

The user provided this [Unity Discussions post](https://discussions.unity.com/t/object-rendered-by-overlay-camera-no-shadow-from-other-objects-on-other-camera/832770/4) and included the relevant reply in the conversation.

The reply describes a URP camera stack where each camera has a separate rendering process and its own `MainLightShadow` pass. An object excluded from a camera's shadow-caster rendering can be absent from that camera's shadow map. If the environment is rendered on a base camera and the weapon on a different overlay camera, the weapon may not receive the expected environmental shadow.

The post recommends removing the gun camera, drawing its objects with a Render Objects feature at a late event such as the post's `BeforeDrawingPostProcessing`, and setting the depth comparison to `Always`.

The exact event wording is retained here as supplied by the user. The normal URP Inspector label is **Before Rendering Post Processing** (API event `BeforeRenderingPostProcessing`), not an HDRP injection-point name.

### 3.2 Conceptual old rendering process (URP example)

```mermaid
flowchart TD
    A["Frame begins"] --> B["World camera"]
    B --> C["World camera shadow pass"]
    C --> D["Render environment"]
    D --> E["Gun overlay camera"]
    E --> F["Gun camera shadow pass"]
    F --> G["Render weapon"]
    G --> H["Final combined image"]
    C -. "World casters may be missing from gun shadow map" .-> F
```

This diagram summarizes the forum scenario and is not a trace from the user's HDRP project. Shadow culling, lighting settings, cache behavior and composition vary by pipeline, version and camera configuration.

![Illustrative comparison of a weapon missing an environmental shadow and a weapon receiving that shadow](images/concept_01_environment_shadows.png)

*Concept mockup.* Compare the intended lighting relationship between the environment and foreground weapon. It does not show measured output from Unity.

### 3.3 Shadow maps versus depth buffers

| Concept | Purpose | Effect on the issue |
|---|---|---|
| Shadow map | Represents light-space occlusion by shadow casters. | Determines whether a lit weapon surface receives a shadow from world geometry. |
| Camera depth buffer | Represents visible depth from the camera's viewpoint. | Can hide a weapon fragment behind a nearby wall. |
| Camera color buffer | Stores rendered color for display and subsequent processing. | The late weapon draw is composited into this buffer. |
| Camera culling mask | Filters GameObject layers included by ordinary camera rendering. | Separates ordinary world rendering from the special weapon draw. |
| Custom-pass renderer filtering | Selects renderers/queues to draw in a special pass. | Restricts the late pass to the viewmodel rather than redrawing the entire world. |

The two problems are independent. Changing a depth comparison does not fix a missing shadow map; sharing the lighting context does not automatically suppress wall occlusion.

## 4. What the URP Render Objects feature means

**Render Objects** is a URP Renderer Feature that configures an additional draw operation for a filtered group of renderers. It allows developers to choose when objects are drawn and override certain rendering states.

The assistant initially suggested opening a URP Renderer asset, given as `ForwardRenderer.asset` in the example, and adding a Render Objects feature:

| URP example setting | Value |
|---|---|
| GameObject layer | `Weapon` |
| Renderer Feature | Render Objects |
| Event | Before Rendering Post Processing |
| Layer Mask | `Weapon` |
| Depth Test | Always |

Illustrative URP flow: use the main camera to process shadows and environment; then draw the weapon in an extra pass under that camera. This may avoid the independent gun-camera shadow context described in the forum.

**Correction after the user's clarification:** do not look for the URP Renderer asset or URP Render Objects feature in HDRP. A late HDRP **Custom Pass** is the equivalent general concept, but APIs, buffers, frame settings and pipeline behavior are different. See the official [URP Render Objects reference][urp-render-objects].

## 5. Proposed HDRP rendering architecture

### 5.1 Single-camera method

The assistant recommended retaining the main camera and moving the first-person weapon draw into its render loop. The environment is rendered normally. Afterwards, a filtered HDRP Draw Renderers custom pass renders the weapon into the camera's image.

The late draw can make use of HDRP's lit forward shading and the main camera's lighting context when compatible materials and settings are used. The approach is intended to let the world cast shadows onto the weapon without requiring a second full camera render just to display it.

```mermaid
flowchart TD
    A["Main HDRP camera"] --> B["Scene culling and lighting preparation"]
    B --> C["World shadows and normal scene rendering"]
    C --> D["Camera color and world depth"]
    D --> E["BeforePostProcess custom pass"]
    W["Weapon layer renderers"] --> E
    C -. "Available lighting and shadow context" .-> E
    E --> F["Draw weapon into camera color"]
    F --> G["HDRP post-processing and final output"]
```

Simplified logical dependency diagram; not an exhaustive HDRP pass schedule. The pass draws the weapon **once in camera color**, not a second time on top of a normal weapon draw. Shadow rendering and possible depth-only passes are separate operations and may still occur when needed.

### 5.2 Initial HDRP settings from the conversation

| Setting | Initial recommendation | Role |
|---|---|---|
| Viewmodel layer | `Weapon` | Isolate first-person gun (and hands if applicable). |
| Component | Custom Pass Volume | Holds custom passes within a scene. |
| Mode | Global | The original suggestion; applies to eligible cameras rather than a local spatial region. |
| Injection Point | Before Post Process (`BeforePostProcess`) | Draw late, before post effects. |
| Added pass | Draw Renderers (`DrawRenderersCustomPass`) | Redraw selected renderers. |
| Layer Mask | `Weapon` | Filter to the first-person viewmodel. |
| Override Depth | Enabled | Required to apply the proposed depth-test change. |
| Depth Test | Always | Disregard previously written camera depth during this draw. |

The first response used a menu path such as **GameObject > Rendering > Custom Pass Volume**. Editor versions can move or rename menu items; adding the Custom Pass Volume component to a GameObject is the underlying requirement.

### 5.3 Implementation checklist for a first proof of concept

The following extends the discussion with verification guidance, **not additional confirmed project requirements**. It is based on the official HDRP 17.3 documentation, which is a reference version only; the conversation does not establish the user's installed version. Check the equivalent controls in the actual package before proceeding.

1. Make a small test scene with a world camera, opaque wall, simple player/viewmodel mesh, a shadow-casting occluder, and a real-time shadow-enabled light.
2. Create the `Weapon` GameObject layer and assign the viewmodel renderers and relevant children to it. Do not confuse it with HDRP Rendering Layers used by lights.
3. Disable the separate gun camera if present. Exclude `Weapon` from the main camera's ordinary **Culling Mask** so it is not also drawn during the normal world color pass.
4. Create an enabled Custom Pass Volume. Set it to Global and choose Before Post Process. Ensure the main camera's Frame Settings enable Custom Passes and the volume is visible to the camera's relevant mask/settings.
5. Add a Draw Renderers pass; select the `Weapon` layer and the appropriate render queue. Start with opaque meshes and original compatible HDRP lit materials.
6. Render to camera color. Enable Override Depth and choose Always for the first wall-occlusion experiment. Avoid clearing the camera color or world depth.
7. For the simplest experiment, disable Write Depth to preserve world depth, but treat the visual result as provisional: Always does not provide proper viewmodel self-depth testing.
8. Compare against a baseline and verify the Frame Debugger. Adjust the depth strategy, material settings and camera scope based on actual results.

| Additional proof-of-concept field | Suggested starting value | Reason / caveat |
|---|---|---|
| Normal main camera culling mask | Exclude `Weapon` | Prevent normal + custom color draw duplication. |
| Pass render queue | Opaque | Simple reproducible starting point; transparent surfaces may require another pass. |
| Target Color Buffer | Camera | Composite into the existing output. |
| Target Depth Buffer | Camera | Start with the existing scene depth attachment; use a different strategy if self-depth is required. |
| Clear Flags | None | Preserve the already rendered image and world depth. |
| Material override | None / original material | Preserve original HDRP lit shading and surface textures. |
| Compatible shader pass | Forward / ForwardOnly where applicable | Required because Draw Renderers shades through the forward path. |
| Override Depth / Depth Test | Enabled / Always | Test ignoring world depth. |
| Write Depth | Off initially | Avoid disturbing world depth; may cause self-overdraw. |
| Lit Shader Mode (HDRP Asset) | Both if required | Forward shaders must be available; deferred-only builds can otherwise fail to render some objects. |

References: [Create a Custom Pass GameObject][hdrp-create], [Custom pass reference][hdrp-reference], [Injection points][hdrp-injection], [DrawRenderersCustomPass API][hdrp-draw-api].

### 5.4 Architecture boundaries

The built-in Draw Renderers pass supports custom-pass culling of selected layers excluded from the ordinary camera. If it does not draw the layer, inspect the installed HDRP version, layer and queue, material pass, frustum, and custom-pass culling behavior. For an eventual scripted pass, the API provides `AggregateCullingParameters(ref ScriptableCullingParameters, HDCamera)` to add required layers to custom-pass culling.

No script is mandatory for the initial experiment, and none was produced in the conversation. A more sophisticated scripted or shader-based solution is a potential later phase.

## 6. Wall clipping and depth strategy

### 6.1 What Always changes

Normally a fragment can fail a depth comparison when the world already occupies a nearer point along the same pixel ray. A late draw using `Always` ignores the stored depth for that comparison, allowing the visible weapon fragment to overwrite the world's color.

![Illustrative side-by-side comparison of weapon wall occlusion and late foreground rendering](images/concept_02_wall_occlusion.png)

*Concept mockup.* The same close-wall scenario is intended to contrast clipping with a foreground composited viewmodel. It is not a physics collision fix and does not guarantee this exact result in HDRP.

It does **not** disable camera near-plane clipping, change world-space geometry, solve frustum culling, create weapon collision, alter hit detection, or guarantee correct internal visibility of all weapon parts.

### 6.2 Why this is not yet a production solution

`Always` bypasses depth comparisons against both world geometry and any depth already written by the weapon. Even if Write Depth is enabled, subsequent weapon fragments using Always are not rejected by that depth. A complex gun, hands, attachment or skinned mesh can therefore draw its rear geometry on top of nearer geometry based on draw/triangle order.

| Option | World depth | Weapon self-occlusion | Trade-off / status |
|---|---|---|---|
| Late draw, Always, no depth write | Preserved | Not guaranteed | Minimal proof of concept; may show internal overdraw. |
| Late draw, Always, depth write | May be overwritten | Still not guaranteed | Earlier depth values are overwritten, risking bad post effects. Not recommended as an unexamined default. |
| Separate cleared weapon-only depth target, normal depth testing and weapon color composition | Preserved if kept separate | Can be maintained | Stronger candidate if the prototype fails. Requires verifying compatible attachments/buffers and depth composition in HDRP; not implemented. |
| Weapon depth prepass / stencil or a controlled depth remapping strategy | Implementation-dependent | Can be maintained with correct algorithm | More advanced candidate; only pursue after testing. |
| Viewmodel animation / wall avoidance | Normal depth pipeline can be retained | Normal | Can move or lower viewmodel near walls, addressing appearance rather than the shadow-camera issue. Optional, not a user decision. |

Do not clear the main camera depth simply to obtain weapon-only depth unless the effects on every subsequent depth consumer are understood.

## 7. Lighting, shadows and rendering limitations

### 7.1 Expected benefits (not verified outcomes)

- The weapon can use lighting context prepared by the main HDRP camera instead of necessarily relying on an independent overlay-camera setup.
- A lit weapon may receive environmental shadows where its world position, light filtering and shadow data allow them.
- Rendering the weapon late can keep it visible over nearby world geometry without a second full camera render.
- An insertion before post-processing makes the weapon color part of the image that proceeds through post-processing.

These were framed in earlier assistant messages as advantages of the approach. They are **design expectations**, not guarantees or measured results.

### 7.2 Edge cases and potential problems

| Concern | Why it matters | Check / potential response |
|---|---|---|
| World shadows on weapon | A late lit pass does not magically guarantee every shadow/effect is available or correctly sampled. | Test shadow-enabled lights, materials, actual viewmodel position, shadow distance, filtering and HDRP settings. |
| HDRP vs URP camera stacking | HDRP does not use URP's Base/Overlay camera-stack system or its named `MainLightShadow` pass. | Treat the forum explanation as URP-specific; determine the project's actual multi-camera/compositing setup. |
| Double drawing | Leaving the layer in the camera's regular culling mask may draw the gun normally and again in a custom pass. | Exclude from normal camera; inspect color and depth events in Frame Debugger. |
| Invisible weapon | Incorrect pass layer, queue, unsupported shader pass, absent forward variants, disabled custom passes or bounds/culling. | Confirm settings, HDRP Lit Shader Mode and player-build rendering. |
| Self-occlusion artifacts | Always means there is no normal depth rejection even between weapon parts. | Test hands, attachments and complex meshes; move to an isolated depth solution if needed. |
| Near clipping plane / frustum | Geometry can still fall outside the view or intersect the near plane. | Check camera near plane and viewmodel framing; use transforms/projection choices as needed. |
| Rendering layer mismatch | GameObject layer filters camera/pass; HDRP light rendering layers are a separate filter. | Verify lights actually illuminate the viewmodel and its shadow settings. |
| Weapon casting shadows | A viewmodel excluded from normal world culling may not cast shadows as a normal world object would. | Decide whether local weapon should cast world/self shadows; consider a separately managed world model if needed. |
| Screen-space effects | A late forward draw was not part of earlier opaque depth, normals or motion-vector generation. | Inspect SSAO, SSR/SSGI, volumetric/fog consistency, contact shadows, depth of field, TAA and motion blur. Do not assume parity with the normal scene. |
| Transparent materials | Glass, emitters, transparent sights, sorting and refraction may behave differently in a late pass. | Test opaque first, then treat transparency and sorting separately. |
| Global volume on other cameras | Global can affect other eligible views, including editor or auxiliary cameras. | Restrict camera eligibility with volume-layer masks, frame settings or a scripted pass when required. |
| Performance | A full extra camera may be avoided but the additional draw, culling, buffers, post effects and shaders still cost time. | Compare CPU and GPU profiling in the same scene; no numbers were supplied. |
| Weapon FOV | One main camera normally implies one camera projection. | Separate FOV was only mentioned as a possible follow-up; custom matrices or an alternative viewmodel rendering approach would require new design/testing. |
| Physical interaction with walls | Drawing the weapon over a wall hides a rendering artifact but may show the gun through a surface in its actual world position. | Decide separately whether to implement lowering/retraction, collision or other viewmodel behavior. |

## 8. Validation and debugging plan

### 8.1 Minimal reproduction scene

Create a controlled test, not the full game:

- One main HDRP camera and, only for the baseline if already used, a gun camera.
- A static wall and a separate opaque shadow-casting object.
- A shadow-enabled real-time light (begin with a directional light; add spot/point lights if relevant).
- A clearly lit HDRP material on the weapon proxy and world objects.
- A weapon with multiple surfaces, and eventually hands and attachments.
- Two camera positions: a clear view and immediately beside the wall.

Use the Unity Frame Debugger to inspect render events, which was the diagnostic tool highlighted in the original forum quote. Compare the baseline against the late-pass implementation, including a player build. Use the Profiler / GPU profiling for costs; no performance results are currently available.

### 8.2 Acceptance tests (proposed)

| ID | Test | Desired result |
|---|---|---|
| V01 | Toggle shadow caster between blocking and not blocking light to the gun. | Weapon shading responds where lighting geometry and shadow settings predict. |
| V02 | Approach wall so normal camera depth would occlude part of viewmodel. | Viewmodel remains visible according to intended foreground rendering rule. |
| V03 | Analyze normal color pass and custom weapon pass in Frame Debugger. | Only one intended main-camera weapon color draw path; no separate weapon camera render. |
| V04 | Animate hands and weapon, rotate attachments and inspect intersecting parts. | No back surfaces incorrectly drawn over nearer parts; escalate depth solution if needed. |
| V05 | Enable post effects and compare moving vs stationary weapon. | Acceptable exposure, temporal stability, fog, reflections, depth effects and motion blur for the project's chosen settings. |
| V06 | Inspect an auxiliary camera / Scene view. | Viewmodel does not appear undesirably outside the main player camera. |
| V07 | Build a standalone player. | Weapon and lighting actually render; forward shader variants are available. |
| V08 | Profile baseline versus replacement at the same resolution and settings. | Quantify CPU/GPU effect rather than assume speedup. |
| V09 | Test different cameras/FOV values, near clipping and extreme poses. | No unacceptable clipping, distortions or visual loss. |
| V10 | Test transparent sights, emissive materials and optional third-person shadow model. | Correct behavior for selected asset types and project requirements. |

### 8.3 Troubleshooting decision tree

```mermaid
flowchart TD
    A["Enable and inspect the HDRP custom pass"] --> B{"Weapon visible?"}
    B -->|No| C["Check pass enablement, layer, queue, culling and shader variants"]
    C --> B
    B -->|Yes| D{"Drawn twice in camera color?"}
    D -->|Yes| E["Exclude weapon layer from ordinary camera rendering"]
    E --> D
    D -->|No| F{"Receives intended world shadows?"}
    F -->|No| G["Check lit material, light layers, shadow casters and positions"]
    G --> F
    F -->|Yes| H{"Wall or self-occlusion artifacts?"}
    H -->|Yes| I["Evaluate depth override and isolated weapon depth"]
    I --> H
    H -->|No| J["Test post effects, other cameras and performance"]
```

This is a suggested debugging sequence, not a claim that the tests were executed or that passing all conditions is guaranteed.

## 9. Development roadmap

| Phase | Deliverable | Status |
|---|---|---|
| 1 — Understand the forum advice | Clarify that Render Objects belongs to URP and translate its role to HDRP. | **Completed in conversation** |
| 2 — Confirm configuration | Identify actual Unity/HDRP version, camera setup, light types, viewmodel layers, materials, and frame settings. | Not started in conversation |
| 3 — Baseline/repro | Produce a small scene and Frame Debugger captures to establish actual behavior. | Not started |
| 4 — HDRP prototype | Add a filtered Global Draw Renderers pass at Before Post Process with depth override; remove separate gun camera if present. | Proposed only |
| 5 — Quality iteration | Improve self-occlusion, depth handling, transparent meshes, post-processing, auxiliary-camera scoping. | Proposed only |
| 6 — FOV and physical behavior | Decide on viewmodel-specific FOV and wall avoidance; implement only if needed. | Open |
| 7 — Validation | Execute acceptance test matrix in editor and player build; profile against baseline. | Not started |
| 8 — Integration | Adopt, revise or reject the architecture based on measured results. | Pending |

## 10. Outstanding questions

1. What exact Unity editor and HDRP package version is the project using?
2. Is the current gun rendered through a distinct camera, a render texture/composite, or normal camera rendering? Are any actual shadow or clipping failures reproduced in HDRP?
3. Must the first-person viewmodel receive all world lighting effects, or are real-time direct shadows the main requirement?
4. Does the visual model include hands, removable attachments, transparent sight glass or special shaders?
5. Does the weapon need a separate FOV, different near-plane treatment, or motion vectors for temporal effects?
6. Should first-person geometry cast visible world or self shadows, and should there be a distinct third-person model?
7. Is Always acceptable for the asset, or is a separate weapon depth solution required?
8. Which cameras besides the player camera must be excluded from a Global custom pass?
9. Is physical wall avoidance desired in addition to the visual composition workaround?
10. What GPU/CPU budget, rendering targets and supported HDRP features constrain the solution?

## 11. Technical references and provenance

The original conversation is the primary source for the proposed configuration and the user's confirmed HDRP choice. The forum reply was supplied verbatim by the user; its linked page could not be independently retrieved during preparation, so it is summarized from the supplied excerpt. The later technical qualifications and tests are explicitly proposed additions informed by official documentation, not pre-existing decisions.

- [Unity Discussions: Object rendered by overlay camera, no shadow from objects on other camera](https://discussions.unity.com/t/object-rendered-by-overlay-camera-no-shadow-from-other-objects-on-other-camera/832770/4).
- [URP Render Objects Renderer Feature][urp-render-objects] — reference for the original advice.
- [HDRP Custom Pass creation][hdrp-custom-pass] — general feature overview.
- [HDRP Create a Custom Pass GameObject][hdrp-create] — Draw Renderers, forward pass, and off-mask depth considerations.
- [HDRP Custom Pass Inspector reference][hdrp-reference] — buffers, filters and depth overrides.
- [HDRP injection points][hdrp-injection] — render targets and placement in frame.
- [HDRP volume workflow][hdrp-volume] — Global/Local modes and ordering.
- [HDRP DrawRenderersCustomPass API][hdrp-draw-api] — culling support and execution.

[urp-render-objects]: https://docs.unity.com/en-us/engine/6000.0/manual/render-pipelines/universal-render-pipeline/customizing-urp/urp-renderer-feature/renderer-feature-render-objects
[hdrp-custom-pass]: https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@17.3/manual/Custom-Pass.html
[hdrp-create]: https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@17.3/manual/custom-pass-create-gameobject.html
[hdrp-reference]: https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@17.3/manual/custom-pass-reference.html
[hdrp-injection]: https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@17.3/manual/Custom-Pass-Injection-Points.html
[hdrp-volume]: https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@17.3/manual/Custom-Pass-Volume-Workflow.html
[hdrp-draw-api]: https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@17.3/api/UnityEngine.Rendering.HighDefinition.DrawRenderersCustomPass.html

## 12. Deliverable notes

The Markdown file and image archive are separate deliverables. Extract the archive beside this Markdown file, preserving the `images/` directory, to resolve the inline relative image references. Use a Markdown viewer that supports Mermaid to view the diagrams. The images use an illustrative fictional sci-fi environment because no project-specific weapon art or visual style was supplied in this conversation; they are not final designs. No existing images were provided in this thread. No repository or Unity project was modified.

**Document validation:** All three Mermaid flowcharts passed syntax parsing against Mermaid's bundled parser (in a Node-only syntax test, with browser-dependent label sanitization bypassed in a disposable copy). Both 1536 × 1024 PNG mockups were verified as valid, and each relative image path matches exactly one byte-identical entry in the image ZIP. This checks the deliverables, not rendering correctness within Unity.


