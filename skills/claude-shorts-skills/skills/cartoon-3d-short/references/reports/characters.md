# Characters: how the reference builds its 2D cast vs. our bridge cast

Private study. Reference frames, crops and side-by-sides stay inside `references/characters/`. Only general construction rules were taken from the reference; none of its characters (chef, cowboy, potato-heads and so on) is copied. "Ours" below is the pre-fix baseline measured from `toon.ts` (read only) and stills already in `your Remotion project/out/bridge/test/`; no Remotion files were edited and no new stills were rendered for the study.

Coverage: 96 frames from all 20 reference videos; 38 head-contour fits from 19 videos (23 front and 8 three-quarter views usable after removing bad fits); 15 full-body crops from 9 videos; 3 of our stills measured (riflemen, officer, crowd).

## Diagnosis

The bodies are the main problem; the head diagnosis needs correcting. Reference heads are *rounder* than ours — slightly wider than tall (H/W 0.93) against our tall ellipses (H/W 1.17). What makes theirs look hand-drawn is that the shape is not a perfect ellipse: a slightly pointed crown, a fuller jaw narrowing toward the chin, about 10% left/right asymmetry, a few degrees of tilt, a plum outline about 3× thicker on the bottom/shadow side than at the top, eyes and mouth shifted toward the side the character faces, and no blush and no catchlights.

Reference adults are about 3.5 head-heights (HH) tall: a bean-shaped torso on long legs drawn as single thin ink strokes, with ink-dot hands. Our baseline adults are 2.7 HH — kid proportions, legs at 61% and torso at 75% of the reference lengths — with limbs about 5× too thick, skin-coloured ball hands and big oval boots. That reads as "chibi sticker".

Ranked fixes, by visual impact:

1. **Body build and limbs.** Adults to 3.5 HH (head 1 : torso 1.1 : legs 1.4), kid to 2.85 HH. Legs become single 0.058 W strokes, arms 0.052 W, hands ink dots of radius 0.055 W, feet short 0.16 W strokes, replacing 0.25–0.28 W tubes, skin ball hands and boot ovals. Torso becomes a bean (round bottom, wider low), not a rounded box. Biggest silhouette change.
2. **Head contour.** Superellipse bean: H/W 0.94, egg −0.12, crown n 1.75 / jaw n 2.3, 8% bulge to the facing side, tilt ±4°, per-character seed variation and 0.8% soft noise, instead of the symmetric 1.17 ellipse. The fix is *not* "less round"; it is taper plus asymmetry plus tilt.
3. **Thick-thin plum outline.** `INK #241726`, w0 = 5% W, thickness `1 + 0.45·cos(θ − θthick)`, thick side away from the light and toward the ground. Inner details at 0.4–0.9×. Lift on-screen ink from #0a0014 (crushed to black) toward #2a1b28.
4. **Face library.** Eyes 0.26 W apart on the centre line (baseline 0.38, 45% too far apart); lidded deadpan default instead of a cute dot; shock eyes 0.22 W and almost touching. No blush (baseline: 11 of 14 expressions; reference 0 of ~40 faces), no catchlights (reference 0 of ~40). Thicker tapered brows at −0.20 W; small mouths at +0.20 W. Features slide 0.07–0.08 W toward the facing side.
5. **Value and shading.** Faces must render light: luma ≥0.85 against baseline 0.62–0.81 and reference median 0.93 (`cast.ts` emissive/material; coordinate with the lighting/grade reports). Soft crescent on heads (×0.88–0.89, lavender or warm tint, not a hard cel edge), broad gradient on torsos (→ ×0.55–0.66) with an optional rim on the shadow edge. Grain off, or ≤2% (none measurable in the reference).

Full measurement tables, per-figure body rows, outline octants and the evidence file list are in the detail files below.

## Drawing spec for our cast (600×1000 design units, soles at y=975)

`W = 2a` is the head's path width; `HH = 2b`; `u` = 1% of W (≈2.36 units for adults).

### Builds

