---
name: graphics-bare-minimum
description: Check whether a 3D game meets the 13-point bare minimum for graphics (sun and soft shadows, sky light, tone mapping, AO, bounced light, fog, foliage, grass and ground, instancing, practical lights, camera, post-processing, PBR materials). Use when asked if a game has the graphics basics, why it looks flat or bad, or what visuals are missing. Not for frame-rate tuning, 2D games or full art direction.
---

# Graphics bare minimum

Check a 3D game against 13 points and report what is missing. This is a check only: do not change
the game unless the user also asks for fixes.

Written for three.js and engines built on it (Ludra, Ludrite). In another engine, check the same
13 results using that engine's own features.

## How to check

1. Find the engine, three.js version and renderer (`WebGLRenderer` or `WebGPURenderer`).
2. Search the code and scene files for each point. Follow it to where it is used: an import, an
   unused helper or a setting that is off does not count.
3. Run the game and look at real gameplay pictures: one wide view, one at normal play distance, one
   close to a surface, plus one of each different area or time of day. Use what the project already
   provides, or a headless browser. Do not open windows on the user's screen without asking.
4. Where a debug switch or a temporary local override makes it easy, compare a point off and on.
   Undo any override afterwards.
5. Score each point. If you could not run the game, say so and mark every point that needs a
   picture as "not seen", never as a pass.

## Scores

- **Pass**: in the code, active in gameplay, and visible in a picture.
- **Weak**: there, but barely visible, badly tuned or only in some areas.
- **Missing**: not there, or switched off.
- **Not seen**: found in the code but not confirmed in a picture.
- **N/A**: does not apply, with the reason. Allowed only for 6 (a clear indoor scene), 7 and 8 (no
  plants or natural ground), 9 (nothing repeated in large numbers), and 13 (a deliberate
  unlit or cel-shaded style, confirmed by the project or the user).

An indoor or night game still needs 1 and 2: judge the main light and the ambient light it uses instead.

## The 13 points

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
| 9 | Instancing and distance culling | Repeated objects are dense enough to hide bare ground and are drawn in few draw calls; far ones are dropped without popping | `InstancedMesh`, `BatchedMesh`, LOD, `renderer.info.render.calls` |
| 10 | Practical lights, emissive, fill | Visible sources such as lamps and windows glow and light what is around them; the player stays readable | `PointLight`, `SpotLight`, `emissive`, `emissiveIntensity` |
| 11 | Field of view, depth of field | The view is not stretched and the background feels close; about 50-60 degrees vertical for third person. Subtle or no depth of field | `camera.fov` (vertical), `BokehPass` |
| 12 | Post-processing polish | Edges are smooth, gradients do not band, any vignette and grain are subtle, the air has some dust or particles | `antialias`, composer target `samples`, `SMAAPass`, vignette, `FilmPass`, `dithering`, `Points` |
| 13 | PBR materials with an environment map | Main surfaces show color, fine relief and changing roughness; metal reflects its surroundings | `MeshStandardMaterial` or `MeshPhysicalMaterial` with `map`, `normalMap`, `roughnessMap`, plus `scene.environment` |

Notes on judging:

- **11**: first person often needs a wider view for comfort (about 60-75 vertical); do not fail it for that.
  Depth of field is optional.
- **12**: anti-aliasing is required. Vignette, grain and dust are taste: without them the point is at most weak,
  unless the project leaves them out on purpose.
- **13**: `MeshBasicMaterial`, `MeshLambertMaterial` and `MeshPhongMaterial` are not PBR. Flat colors on main
  surfaces are weak even on a PBR material. A normal map does not change the outline, so large relief
  should be real geometry or displacement.

## three.js traps

- An `EffectComposer` does not use the canvas `antialias`. Its default target has no MSAA, so it needs a
  render target with `samples`, or an SMAA/FXAA/TAA pass.
- With a composer, tone mapping happens in `OutputPass`. Without that pass the setting may do nothing; check
  that it is not applied twice.
- `PCFSoftShadowMap` no longer works in the WebGL renderer of 0.186.1; it falls back to `PCFShadowMap` with a warning.
- The WebGL ambient occlusion passes (`GTAOPass`, `SSAOPass`) exist in 0.186.1 but are gone in 0.188. Check
  the installed version before recommending one.
- Metal without `scene.environment` or `envMap` looks almost black.
- Color textures need `SRGBColorSpace`; normal and roughness maps must not have it.

## Result

The game **meets the bare minimum** when every point that applies passes. It is **close** when 1, 2, 3 and 13
pass and nothing is missing. Otherwise it **does not meet it**. If any point is "not seen", the result is
**unconfirmed**: say what would settle it.

Report in this order, in plain words:

1. The result and the count, for example "Does not meet the bare minimum: 8 of 12 pass, 1 N/A".
2. A table with all 13 points: score, evidence (file and line, or picture), and the fix in one short phrase.
3. The three fixes that would help most. Fix 1, 2 and 3 before the rest, then 13.
4. What could not be checked.

Points 1-12 come from Coding Quests, "How to make Godot 3D look better"
(https://codingquests.io/blog/how-to-make-godot-3d-look-better). Point 13 was added by the user.
