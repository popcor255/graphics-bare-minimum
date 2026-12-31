---
name: graphics-bare-minimum
description: Check whether a 3D game meets the 13-point bare minimum for graphics (sun and soft shadows, sky light, tone mapping, AO, bounced light, fog, foliage, grass and ground, instancing, practical lights, camera, post-processing, PBR materials) and whether it looks finished in play (consistent art, complete places, readable action, animation, UI, frame rate). Use when asked if a game has the graphics basics, why it looks flat, cheap, AI-made or unprofessional, or what visuals are missing. Not for frame-rate tuning, 2D games or creating an art direction.
---

# Graphics bare minimum

Check a 3D game in two parts and report what is missing:

- **Part 1, the 13 points**: are the basic graphics features there and working?
- **Part 2, the finished look (A-H)**: do they add up to a game that looks made by one team, in play?

The parts get separate results, because a game can have every feature and still look like a pile of
unrelated assets. This is a check only: do not change the game unless the user also asks for fixes.

Written for three.js and engines built on it (Ludra, Ludrite). In another engine, check the same
results using that engine's own features.

## How to check

1. Find the engine, three.js version and renderer (`WebGLRenderer` or `WebGPURenderer`). If the game is 2D, say
   that Part 1 does not apply, give no result for it, and offer A-H only as unofficial notes.
2. Search the code and scene files for each of the 13 points. Follow it to where it is used: an import, an
   unused helper or a setting that is off does not count.
3. Run the game and look at real gameplay pictures: one wide view, one at normal play distance, one
   close to a surface, plus one of each different area or time of day. Use what the project already
   provides, or a headless browser. Do not open windows on the user's screen without asking.
   For Part 2 also take a short run of frames or a video of the main action (moving, fighting, driving), with
   the UI on; short bursts about 0.1 s apart around the key moments are enough. Put the pictures of
   different areas next to each other.
4. Where a debug switch or a temporary local override makes it easy, compare a point off and on.
   Undo any override afterwards.
5. Score each point. If you could not run the game, or your model cannot view images, say so and mark
   every point that needs a picture as "not seen", never as a pass. Do not guess the look from code.

## Scores for the 13 points

- **Pass**: in the code, active in gameplay, and visible in a picture.
- **Weak**: there, but barely visible, badly tuned or only in some areas.
- **Missing**: not there, or switched off.
- **Not seen**: found in the code but not confirmed in a picture.
- **N/A**: does not apply, with the reason. Allowed only for 6 (a clear indoor scene), 7 (no
  trees or leafy plants), 8 (no grass or soil), 9 (nothing repeated in large numbers), and 13 (a deliberate
  unlit or cel-shaded style, confirmed by the project or the user).

An indoor or night game still needs 1 and 2: judge the main light and the ambient light it uses instead.

## Part 1: the 13 points