| build | used for | head a / b (W × HH) | chin→torso bottom | legs (torso bottom→sole) | total | torso width |
|---|---|---|---|---|---|---|
| **adult** | riflemen, parent, townsfolk | 118 / 111 (236 × 222) | 1.10 HH = 244 | 1.40 HH = 311 | **3.5 HH**; crown at y≈198 | 0.80 W = 189 |
| **stout** | officer | 118 / 111 | 1.15 HH = 255 | 1.32 HH = 293 | 3.47 HH | 0.92 W = 217, rounder belly |
| **kid** | kid | 112 / 108 (224 × 216) | 0.85 HH = 184 | 1.00 HH = 216 | **2.85 HH**; crown at y≈359 | 0.72 W = 161 |

Kid heads are almost adult-sized; only the body is shorter, as in the reference (kids 2.7–3.0 HH). The baseline `head: 1.15` should become a `build` flag. Reference adult medians: total 3.5 HH (3.3–3.7), chin→torso bottom 1.1 HH, torso bottom→sole 1.4 HH, torso width 0.80 W; baseline ours 2.7 / 0.83 / 0.86 / 0.77.

### Head contour (`blobPts` / `headBlob`)

Measured front medians (n=23): H/W 0.93, egg −0.125, n_top 1.70, n_bot 2.26, asym +0.10, tilt −1° per character, contour wobble RMS 1.0% W — smooth curves; only shape variety is needed. The silhouette bulges on the side the face is turned to (jaw/cheek), and the eyes and mouth shift to that same side (mean eye-pair shift +0.08 W, range +0.03 to +0.13; baseline 0).

Base values, plus per-character variation from a seed (`who.i`):

| param | front base | per-character spread | side view | 3/4 view |
|---|---|---|---|---|
| b/a | 0.94 | ±0.04 | 0.94 | 1.02 |
| egg | −0.12 | ±0.03 | −0.10 | 0 |
| nTop | 1.75 | ±0.15 | 1.8 | 2.2 |
| nBot | 2.30 | ±0.15 | 2.3 | 1.9 |
| asym | +0.08 × facing (random sign when facing = 0) | 0.06–0.10 | **+0.12** (jaw toward the front) | +0.08 |
| rot | ±4° random | — | +3° | ±12° toward the facing side |
| noise | 0.8% radius, harmonics 2–4, seeded phases | — | same | same |

### Line weights

Reference outline: median 5.0% W (reliable 10; 5.9% all 23), thick/thin ratio 2.9–3.5, thickest point clustering at 50–90° (median 64°, bottom-right; it moves to the left-bottom when light comes from the right), ink core #201628…#2f1d28 dark plum (warm #5d2c19…#6e3e30 under orange light). Inner detail lines ≈0.6–0.9× the outline; clothing seams/pockets ≈0.4×.

| line | width | rule |
|---|---|---|
| head and torso outline | **w0 = 5u ≈ 11.8** | `w(θ) = w0·(1 + 0.45·cos(θ − θthick))`, thin 6.5 and thick 17.1. `θthick = atan2(−sin(light) + 0.8, −cos(light))`, 65° for upper-left light (matches measured 64°) |
| hats and props | 0.85 × w0 | uniform, round joins |
| legs | 5.8u ≈ 13.7, `mix(pants, INK, 0.55)` | no tube or rim; slight bow. Reference: one ink stroke 0.05–0.08 W, no knees, A-stance (feet ≈0.45 W apart, hips ≈0.3 W) |
| feet | 7.5u ≈ 17.7 thick, 16u ≈ 38 long | outward in front view, forward in side view |
| arms | 5.2u ≈ 12.3, `mix(jacket, INK, 0.5)` | back arm before the torso, front arm after |
| hands | ink dot r = 5.5u ≈ 13 | filled ink dots 0.08–0.15 W, no fingers; props held by the dot |
| brows | tapered 5u inner → 2.5u outer, 17u long | |
| eye lid / dash / arcs | 3.8u | |
| mouth line | 4u | |
| clothing internal lines | 1.5–1.8u | belt rims, pockets |

