# Textures: reference surface painting vs ours, and how to paint ours procedurally

Private study only. Nothing here was uploaded, and nothing under the Remotion project was edited or rendered.
Full measurement tables are in `textures-measurements.md`, the full implementation recipe in `textures-recipe.md`,
and the type-checked painter code in `textures-paint-recipe-code.md` (see Detail Files).

## Bottom line

The reference paints every surface as a few flat colour fields. Painted lines (board gaps, mortar, tile joints) are
thin, about 3-5 px at 1080p. Sun and shade sit in a narrow, bright, saturated range, and only big shapes vary in tone.
Our surfaces miss in five ways:

1. **Too dark.** Our deck renders at L* 50, the reference at L* 72-80. Iron and side beams render at L* 3-7, where the reference never goes below L* 19.
2. **Too dull.** Our sky has C* 22-29 where the reference has 40-89. Our golden sky is a grey-mauve at C* 16-19.
3. **Lines too heavy and blurry.** Our gaps and mortar are 1.5-2.5x wider, and their 10-90 % edge ramps are 4-6 px.
4. **Water texture wrong.** Ripple marks are spread evenly at 4-12 % area and form vertical streaks, and there is no depth gradient.
5. **Flat clouds.** Ours are one flat tone. The reference uses three tones with a lavender underside.

Everything below is measured. The recipe (Detail Files) has been type-checked (`tsc --strict`), and its water and deck
output was measured in a CPU preview against the reference numbers.

## Method in brief

Reference: 91 frames from 14 videos, 99 crops, 79 + 14 surface patches, 40 line profiles, 11 water regions, 17 sky
spans, 11 cloud crops. Ours: 61 test stills (540x960 JPEG previews, read only). Every pixel number is at 1080x1920
(reference 720p scaled x1.5, ours x2; our edge widths include about 2 px of upscale blur, removed where magnification
is estimated). Hex is sRGB; L*/C* are CIE Lab (D65); clusters are k-means k=4 in Lab; FWHM is the full width at half
depth of a dark painted line; "edge" is its 10-90 % flank ramp. Reference captions (rows 874-934 of 1280) are masked
out of water statistics. Scripts, crops, data JSON and side-by-sides live under the study's `references/textures/`
folder (not shipped in this repo); the file index is in the measurements detail file.

## Reference targets by surface

### Deck planks

Sunlit boards: #f8bb60/#dea04b, #e28c29/#db983e, #ffab49/#fe983b; muted ship deck #cd9a66/#bf8c5c. Median L* 61-74,
C* 35-68. Ours #b77a37/#a46826, L* 50-54: 20-25 L* too dark, slightly over-orange. Shade bands #7d4e1c/#875c27; porch
under roof L* 45. Golden dock L* 51, deck L* 35; ours L* 20 (15-30 too dark). Board-to-board L* std 1.2-4.2 (ours 5-6,
a staircase of 4 fills); within-board grain std 1.3-2.6, broad and soft (our dark bezier strokes at alpha 0.35 read as
extra gaps). Gaps: core about 3.3 % of pitch, FWHM 4.6-5.5 % (near 3.6-4.8 px, mid/far 3.3-3.5 px — they fade rather
than thin, extreme close 7.7 px); ours core 6.5 %, FWHM about 12 %, 1.5-2.5x too wide. Gap colour #571e00-#6b2903,
ΔL* 40-48 in sun (ours ΔL* 16-21, half the contrast). Board edges have a sunlit lip (+4..+7 L*) one side and a shaded
lip (-3..-6) the other; ours are flat. Details: small dark nails, rare knot rings, butt joints (ours: 2 nails per
board at fixed x). Edge ramp 3.2-3.3 px near. Fine noise hf 0.5-0.8, same as ours — keep it clean, no photographic grain.

### Wood walls, hulls, side beams