| # | Point | Passes when | Look for in three.js |
|---|---|---|---|
| 1 | Directional light, soft shadows | One clear main light comes from the side, giving each object a lit and a dark side; shadows have soft edges without acne or gaps | `DirectionalLight`, `castShadow`, `shadowMap.enabled`, `shadow.radius`, `shadow.camera` fitted to the scene |
| 2 | Sky and ambient light | The background is a sky, not a flat color, and it colors the shadows; shadows are not black or plain gray | `Sky`, `scene.background`, `scene.environment`, `HemisphereLight`; a lone `AmbientLight` is weak |
| 3 | Tone mapping, exposure, grading | Bright areas keep detail and dark areas stay readable | `AgXToneMapping` (ACES or Neutral also pass), `toneMappingExposure`, `OutputPass` at the end of a composer, `LUTPass` |
| 4 | Ambient occlusion | Corners and contact points darken; objects do not float; no dark halos | `GTAOPass`, `SSAOPass`, `GTAONode`, baked AO |
| 5 | Bounced light (GI) | Surfaces near a colored or sunlit surface pick up its light | Light probes (`LightProbeGridWebGL`), light maps, `SSGI`; a tuned `HemisphereLight.groundColor` is weak |
| 6 | Fog | Distance looks lighter or hazier and gives depth, but the playable path stays clear | `Fog`, `FogExp2`, height or volumetric fog shader. Distance fog alone passes |
| 7 | Foliage shading | A tree reads as one rounded shape, leaves are not spotty, and it sways | Normals pointing out from the canopy centre, wind in the vertex shader, light through leaves |
| 8 | Grass wind and ground blending | Grass bends from a fixed root; ground layers blend without hard cut-out borders or obvious tiling | Vertex displacement with a root mask, blend masks or vertex colors |
| 9 | Instancing and distance culling | Repeated objects are dense enough to hide bare ground and are drawn in few draw calls; far ones are dropped without popping | `InstancedMesh`, `BatchedMesh`, LOD, draw calls per frame (see the traps for `renderer.info`) |
| 10 | Practical lights, emissive, fill | Visible sources such as lamps and windows glow and light what is around them; the player stays readable | `PointLight`, `SpotLight`, `emissive`, `emissiveIntensity` |
| 11 | Field of view, depth of field | The view is not stretched and the background feels close; about 50-60 degrees vertical for third person. Subtle or no depth of field | `camera.fov` (vertical), `BokehPass` |
| 12 | Post-processing polish | Edges are smooth, gradients do not band, any vignette and grain are subtle, the air has some dust or particles | `antialias`, composer target `samples`, `SMAAPass`, vignette, `FilmPass`, `dithering`, `Points` |
| 13 | PBR materials with an environment map | Main surfaces show color, fine relief and changing roughness; metal reflects its surroundings | `MeshStandardMaterial` or `MeshPhysicalMaterial` with `map`, `normalMap`, `roughnessMap`, plus `scene.environment` |

Notes on judging:

- **11**: first person often needs a wider view for comfort (about 60-75 vertical); do not fail it for that.
  Depth of field is optional.
- **12**: anti-aliasing is required: with none, the point is missing. Vignette, grain and dust are taste:
  without them the point is at most weak, unless the project leaves them out on purpose.
- **13**: `MeshBasicMaterial`, `MeshLambertMaterial` and `MeshPhongMaterial` are not PBR. Flat colors on main
  surfaces are weak even on a PBR material, unless the project or the user confirms a flat-color low-poly style: then
  judge only roughness, metal and reflections. A normal map does not change the outline, so large relief
  should be real geometry or displacement.

## Part 2: the finished look

Judge these from the pictures and frames of real play, not from the code. The last column says where to look for
the cause.

| | Point | Passes when | Common failures and where to look |
|---|---|---|---|
| A | One art style | Characters, props, buildings and effects share one level of realism, color palette and edge style | Asset packs mixed without rework; realistic models beside flat low-poly ones; one model far more saturated than the rest |
| B | Matching size and detail | Doors, steps, props and characters fit each other in size; nearby surfaces have similar texture sharpness | Import scale, texture size against surface size, stretched UVs on scaled boxes |
| C | Places look finished | Each area has a clear purpose and something to look at; objects sit in the ground; walls and floors have trim, wear or props where they need them | Large empty ground, bare boxes, default or placeholder materials, floating or half-sunk objects, flickering overlapping faces |
| D | No visible repeats or edges | Repeated objects differ in turn, size or tint; the edge of the world is hidden | Same rotation on every instance, tiled ground seen from the play camera, map border or missing sky at the horizon |
| E | Action is readable | The player, threats and goals stand out from the background at play distance, in the brightest and darkest areas; the camera does not go through walls or lose the player | Same brightness for player and ground, effects or bloom covering the action, no camera collision |
| F | Movement and feedback | Characters are animated and blend between moves; feet do not slide; hits, pickups and other key actions have a visible response | Bind pose, one clip for everything, animation speed not tied to movement speed, state changes with no effect |
| G | Screen UI | Text is readable over every background, fits the screen, and has one style that suits the game | Default browser fonts and buttons, debug text or panels left on, overlap at other window sizes |
| H | Frame rate | The busiest real view holds the target with all the graphics on, without regular stutter | Time per frame, draw calls, pixel ratio, shadow map size, number of full-screen passes |