Minimum width: at texture tier k=0.4, keep every line ≥ 1.5 / k design units (≈4) so lines survive mip-mapping.

### Colours

| role | hex | note |
|---|---|---|
| INK | **#241726** | replaces #221f2e; reference core #201628–#2f1d28 |
| skins | **#ffe2c2, #f5c9a0, #ecd0b6, #c99067** | brighter/cleaner; must land at luma ≥0.85 on screen (reference fills: white #fef9f6, cream/skin #ffe0b4, #f6b988, #e9c8ae) |
| skin shadow | `mul(skin, [0.96, 0.86, 0.84])`, e.g. #ffe2c2 → #f5c2a3 | soft crescent only |
| optional pale "townsfolk white" head | #fbf8f4 / shadow `mul(…, [0.92, 0.90, 0.96])` = #e7dfea | lavender |
| rifle-green coatee | **#357650** | lifted from #2f6a43; shadow `mul(…, SH_CLOTH)` = #234e3b |
| cross belts | **#f1efe6**, rim INK 1.8u | white belts as briefed |
| buttons | rifleman #d9dde0 (pewter); officer #e8c45a (brass) | |
| trousers / leg strokes | #3d4440 → stroke #2f2b32 | |
| boots / feet | INK | kid: #f4f1ea with ink rim |
| shako | body **#3a3d47**, shadow #24262d, peak #16171b, badge #c9ccd2, tuft #2b7a4b; officer band #e8c45a | lighter than black so the plum outline reads |
| officer sash / moustache | #c0353a / #4a3020 | |
| kid | jacket #f08a2c, pants #3b5b9a, cap #e2453c (brim ×0.8) | |
| parent | coat #7b5ac9, hair #5a3b2a, shoes #5a3b2a | |
| mouth / tongue / sclera / sweat | #5a1e28 / #e86e78 / #ffffff / #9fd4ff | keep (reference mouth interior #54212a / #5c222b) |
| CHEEK #f3aa98 | **drop** | no blush in the reference |

### Face layout

- Eyes at x = cx + 7u·facing ± 13u (shock: ±12u), y = cy. Reference eye spacing 0.26 W, eye height y 0.00 from head centre.
- Brows at y = cy − 20u (reference 0.17–0.18 long × 0.045–0.055 thick, tapered, often one brow higher); under a brimmed hat brows drop to −17u and the face is drawn after the hat.
- Mouth at x = cx + 8u·facing, y = cy + 20u (reference y +0.19). Neutral mouth is a short dash 0.09–0.14 W, often tilted (smirk); grin/open 0.22–0.42 W with a white teeth box and ink dividers; O-mouth 0.19–0.21 × 0.24–0.29.
- Default eye is a **lidded half-disc** (lid line 0.18 wide, dark half-disc 0.18×0.10–0.12 below) for a deadpan look; also flat dashes and vertical-oval dot eyes. Shock eyes are white sclera circles 0.21–0.24 diameter, almost touching, small pupils ≈0.06.
- No nose or ears in front view; 3/4 view gets a small nose tick on the facing side and hair wrapping the back. Remove the baseline skin-coloured bump nose in side view.
- Across all expressions: no blush, no catchlights. Optional quirk: facing-side brow 2u higher (skeptical).
- The 14-expression table (neutral, stern, grin, laugh, whistle, nervous, shock, relief, relief_open, dazed, pained, smile, smile_closed, lick) is in `characters-cast-spec.md`.

### Body construction, front view

Draw order: (1) legs and feet; (2) both arms and dot hands, coming out from behind the bean — draw an arm after the torso only when the hand is in front holding a prop; (3) torso: shaded fill → clothing clipped to the torso → ink ring; (4) head: shaded fill → ink ring; (5) hat; (6) face last, so brows can overlap a brim.

