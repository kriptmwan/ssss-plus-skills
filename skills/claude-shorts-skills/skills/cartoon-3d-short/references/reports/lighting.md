# Lighting: reference vs ours

Private study. Numbers come from 67 reference study frames (20 videos, 720x1280, captions masked), 539 frames
every 2 s for the grade stats, and 36 of our stills (540x960, scaled to 720-wide equivalents where pixel widths
are quoted). Scripts, CSVs and crops are in `references/lighting/`. No stills were rendered
and nothing under `your Remotion project` was edited for the study. "Ours" below is the measured pre-recipe
baseline. Recipe values are starting points from a numerical model of our render path (`scripts/model.py`);
the calibration loop below tunes them on the first real render. Full measurement tables are in
`lighting-measurements.md` and the full implementation code in `lighting-recipe.md` (see Detail Files).

## The gap

| What | Reference (measured) | Ours (measured baseline) |
|---|---|---|
| Day shadow, shade/lit same surface | Y **0.49-0.52** on wood (0.37-0.65 overall); R .54-.56, G .46-.50, B .47-.50; slightly redder, **more** saturated (sat +.02-.13) | Y **0.25-0.38**; deck B ratio .11-.18 (muddy orange); paving grey (sat .17 → .07, hue 40° → 176°). ~2x too dark, colour lost |
| Sunset shadow, shade/lit | Y **0.15-0.27**; R .08-.15, G .16-.30, **B 1.35-3.04**: violet-blue on orange (#db9044 → #5b5173). Impossible with additive light — a stylised shadow colour | Golden ground V .30-.47, sat .74-.95 dark olive/brown everywhere, no light/shadow pattern; model shade/lit ≈ (.55, .64, .81). No golden shadows |
| Key vs camera | Day: 6/20 side-back from screen right (az ~50-70°), 7 frontal-soft (facades), 2 top. Sunset: **10/15 backlit** (az 0-40°, el ~3-15°), long shadows toward camera | 29/41 camera keys front-lit (116-163°), 9 side, 3 back; all 6 golden keys 114-156°, **no backlight** |
| In-focus shadow edges (10-90%, px @720) | 3-12 (d03 sun patch 7-12, blobs 3-12); foreground 16-124 soft only from **DOF** | 3-10. Same range — softness is DOF (depth.md), not lighting |
| Contact / AO | No SSAO-like darkening; ink line + cast/blob; small props a short ramp (bowl 25% darker, gone in 8 px) | None. Add only blobs under characters |
| Character ground shadow | Day: soft **blob** offset away from sun, Y .52-.74, edge 3-12 px. Sunset: long soft figure shadows | Hard full card silhouettes (rifles, legs) in every light |
| Heads | V **.97** (.86-1.0) every light; sat .03 day → .23 sunset → .21 night; side gradient \|lr\| **.14** (.05-.36) toward key; top brighter (tb −.11); rim 1.03 (none) | V .82 (.65-.92); shade grey #ae9786 (V .68); golden #bd7c48/#a46d41 (sat .61-.62, V .64-.74); gradient .008 (flat) |
| Sky (day top) | #238bf4/#0a6beb/#377ff1/#5ca3e0 (sat .59-.96) over pale horizon #b5d9fb-#f1e3d4 | #8bb5e6 top, #9abfe9 low (sat .34-.40, no gradient). Fix in depth.md 6.5 |
| Grade (day) | L* p2 15.5, p98 95.3, vivid .28, dark hue 39° C 12 (warm darks) | L* p2 1.2, p98 79.6, vivid .05, dark C 4 (grey darks) |
| Specular | Metal only: copper pot (d01), cannon (d12), armour (d15), iron ball (d20) | None (all Lambert) |

## Rules from the reference

Az is from the view axis: 0° = sun straight ahead (backlight), 90° = side, 180° = behind camera; estimates ±15°,
read from cast-shadow direction/length and lit/dark sides. Per-frame estimates are in the measurements file.

**Key direction.** Day is side-back from screen right or frontal-soft for facades; sunset is backlit with long
shadows toward the camera. Our baseline `LIGHTS.day.sun` (−0.45, 0.8, −0.4), el 53°, put 29/41 keys front
(>115°, shots 1-3, 5-8, 10, 14, 15), 9 side (87-115°), 3 back (<60°, shot 4 only), golden shots 11-13 at
114-156°; sun on screen right in 38/41 keys (exceptions: the three golden keys of shots 11-12).

**Shadow colour** (shade/lit per channel, linear; full pair table in measurements).
- Day: about **0.5 × lit**, keeping the surface's own hue with a little more saturation — warm on wood, green
  on grass, bluish only on grey metal.
- Sunset: a **violet-blue replacement colour**, blue up to 3x the lit blue.
- Interiors: light patches are colour replacements too (yellow patch on a green wall, M04 B ×4.85).
- These ratios need a shader mixing a lit colour and a shadow colour; light intensities alone cannot make them.
- Why ours failed: shade was hemisphere + fill only, physically (0.28, 0.36, 0.50) of lit; the PBR-Neutral toe
  subtracts `x − 6.25x²` from every channel whose minimum is below 0.08, crushing warm shadows' small blue
  channel (deck B .11-.18) and greying stone; at golden the 14.5° sun adds little to horizontal ground, so the
  ground sat at shade level everywhere.

**Edges, contact, blobs.** In-focus reference shadows are crisp, 0.4-1.7% of frame width — our range too.
The very soft ones all sit in DOF-blurred foreground, so keep a crisp shadow map; softness comes from
depth.md's lens blur, not a big light. No screen-space-AO look: contact is ink line plus cast/blob shadows;
only small props get a short 8-11 px ramp, and that is their cast shadow. Do not add SSAO. Character shadows:
day soft elliptical blob offset away from the sun (Y .52-.74, edge 3-12 px), sunset long soft figure
silhouettes (DOF-softened), interiors often no shadow at all (i14 forge, d17 grating).

**Characters (flat cards).** Reference heads never drop below V .86, take the scene light colour as a tint,
have a soft side gradient toward the key (~14% across the head) and a slightly brighter top, receive shadows
and light patterns (window stripe across the face, i08) but dim only a little, and have no rim line.
characters.md adds a soft shadow-side crescent (0.88-0.89x, lavender ×(0.92, 0.90, 0.96)) and a stronger
torso gradient (1.0 → 0.55-0.66). Measured head colours (white albedo, so they read as the light): day
#f8f1ef/#f7f1f0, sunset #fddeb6/#fde7d0, warm lamp #fcdfbd/#fbdeb5, moonlight #b1ace7/#edd9f7, window
#d9b5e7. Ours were flat (emissive 0.36 pasted-on look), grey in shade, over-orange and dark at golden.

**Glow, specular, rim, haze, grade.** Our film needs only the golden sun: glow r50 ≈ 13-26% of frame width
at the frame edge (bloom settings depth.md 6.4; per-source glow table in measurements). Specular is one soft
broad highlight on metal only — none on wood, ground or characters. No rim on heads (1.02-1.04 both sides);
sunset backlight shows as bloom and haze around silhouettes, not rim lines. Haze: day distance blue (hills
#94cefe, cliffs lavender #a7a3af), sunset pink/peach (castle #db9594, palace #d1a57c), night fog violet
#877aea; exact sky/fog in depth.md 2.2/6.5, and in-frame sky samples agree (`sky.txt`). Two-tone shadow
colours fix the grade's dark-band hue/chroma (warm by day, violet at sunset); exposure and highlights belong
to the grade report. Full grade table in measurements.

## Recipe (three 0.175, postprocessing 6.37.2)

- Every world material (Lambert from `lam()`/`toLambert()`) gets stylised **two-tone** shading:
  `albedo × mix(shadeCol, litCol, sunTerm)`, where `sunTerm` = real shadow-map visibility × a soft N·L
  terminator and the shadow colour is chosen per preset from the measured ratios. Visibility is captured
  inside three's own light loop, so nothing is computed twice.
- Character cards get their own light-colour tint with a bright floor and side gradient. No emissive.
- The sun is placed **relative to each shot's camera** and frozen for the whole shot.
- Full code (`lights.ts`, new `src/videos/bridge/shade.ts`, `build.ts`/`world.ts`/`cast.ts` wiring) is in
  `lighting-recipe.md`. Sky/fog fields below are depth.md's values, so both recipes merge into one table.
  `lit`/`shade`/`lift` are linear RGB multipliers and may exceed 1.

| Preset | Values |
|---|---|
| day | az 75, el 48; lit [1.54,1.47,1.35], shade [0.80,0.71,0.83], lift [0,0,0], lambert 0.35, sideK 0.82, term 0.2; charTint [1.0,0.94,0.92], charShade 0.86, charGrad 0.07, bodyGrad 0.2, sideTint [0.92,0.90,0.96]; blob [0.62,0.58,0.58], actorShadow false; top #4284d3, hor #c9cdee, skyCurve [0,0.5,0.6], fog #b0c0e8 25-420, sunDisc #000000; sunCol #fff3e0 sunI 2.3, sky #dcecff, ground #b49a78, hemiI 0.9; bias −0.00025, normalBias 0.015 |
| golden | az 15, el 9; lit [1.42,0.79,0.48], shade [0.176,0.206,0.72], lift [0.035,0.03,0.075], lambert 0.35, sideK 0.82, term 0.07; charTint [1.0,0.78,0.56], charShade 0.88, charGrad 0.1, bodyGrad 0.25, sideTint [0.85,0.80,0.95]; blob [0.75,0.74,0.9], actorShadow true; top #443876, hor #ffd08a, skyCurve [0.05,0.6,1.0], fog #f4c68c 20-360, sunDisc #ffd9a0; sunCol #ffab5e sunI 5.5, sky #b9a4e0, ground #7a5a6a, hemiI 0.5; bias −0.0006, normalBias 0.03 |

Predicted (model, Neutral tone map included; up-facing ground, brick is camera-facing wall in shade):
wood day #db9349/#a76832 Y .50 (ref #c08e5d/#936240), golden #bd6010/#45232e Y .14; sand day
#f2d291/#c7a57b Y .60, golden **#dc9244/#565072** Y .25 (ref #db9044/#5b5173); stone day #efdfbf/#bfaba3
Y .57, golden #d49864/#515598 Y .28; grass day #82c44f/#5d8f37 Y .50 (ref #6ca937/#518c27), golden
#708213/#14483a Y .26; brick shade day #973114, golden #450620 + lift → plum.

Preset notes:
- Allow per-shot `sunAz?`/`sunEl?` in `SHOTS` (story.ts) when a facade must be front-lit (e.g. shot 2 town
  wide, az 120).
- Golden az 15/el 9 puts the sun just outside the right frame edge for every golden camera; its halo enters
  the frame and 2 m cards cast ~13 m shadows toward the camera, as in s01-s04.
- `charTint` is measured for **white** heads, as the reference uses. If our heads keep peach skin #f7d6b6,
  use golden [1.0,0.88,0.76] and day [1.0,0.97,0.96] so head saturation stays ≤ .37 instead of .46.
- Card shader with skin #f7d6b6 (model): day lit head #ecc6a4 (V .93), in shadow #e2bb9c (V .89) vs baseline
  #ae9786 (V .68); head ~−14% at the far edge (matches the .14 median), torso ~−20 to −25%, near
  characters.md's 0.55-0.66 far edge with `bodyGrad` .2-.25. The 0.55-0.62 v head split and 0.72 head centre
  assume the 600x1000 card, head in the top third — adjust if characters.md changes proportions.

Implementation checklist (code in `lighting-recipe.md`):
- `build.ts`: wrap every world material in `twoTone()` via `lam()`/`toLambert()`, including the water
  material so the bridge shadow on the river takes the shade colour. Metal only gets Phong highlights:
  iron `#2c2f36` specular `#8a8a8a` shininess 60, steel `#9aa3b3` specular `#b0b0b0` shininess 45; specular
  is shadow-masked because sun colour is multiplied by `sunVis`.
- `world.ts`: camera-relative sun frozen at the shot's first frame; fill intensity 0 (unused by two-tone);
  push preset values into the `TONE`/`CHAR` uniforms and blob ratio; delete `a.mat.emissive.set(tint)`;
  `a.mesh.castShadow = L.actorShadow`; one blob per standing card (skip `crowd: "water"` and swing riders).
  Blobs are one instanced multiply-decal drawn after ground (renderOrder 0.5) and before cards (renderOrder 1):
  ellipse 0.7 × 1.1 m offset 0.25 m away from the sun, multiply `L.blob` (day Y ≈ .59, reference .52-.74),
  soft rim the outer 28% of radius ≈ 0.1 m (~10-14 px @720 medium shot, reference 3-12).
- Day cards do not cast (az 75 is 15° off the card plane — a thin sliver; reference shows blobs); golden cards
  cast long silhouettes plus a light contact blob. This refines characters.md's "keep the cast shadow + blob".
- `cast.ts`: `cardShade()` Lambert, alphaTest 0.5, DoubleSide, alphaToCoverage, receiveShadow (dims only to
  0.86-0.88), renderOrder 1, no emissiveMap. `customDepthMaterial` (RGBADepthPacking, alphaTest 0.5) stays;
  it also works with VSM.
- Shadow map: keep PCFSoftShadowMap, mapSize 4096, frustum `Rr = clamp(dist·1.15 + 7, 12, 95)` (texel
  2Rr/4096, 6 mm close-up to 4.6 cm wide; in-focus edges 3-10 px, reference 3-12). No PCSS or big blur radii.
  Bias day −0.00025, normalBias 0.015·Rr/12; golden −0.0006, 0.03·Rr/12 against grazing-ground acne — with
  two-tone colours acne shows as violet speckles, check the swing shot first. Golden shadow reach: keep
  Rr ≥ 14, use `Math.max(Rr, 16)` for golden. Only if edges still look too crisp after DOF: variance shadows,
  radius 3, blurSamples 12 (costs a blur pass; light bleed is fine at these ratios).
- **Do not add SSAOEffect**: the reference has no AO, and in postprocessing 6.37 it needs a NormalPass (a
  second full render that ignores alpha-tested cards) and would add grime. Contact comes from blobs, the ink
  line, and two-tone cast shadows. Optional interior SSAO parameters are in the recipe file.

## Calibration (first render after implementing)

Render the same test stills (b_100, b_1810, b_1900, c_1450, b_1500, b_1680, c_1745), then in
`references/lighting` run `python scripts/run_auto.py` (Q01/Q02), `python scripts/run_pairs.py` (P01/P02) —
boxes are pixel coordinates, re-pick them if framing moved — plus `python scripts/heads_ours.py` and
`python scripts/grade.py`. Targets:

| Measure | Target |
|---|---|
| Day deck/paving shade/lit Y | **.45-.55**; per-channel R ≥ G ≈ B; sat not lower than lit |
| Golden ground lit | V ≥ .75, hue 25-35° |
| Golden shade | B ratio ≥ 1.3 (aim 2-3), hue 240-260° |
| Heads | V ≥ .86 everywhere, \|grad_lr\| .10-.17, grad_tb −.05 to −.13 |
| Day dark-band chroma | C ≥ 10, hue 20-60° |
| Sunset split_b | ≥ +15 |

If a shade ratio misses, scale that channel of `shade` by target/measured and repeat; the Neutral toe makes
it slightly non-linear, so 2 rounds are usually enough.

## Top 5 changes by visual impact

1. **Two-tone shadow colours** (`shade.ts` + `twoTone()` + LIGHTS lit/shade): day shadows grey-muddy
   Y .25-.38 → warm Y .50 with saturation kept; golden shadows violet-blue (B ≈ 3x lit).
2. **Golden as backlight** (camera-relative az 15°/el 9° + depth.md sunset sky and sun disc): long shadows
   toward camera, lit ground V ≥ .75, violet shade, sun glow at frame edge; shots 11-13 stop being dim
   orange day.
3. **Card shading** (`cardShade()`: no emissive, per-scene tint, bright floor .86, gradient toward sun head
   ~14%/torso ~20-25%, lavender far side): heads stop going grey (V .68 → .89) or orange-dark (sat .62 → ~.3).
4. **Day key from the side, frozen per shot** (az 75/el 48): shadows run across the frame, facades get lit and
   shade sides, instead of flat front light in 29/41 keys. Sky/fog (depth.md 6.5) ranks next to this.
5. **Character ground shadows** (offset soft multiply blobs Y ~.6; casting off by day, on at golden):
   replaces hard rifle-and-leg silhouettes. Metal highlights are small by comparison.

## Detail Files

- `~/workspace/custom-skills/claude-shorts-skills/skills/cartoon-3d-short/references/reports/lighting-measurements.md`
  — method, per-frame key-direction table, same-surface shadow pairs, penumbra/contact tables, head and glow
  tables, full grade table, comparison crops, and study script/data file lists. Open with `muse.read` when a
  number here needs its source rows or the measurements are re-run.
- `~/workspace/custom-skills/claude-shorts-skills/skills/cartoon-3d-short/references/reports/lighting-recipe.md`
  — full `lights.ts` replacement, `shade.ts` two-tone/card shader code, and `build.ts`/`world.ts`/`cast.ts`
  wiring, shadow-map settings and optional SSAO parameters. Open with `muse.read` when implementing or
  debugging the recipe.