Score A-H like this:

- **Pass**: true in every picture you took.
- **Weak**: there are exceptions you can name, or a mild flaw that is there all the time.
- **Missing**: a flaw a player would notice right away shows in most pictures, or it gets in the way of playing.
- **Not seen**: not shown in any picture or frame, or for H not measured on real hardware.
- **N/A**: only for F when nothing in the game moves or reacts, and G when the game has no UI on purpose.

Rules for judging:

- Every score needs a named object or place and a picture. "Looks cohesive" or "feels cheap" is not
  evidence; "the crates are photo-real, the trees beside them are flat-shaded" is.
- A simple style is not a fault. Low-poly, cel-shaded or retro games pass when they hold to that style.
- Report what a player would notice, not personal taste. If the project has an art guide or reference
  pictures, judge against those; art that breaks the guide counts under A.
- Count each fault once within a part, under the point where it does the most harm. A Part 1 cause may also show
  as a Part 2 fault (black shadows that hide the player): score both, and list it as one fix.
- **H**: use the project's own target. If it has none, use 60 frames per second on a computer and 30 on a phone,
  and say you assumed it. Give the device, screen size and number measured. Do not tune it here; name the likely cause.

## three.js traps

- An `EffectComposer` does not use the canvas `antialias`. Its default target has no MSAA, so it needs a
  render target with `samples`, or an SMAA/FXAA/TAA pass.
- With a composer, tone mapping happens in `OutputPass`. Without that pass the setting may do nothing; check
  that it is not applied twice.
- `PCFSoftShadowMap` no longer works in the WebGL renderer of 0.186.1; it falls back to `PCFShadowMap` with a warning.
- The WebGL ambient occlusion passes (`GTAOPass`, `SSAOPass`) exist in 0.186.1 but are gone in 0.188. Check
  the installed version before recommending one.
- `renderer.info` resets on every `render()` call. With a composer it shows only the last full-screen pass, so set
  `renderer.info.autoReset = false` and call `renderer.info.reset()` once per frame before reading it.
- With `WebGPURenderer`, read `renderer.info.render.drawCalls`. There, `render.calls` counts passes since the app started.
- A headless browser often draws on the CPU (SwiftShader or llvmpipe). Its pictures are fine, its frame rate is
  not: read the renderer name before trusting a number for H. Before failing G for a font, check that it had loaded.
- Metal without `scene.environment` or `envMap` looks almost black.
- Color textures need `SRGBColorSpace`; normal and roughness maps must not have it.

## Result

Give two results. Never average them or let one hide the other.

**Part 1**: the game **meets the bare minimum** when every point that applies passes. It is **close** when 1, 2, 3
and 13 pass and nothing is missing. Otherwise it **does not meet it**.

**Part 2**: the game **looks finished** when every point that applies passes. It is **nearly there** when none is
missing and at most three are weak. Otherwise it **does not look finished yet**.

If a "not seen" point could still change a part's result, that part is **unconfirmed**: say what would settle it.
If the points you did see already decide it, give that result and list the unseen point under "not checked".

Report in this order, in plain words:

1. Both results with counts, for example "Meets the bare minimum: 12 of 12 pass, 1 N/A. Does not look finished
   yet: 4 of 8 pass, 2 missing (A, C)".
2. A table with all 13 points: score, evidence (file and line, or picture), and the fix in one short phrase.
3. The same table for A-H.
4. The three fixes that would help most, from both parts. Missing comes before weak. Within each, points 1, 2 and 3
   come first, then A-H, then 13, then the rest. If H is not a pass, say which suggested fixes would cost more frame time.
5. What could not be checked.

Points 1-12 come from Coding Quests, "How to make Godot 3D look better"
(https://codingquests.io/blog/how-to-make-godot-3d-look-better). Point 13 and Part 2 were added by the user.