- Hips at torsoBot − 0.12 HH, x ±15u; feet at x ±22u. No neck; the head overlaps the torso top.
- Arms hang **outside** the bean: shoulder (±0.85·Ta, chin + 0.12 HH), elbow ±(1.12·Ta + 4u) at +0.48 HH, hand 3u further out at chin + 1.04 HH. The first preview put arms inside the torso and they vanished behind it.
- Torso blob: `a = (tw/2)·W/1.06, b = (torsoBot − (chin − 0.25 HH))/2, nTop 2.2, nBot 2.6, egg +0.12, asym 0.04·facing` — a vertical bean/capsule, top narrower and hidden under the head, widest at 60–70% of its height, bottom fully round. Baseline rounded rectangle (corner radius 58) reads boxy.
- Body lean: rotate everything above the hips 3–6° (reference torso lean 3–8°, head tilt typically ±5°; marchers alternate ±2° with the step). One arm usually doing something while the other hangs; feet turned outward; rarely perfectly symmetric.
- Clothing: at most ~5 elements per torso (buttons ≈0.04–0.06 W dots, pocket, belt, tie, collar, stripes), flat fills with thin inner lines ≈0.4× outline. Baseline detail level (cross belts, 4 buttons) is already right.
- Hats sit **low**, covering the top 25–40% of the head; base edge follows the skull as a shallow "smile" curve (sag ≈0.05 W), tilts with the head, brim sticks out on the facing side. Props are held by dot hands on thin arms, outlined at ≈0.6–1.0× weight.
- Ground: keep our cast shadow (reference has real 3D cast shadows of the cards) and add a soft contact blob 0.5 W × 0.06 W, alpha 0.3, blurred.

Cast-specific fitting — riflemen (cross belts, shako, rifle, moustache variants), officer (stout, tall shako, sash, sword), kid (cap, `swingKid` seat offset), parent (hair), townsfolk (top hat, bonnet, dress) — is in `characters-cast-spec.md`.

### Side view (`bodySide`)

- **Head:** same blob, asym +0.12, rot +3°. Features slide 0.1–0.15 W toward the facing side.
- **Face:** one eye at hx + 27u, y = hy (lidded or dot); brow taper [ex−7u, ey−20u] → [ex+8u, ey−21u]; mouth dash [hx+26u, hy+21u] → [hx+36u, hy+20u]; optional nose tick [hx+44u, hy+4u] → [hx+47u, hy+9u] → [hx+43u, hy+10u] at 3u. **No skin bump nose, no ear.**
- **Torso:** narrower bean, a = 0.31 W, egg +0.10, asym +0.06 (belly forward), lean +4° when marching.
- **Legs:** thigh = shin = 0.72 HH (160), stroke 5.8u; far leg `mix(pants, INK, 0.75)`, near 0.55; feet 16u strokes pointing forward. March kinematics stay; only lengths and widths change.
- **Arm:** one 5.2u stroke, length 0.95 HH, swinging ±30°, dot hand.
- **Shako:** trapezoid, peak as a forward wedge (16u), tuft at front-top.

### Shading layer

- **Head:** flat fill, then a soft crescent — shape in the shadow colour, then a copy shifted toward the light by 0.30R in the base colour with `blur(0.09R)`, clipped to the shape. Full shadow only in the outer ~30% on the far side, fading by ±75–110°. Reference: flat to r≈0.6R, falling over 0.6→0.8R to 0.88–0.89× lit value, angular FWHM ≈150°. Multipliers SH_SKIN [0.96, 0.86, 0.84] or SH_WHITE [0.92, 0.90, 0.96]; tint follows scene light.
- **Torso:** same method, broader — shift 0.55R, blur 0.18R, SH_CLOTH [0.64, 0.66, 0.74] (reference lit→shadow 1.0 → 0.55–0.66 smooth gradient, vs baseline flat plus hard 30-unit bottom band). Optional rim light: 2u sliver inside the shadow-side edge, `mix(jacket, #ffffff, 0.45)` at 55% alpha (about half the reference torsos have a light rim 0.8–0.97).
- **Light direction:** `light` = canvas angle the key light comes from, worked out per shot in cast.ts, quantised to 45°; the outline's thick side follows `thickAngle(light)`.
- **Grain:** not measurable in the reference; if wanted, at most 2% multiply noise clipped to shapes; default **off**. Not a hard cel step — the measured edge is soft.