Painted clapboard: aqua #a0c5c5, lines #72a0aa/#57797a, FWHM 3.0-3.1 px, ΔL* 15-19, every 23-28 px; purple #7a3c70
with 4.1 px lines. Painted hull planks #d33414/#b82e10, C* 77, almost no lines. Timber in shade/lamp light L* 27-30
(#692c1a/#883b1c, #642717/#411513). Our deck side beam #231001, L* 6.7, std 2.3: a flat black band, 20-25 L* darker
than any reference timber, with no plank structure.

### Stone, brick, cobbles, slabs

Blocks: bridge wall #c2b2a5/#9a8c7f + #f4e2c6 highlights; castle #cdbdb0/#9c908f, shade #533f47; flagstones
#c4b6b3-#a79998; plaza slabs #eadabc/#d7c5aa. C* 5-16, L* 60-73. Ours L* 52 (far 43, golden 31), C* 18.5: 10-20 L*
darker and yellower. Mortar FWHM 2.8-4.5 px, depth 14-21, edge 2.1-2.9 px; ours 5.4-9.4 px, darker and browner
(#503f26). Block shading: light top bevel about +5 L*, dark bottom about -3 (ours flat plus a thin white top band).
Detail: dark/light speckles 2-4 px, hairline cracks, chipped corners. Brick #cf5e30/#dca55f on light mortar #f6d9b1,
L* 67; our bricks are oversized (1.2 m at 48 px/m). The reference has no cobbles — ground is flat slabs or dirt with
pebble dabs; our regular ellipse grid with dark rims (L* std 20) reads as a polka-dot pattern.

### Plaster facades, windows, shutters

Walls: cream plaster #f3e6d2, salmon #e58e6e, red #df585d, timber #804937/#785248; aqua clapboard #a3cdc7/#b4dbd4
with trim #fceed5, L* 81. Ours L* 40 with 17 % near-black. Window trim white/cream with a thin dark outline. Glass is
mid-tone blue-violet #7b7ea0/#6670b0 with light reflections #a9c2d2/#9ebacd and two diagonal glints; our gradient
renders near-black in shade. Shutters louvred violet-blue #816e89/#5a5f9a with slat lines (ours flat + ink). Curtains
pink #f0d5df/#f5c0c8 in some windows; ours none. Reference trim lines are crisp, about 3 px at 1080; our 48 px/m gives
2-4 px per texel at 15-30 m, soft.

### Roofs

Terracotta #dc8872/#c87563/#ec9c87, L* 64, joints 3.3 px, ΔL* 10, no outline per tile. Slate from above
#bdbfc6/#dbe0e9, darks #9292a4/#705960, L* 74. Thatch #d49934/#f0bd59 with #80593d streaks. Sunset/night: snowy
#fab8b8, cone roof #2e5ccd. Our roofs are about 20 L* too dark, drawn with ink outlines 3x the reference joint width
(9.4 px, ΔL* 15).

### Grass, sand/dirt, rocks

Grass sun #71b038/#7dbf3f/#588646, L* 66, C* 64 — our hue and level already match (#70b13b, L* 64, C* 66). The miss is
variation scale: reference broad (low-frequency variance 5.7-10, autocorrelation 16-40 px), ours fine and uniform
(1.6, 6 px). Shadow is teal #305c54; details are sparse flowers/dabs (white, yellow, orange) and short tuft strokes.
Sand/dirt is flat, very low noise: western sand #b0937f (L* 63), town road #c58b43/#cc9247, castle road #b99260,
golden road #e3b46b/#ce9c5d; ground shadows turn blue-violet (#4b3c5a) or warm mauve (#806154); only detail is sparse
cream pebble dabs. Our flat `M.sand` #e2c992 approach is fine, just too dark at golden hour (renders L* 36). Rocks use
two flat planes — warm lit face, cool shade face, almost no lines (line fraction 0-0.04): sea cliffs #caae98/#60737c,
pillars #ddc0a6/#868784, sunset mountain #feb682/#a67f99, pebbles #bf9d7f/#745a55. No rocks in the bridge scene, so no
rock recipe was written.

### Metal and iron

Painted like a matcap: blue-grey mids, a broad bright band on 25-30 % of the area, darks stopping at L* 19. Cannon:
bright #e8e7df (30 %), #8790a6, #586076, darkest #282f41 (L* 19); riveted hull #596474 with rivets #2d3442 and
highlight #f1ddb2. Our chain links render #040d16 (L* 3), 16 L* below the reference's darkest iron; `M.iron` is
#2c2f36 and the chain texture draws #565c66 rings on #2c2f36.

### Painted lines vs geometry ink (1080p)

Reference FWHM / edge / ΔL*: plank gaps near 3.6-4.8 / 2.5-3.3 / 25-48; mortar 2.8-4.5 / 2.1-2.9 / 14-21; tile
joints 3.3 / 2.7 / 10; clapboard 3.0-4.1 / 2.2-4.0 / 15-19; geometry ink outlines 4.1-5.8 / 2.7-3.8 / 23-55
(#32221f/#4c3234). Rule: painted texture lines are thinner and lighter than the ink outline — about 0.7-0.9x the ink
width and half its contrast, so surfaces never compete with silhouettes.

### Water

Base: a flat, saturated vertical gradient, lighter and more cyan towards the horizon, darker and deeper near the
camera; top-to-bottom drop 10-35 L* (e.g. teal sea #1194b6 → #035077; azure #81acf1 → #27a4ff; harbour #1e70bb →
#0d4e97; dusk #262246 → #040a2d). Marks are sparse and horizontal on screen (aspect 2-7, angle within ±9°) and thin
out towards the camera: crest area about 1.5-5 % far, 0-1.6 % mid, 0-0.9 % near. Each crest is +8..+13 L* with a dark
trough right under it (-8..-9 L*). A few long thin glint lines, 1-3 px by 30-100 px. No mirrored reflections; the lake
at sunset only has sky colour and blobs of warm light. Ours: no depth gradient, marks 2-10x too dense near the camera
(11-12 % everywhere in side view), vertical streaks (aspect 0.7) because 30-100 px strokes along u face the camera,
and golden water a dull navy C* 14 where reference sunset water is saturated (#4482b3 or violet-navy #262246).

### Sky

Day stops run saturated blue to horizon haze (C* 35-89: #0b6ced/#0f7af9/#1881fd, #59abff-#66baff, #0a4ce6-#4991fc);
ours #8ab6e7 → #a0c3e9 at C* 22-29, half the chroma and 5-10 L* paler. Golden/sunset turns hue through coral, pink and
lilac (coral #d27472-#ffca83 C* 43; lilac-pink #c18dde-#feb0c6; magenta #312384/#70339f/#ec5080 C* 63-67); ours is
dusty mauve C* 16-19. Dusk/night stays saturated (#1849b4 → #1857c8, C* 66-69). Why ours is pale: `mix(hor, top,
pow(h, 0.55))` with h = sin(elevation) — a level camera at vfov 36° only sees elevations 0-18°, so the frame top is a
52 % mix and the saturated `top` never shows. Why golden is grey: mixing blue #5a66b8 with orange #ffc48c passes
through grey; the reference turns hue instead.

### Clouds

Three tones: lit crown #f1f6fc-#fbfafd (L* 97, warm #faedd7 in haze), mid #dadae9-#e5edf9, lavender-blue underside
#b6c1f2/#c7cedf/#d1d4e1 concentrated in the bottom third. Edge ramp 8-20 px for big cumulus (3.3-8.4 px bands,
1.9-2.1 px small crisp). Shape: a chain of round lobes biggest in the middle, cauliflower crown, flat bottom, 100-640
px wide at 1080. Nine of eleven clouds have no outline; small far crisp clouds sometimes get a -13 L* ink rim. Ours:
one flat tone (#f0f0f0 = 83 % of the cloud, golden #f0c9aa), edge 4.2-4.8 px.

## Texel density

Screen density for our lens: px/m = 1920 / (2 · D · tan(18°)) = **2954 / D** at vfov 36° on 1080x1920, surface facing
camera (0.5 m: 5908, 1 m: 2954, 2 m: 1477, 5 m: 591, 10 m: 295, 20 m: 148, 50 m: 59, 100 m: 30); along the depth axis
of a grazing surface multiply by sin(grazing angle). Estimated from painted-edge ramps, reference textures are
magnified 2-6 px per texel and never more. **Target: M ≤ 6 at the closest lens, M ≤ 3 at working distances**;
required texels/m = px/m / M. Recipe densities: deck top `planksHD` 2048 px / 2 m = 1024/m (M 5.8 at 0.5 m, 2.9 at
1 m; anisotropy 16); side beam `beamHD` 341/m along, 512/m vertical; towers `stoneHD` 512/m (256/m on the 4 m quay
tile); cobbles, grass, roofs 256/m; facades `facadeHD` 96 px/m capped at 2048 px a side (72 px/m still halves the
current blur if house count makes it heavy); chain 512/m; water two bands (1024/8 m near, 1024/40 m far) so marks
keep constant on-screen size; clouds `cloudHD` 1024x512, about 1 texel per px. Memory with mips: `planksHD` 22 MB,
each 1024² texture 5.6 MB (about 75 MB for stones/cobbles/grass/5 roofs/2 water), beam+chain+8 clouds about 25 MB,
facades about 4 MB per 10x10 m front.

## Recipe summary

Stack: three.js 0.175, Lambert materials, CanvasTexture via `ctex(key, w, h, (g, r) => ...)` and `rng` as in
`paint.ts`, no images. To install, paste the helpers (`U`, `wrapX`, `wrap2`, `rr`, `blotch`, `grain`, `nail`) and the
painters from the recipe detail file into `src/videos/bridge/paint.ts` and point the import at the local `ctex`/`rng`.
All painters tile seamlessly in x; scattered marks also wrap in y.

- `planksHD()` 2048², 2x2 m, 8 boards of 0.25 m. Fills #efbd82 #e8b47a #f4c58b #e3ae74 #ecb97e (L* 75-82; use the lighter set below with the study-time pipeline); 5 drift blotches per board (r 120-260, x3 stretch, α 0.08-0.12); 10 grain strokes (500-1500 px, lw 1.5-3.5, α about 0.13); knot on 35 % of boards; sunlit lip 3 px rgba(255,238,200,.35), shaded lip 18 px gradient to rgba(80,35,10,.24); 1 butt joint per board (6 px #66300f) with 4 nails, joist nails every 1 m; gaps 8 px #66300f + 1 px rim (about 4 % of pitch).
- `beamHD()` 1024x512, 3x1 m, 7 timbers, fills #a8743f #9e6b39 #b07a44, grain α 0.12-0.16, seams #4a2510, one joint per timber with 2 bolts. Also lift `M.wood` itself (`beam()` base #6b4428 → #a8743f, strokes to rgba(85,48,20,.16) lw 2-3) so any wood stays above L* 25 in shade; do not swap `M.wood` for `beamHD` on posts/ribs/rails/sign (box UVs).
- `stoneHD(key, cols, mortar)` 1024², 2 m tile, 0.25 m courses. Tower cols ["#ddd0bf","#d3c5b3","#e5d9c9","#cabba8"], mortar #a39584; joint 7 px (5.5 %); blocks 200-360 px running bond; top bevel 6 px α 0.22, left 4 px α 0.10, bottom 5 px rgba(70,55,45,.14); 16 speckles r 1-2.2; cracks on 15 % of blocks; per-block ±7 % tone. Wall/cope/church variants in the recipe detail.
- `cobbleHD()` 1024², 4 m, 24 courses of 0.167 m; joints #8c7e69; setts 48-72 px, radius 7-12, greys #b3a793-#cfc5b3; light top-left / dark bottom-right gradient; no rim.
- `roofHD(col, slate)` 1024², 4 m, 0.25 m courses; tiles 77 px (slate 52); ±10 % tone per tile; pan gradient; joint 2 px α 0.22; course shadow 5 px rgba(55,22,18,.32); **no INKL outline**. Lift the `STYLES` palette: #b5503c→#d27a62, #8a4a3a→#b8644f, #a35a3a→#c9775a, #6b5a7a→#8e7aa0, slate #5b6470→#8f97a8.
- `grassHD()` 1024², 4 m; base #73b23d; 16 patches r 120-320 (#8cc650/#5c9a30, α 0.35); 1400 V-tufts 7-16 px; 12 flowers r 3.5.
- `facadeHD(key, wm, hm, o)` 96 px/m (cap 2048), same options as `facade()`; plaster blotches r 0.4-1.5 m α 0.05-0.07, hairline cracks, plinth 0.45 m; timber #6e4a30, 0.18 m; windows 0.85x1.25 m, trim #f7f2e8 0.08 m with 1.5 px line; glass #8d9cdb → #5761a8, two 45° glints; curtains on 35 %; louvred shutters (slats every 0.06 m); brick at true size 0.25x0.085 m on #e9d3b4.
- `waterNear()`/`waterFar()` 1024² data texture (R crest, G trough, B glint), 8 m and 40 m; arcs 18-44 px, sag 0.3-0.45 w, lw 3-5, random rotation (isotropic arcs foreshorten into horizontal dashes from any heading); trough at +1.5 lw; near 28 arcs + 5 glints, far 220 + 30; glints 40-140 x 1.2-2.4 px; `colorSpace = THREE.NoColorSpace`. Shader: depression-angle gradient (deep near, light cyan at horizon), near/far marks mixed by distance, slow 0.35 m/s flow. Colours — day: near #0c5a8c, mid #1679ad, far #2a9cc8, crest #5fcfe6, trough #0a4774, glint #e8fbff; golden: #23306a, #3e5594, #b98a9e, #d9a088, #1a2350, #ffe2b0.
- `cloudHD(seed, pal)` 1024x512 sprite; 6-9 lobes biggest in the middle plus crown; three layers (underside blur 6, mid shifted (-.04,-.12)r x0.9 blur 8, lit shifted (-.10,-.26)r x0.72 blur 10); flat bottom fade 24 px. `CLOUD_DAY` #fbf8f1/#e1e5f3/#c3cbe9, `CLOUD_GOLD` #ffd2a8/#f2a08f/#a98fc4; swap map per light, drop the #ffd6b8 multiply tint (a tint cannot make the cool belly).
- `chainHD()` 256x1024, 4 faces x 2 m; background #262c3e; face-on rings lw 15 #5f6880 with #20263a edges, highlight arc lw 5 #d4d6de upper left, glint #fbfaf4; edge-on links #56607a with #c9ccd6 stripe. `M.iron` #2c2f36 → #4b5468.
- `SKY` 4 stops by elevation replacing `mix(hor, top, pow(h, .55))`: day #d8ecf7 (0°), #8ccbf8 (3°), #4aa3f2 (12°), #2a7fe6 (30°+); golden #ffd08a (0°), #ffad7e (4°), #e9849a (14°), #8c78c4 (32°+). Fog colour near the active c0 (day #d8ecf7, golden #ffd08a).

Exact `world.ts`/`build.ts` edits (deck uv `ZS.flatMap((z) => [0, z / 2, 2.5, z / 2])`, material swaps, water and sky
shader code) are in the recipe detail file; its line numbers are as of the study, so verify before editing.

### Shot-level rules

- Sunlit deck L* 72-80 on screen. Study-time albedo-to-screen transfer on the deck is about **-8 L\* and +7 C\*** (fills
  L* 62 mean land at L* about 54). Unless lighting/grade lift exposure, use lighter fills
  `["#fdd3a0", "#f7ca96", "#ffdaa8", "#f2c48e", "#fad09b"]` (L* 82-89, C* 30-35), landing at L* 74-81, C* about 40. The
  default painter fills (L* 75-82) assume a neutral pipeline. If the deck is still short, raise the albedo before the sun.
- Shade floors: timber L* 27-35, deck shade about L* 45, iron no lower than L* 19. Only ink and gap cores may go darker.
- Painted lines 3-5 px at 1080, at most half the ink outline's contrast.

### Acceptance checks after the first render

Re-run `measure_patches.py` / `water.py` / `sky.py` on the new stills. Targets: deck sunlit median L* 72-80, C* 35-55,
hue 70-78°; deck gaps FWHM 3.5-5 px near, ΔL* 40-48, ≤ 5 % of pitch; water gradient ≥ 10 L* drop top to bottom, crest
area far 1.5-5 %, mid ≤ 1.6 %, near ≤ 0.9 %, mark aspect 3-6; sky day top-of-frame C* ≥ 45; sky golden C* ≥ 40 on
every stop, no grey midband; clouds 3 tones, underside L* 79-86, lavender hue 250-280°, edge ramp 8-20 px; iron/chains
darkest 10 % at L* ≥ 18 with bright band present; mortar and tile joints FWHM ≤ 4 px.

Prototype CPU preview (540x960, 4x4 supersampled, camera 6 m above water): river gradient #2e9dc8 → #0c5a8c, crest
area 1.6/1.0/0.8 % far/mid/near, aspect 3-4, crest ΔL* +12.3-12.6 day — inside the reference ranges; mark width is at
the low end, widen arcs about 20 % if they look small. Deck from the 0.36 m lens: boards L* 74-76, gaps 2-4 % of
pitch; gap core then lightened to #66300f for depth about 45 (reference 40-48).

## Top changes, ranked by visual impact

1. **Sky gradient** (4 elevation stops): sky is 20-35 % of wide frames at half the reference chroma; golden passes through coral/lilac instead of grey.
2. **River water** (shader + near/far marks): 20-40 % of river shots; depression gradient, sparse horizontal marks thinning to camera (1.6/1.0/0.8 %, not 4-12 %), no vertical streaks, saturated violet-blue golden.
3. **Deck planks** (`planksHD` + uv): boards to L* 72-80, gaps half as wide and twice as dark (about 4 % of pitch), lit/shaded lips, grain never reads as a gap.
4. **Stone** (`stoneHD`, `cobbleHD`): neutral lighter blocks (C* about 10, L* about 75 in sun), mortar a third thinner and much lighter (ΔL* about 18), staggered setts instead of polka dots.
5. **Iron and timber out of black** (`M.iron` #4b5468, `chainHD`, `beamHD`, lighter `beam()`): nothing below L* 19 except ink; painted highlight bands make iron read as metal.

Next: 6. `facadeHD` at 96 px/m (mid-tone glass, white trim, no heavy ink). 7. `roofHD` (no per-tile ink, lighter
palette). 8. `cloudHD` (three tones, lavender underside). 9. `grassHD` (broad patches, sparse flowers).

## Caveats

- Our stills are 540p JPEG previews: our edge/line numbers carry about 2 px of upscale blur, so the true 1080 render
  will be slightly sharper. Colour numbers are unaffected.
- Screen colours combine albedo, lights and grade. Albedos are tuned to the study-time day light (a flat deck under it
  gets about x0.93-1.03 per channel, linear); if lighting/grade change exposure, keep the on-screen targets and
  re-tune albedos.
- The reference has no cobbles and no suspension chains; those recipes follow its general rules (flat tones, thin light
  joints, painted highlight bands), not a measured counterpart.
- CPU previews have no mipmaps or lighting. Re-measure on real renders.

## Detail Files

- `textures-measurements.md` (same folder) — full method, study file index, every measurement table (deck, wood, stone,
  facades, roofs, grass, sand, rocks, metal, lines, 11 water regions, sky spans, clouds) and the full texel-density
  table. Open with `muse.read` when a specific measured value, frame ID or comparison number is needed.
- `textures-recipe.md` (same folder) — full painter parameter table, exact `world.ts`/`build.ts` edits with water/sky
  shader code, and prototype preview numbers. Open with `muse.read` when installing or editing the shaders.
- `textures-paint-recipe-code.md` (same folder) — the complete type-checked `paint_recipe.ts` painter code (the only
  copy in this repo). Open with `muse.read` when installing or editing the painters.