## Implementation map

Full TypeScript (`blobPts`, `headBlob`, `thickAngle`, `taper`, `Pen.clip/shadedFill/inkRing/band/rimLight`, `FACE`/`faceV2`, `bodyFrontV2`, `hatV2`, `light2D`) is in `characters-implementation.md`; it type-checks under `tsc --strict` against `toon.ts` (harness `tscheck/check.ts`).

| file / place | change |
|---|---|
| `toon.ts`: `INK`, `SKINS`, `CHEEK` | `INK = "#241726"`, new SKINS, `CHEEK` unused |
| `toon.ts`: `Outfit`, `RIFLEMAN`, `OFFICER`, `KID` | add `build?: "adult" \| "stout" \| "kid"`. RIFLEMAN `belt: "#f1efe6"`, `jacket: "#357650"`; OFFICER `build: "stout"`; KID `build: "kid"` (drop `head: 1.15`) |
| `toon.ts`: class `Pen` | add `clip`, `shadedFill`, `inkRing`, `band`, `rimLight` |
| `toon.ts`: helpers | new `mix`, `mul`, `rnd`, `Blob`, `blobPts`, `headBlob`, `thickAngle`, `taper`, `rotPts` |
| `toon.ts`: faces / hats / bodies | `faceFront` → `faceV2` + `FACE` table; `hatFront` → `hatV2`; `bodyFront` → `bodyFrontV2` (march/stroll/stand; sit/fall/dress reuse the parts with old poses rescaled); `bodySide` per side-view spec; `swingKid` new offset |
| `toon.ts`: `FrontOpts` / `SideOpts` | add `light?: number; facing?: -1 \| 0 \| 1; seed?: number` |
| `cast.ts`: `person()` | pass `seed: who.i`, `facing` (sign of walk direction · `cam.right` for diagonal walkers, else 0) and `light: light2D(cam, sunDir, mirror)` into `fo`/`so`; they enter the texture key through `fkey()` automatically |
| `cast.ts`: material (line 65) | baseline faces render luma 0.62–0.81 from `MeshLambert + emissiveIntensity 0.36`. Target ≥0.85 lit, ≈0.75 shade, e.g. `emissiveIntensity: 0.75` with `color: 0x808080`; the painted crescent then carries the form. Overlaps lighting/grade reports — check with them before changing |

Notes: `ctx.filter = "blur()"` works in Chromium canvases, which is what Remotion renders with; texture draws are cached per key in `cast.ts`, so blur cost is paid once per pose, light and expression. Characters drawn with `p.rot` rotate their light shift with the tilt — negligible under 8°. Quick visual check after implementing: render one still each of rifleman, officer and kid next to `crops/compare_bodies.png`. The spec preview `crops/spec_preview.png` (PIL, `scripts/spec_preview.py`) checks the numbers hold together; it is not a render of the reel.

## Detail Files

- `characters-measurements.md` — full measurement tables (head contour fit model, outline octants, face colour/shading, features, per-figure body rows, limbs, torso/hats/poses), and the evidence file list under `references/characters/` (side-by-sides, crops, data JSON, scripts). Open when checking a number against the reference or locating a crop/script.
- `characters-cast-spec.md` — the 14-expression face table and cast-specific fitting numbers for riflemen, officer, kid (including the `swingKid` offset), parent and townsfolk. Open when drawing a specific character or expression.
- `characters-implementation.md` — the full TypeScript recipe: helpers, `Pen` methods, `FACE`/`faceV2`, `bodyFrontV2`, `hatV2`, and `light2D` for `cast.ts`. Open when implementing in `toon.ts`/`cast.ts`.
