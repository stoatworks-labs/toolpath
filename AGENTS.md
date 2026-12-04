# AGENTS.md — Toolpath

Onboarding for whoever (or whatever) picks this up next. `CLAUDE.md` is the short
command reference; this is the *why*. Read "What is actually verified" before you
tell anybody this works.

---

## What the plugin is

CNC pocketing from a distance field, as an FFGL 2.1 effect (`TP01`, shown as
`SW Toolpath`) for Resolume Arena and Avenue. C++17 + GLSL 4.10, CMake, universal
macOS `.bundle` and a Windows `.dll`. MIT, intended home
`github.com/stoatworks-labs/toolpath`.

Built 2026-09-23 in one session from the fleet's templates and
`specs/SPEC-toolpath.md` with `BRIEF.md` and `BRIEF-ADDENDUM.md`: tinsel for Detect
On and the fleet's trap list, galvo for the idea of a traced path driven at a
physical rate, rebate for the harness, `--pipe`, verify and the negative controls,
slowscan for `--offline`, `--allow-no-gl` and the CI shape, bassalt for colour
triples, readout (by way of rebate) for the host clock.

Released at **v0.1.0** on 2026-09-23. **v0.1.1** adds Arena-native presets (six,
"Arena-native presets (v0.1.1)" below) and the fixes under "Resolume's habits,
found for v0.1.1" in the traps. On macOS Resolume has only checked its presets;
v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.

---

## The one idea

**A router clears a pocket with a round tool, and the path is the level sets of the
pocket's distance field.**

The tool's centre can only go where the whole disc fits, and what it removes is
everywhere the disc has been: the pocket opened by a disc of radius r. The passes
that do it are offset contours — the field's level sets at r, r + s, r + 2s, … — so
one distance field is the whole CAM job, and the recognisable features of a machined
part fall out of the geometry:

| the geometry | what comes out |
| --- | --- |
| the first pass is r in from every wall, and meets itself r in from both walls of a corner | **a fillet of exactly r** in every inside corner |
| inside a slot w wide the field never exceeds w/2 | **a slot under 2r is never entered** |
| each pass cuts a band 2r wide, the passes s apart | **scallops s − 2r wide** past s = 2r, none below |
| the tool moves at Feed along a path whose length is the pocket's | **a big pocket takes longer** |

The pipeline:

1. **Region.** Detect On (tinsel's luma, alpha, chroma, luma-or-alpha), an optional
   Gaussian (`Smooth`), `Threshold`, `Invert`. A pixel is inside or it is not.
2. **Field**, on the **working lattice**: `kFieldScale` = 2 job pixels a texel, at
   every raster. Detect averages each 2×2 block, so after the threshold a texel is
   inside when more than half its block is. A jump flood carrying both seeds — each
   texel's nearest outside texel and nearest inside texel — then a resolve: inside,
   the distance to the nearest outside texel centre less half a texel, times 2 into
   job pixels (or the distance to the job frame's edge, which is a wall); outside,
   minus the same. So a straight wall sits half way between the last inside centre
   and the first outside one, and the field is exactly the distance to it.
3. **Toolpath.** The field sampled bilinearly onto a trace grid (one sample a job
   pixel up to 1280 wide), read back, traced by marching squares at every level in
   one pass over the cells, corners put back (looking a texel out, not a cell),
   simplified to 0.2 px, and ordered one pocket at a time.
4. **Machine.** The tool advances along the path at Feed (Latch) or sweeps its prefix
   (Live), and every piece it covers is stamped into the cut buffer as a capsule of
   radius r, MAX-blended, its coverage a one-pixel ramp centred on r.
5. **Render.** Reveal (the clip through opaque stock where cut), Engrave (the clip,
   the cut sunk into it, lit, with a bevel from the field), Paths (the CAM preview),
   Field (glow, bevel or outline straight from the field, no machining).

### What falls out, and what does not

- **The fillet, the slot and the scallops are not drawn.** Nothing in the code knows
  about corners, slots or ridges; they are measured out of the picture.
- **Rapids cut nothing.** Between loops the tool lifts, crosses at 4× feed and does
  not stamp. Feed is the tool's speed while it cuts.
- **Not modelled:** depth (one pass, one depth), ramping and plunging, climb or
  conventional direction (loops run anticlockwise round what they enclose), a
  finishing pass along the medial axis (a pocket whose last pass falls short of its
  middle keeps an island there), tool deflection, chip load. The part is 2D.

---

## The shape of the code

| File | What it is |
| --- | --- |
| `source/Controls.{h,cpp}` | What a 0..1 slider means, with inverses. Lengths in frame heights. |
| `source/Path.{h,cpp}` | The CAM half, no GL: `TraceLevels` (marching squares, all levels, one pass), `SharpenCorners`, `SimplifyLoop` (Douglas–Peucker), `Order` (the pocket forest), `PositionAt`, `CutSpans`. `TracePerturb` hooks. |
| `source/Shaders.{h,cpp}` | The ten shaders: detect, blur, seed, flood, resolve, sample, stamp (vertex and fragment), composite, and the shared vertex shader. |
| `source/PassBuffer.*` | A texture and a framebuffer, any format, no depth. Not an FFGLFBO (see the traps). |
| `source/Toolpath.{h,cpp}` | The plugin: parameters, the clock, the flood schedule, Latch and Live, the stamps, the composite, the repeat guard, the test hooks. |
| `source/GLState.h` | `HostGLState`: the host's GL state saved on entry to InitGL and ProcessOpenGL and put back on every way out; blend, depth, scissor and cull off and the pixel buffers unbound while the passes draw. |
| `source/Diag.{h,cpp}` | A log file, for the shader that will not compile. Opened by InitGL, never the constructor. |
| `source/ArenaPresets.{h,cpp}`, `cmake/ArenaPresets.cmake` | The fleet kit's installer and embedder, vendored by its `sync.sh`: never edited here. |
| `presets/arena.json` | The six Arena presets, written by hand (no Preset control to generate them from). |
| `presets/arena/` | Their XML, built by the kit's `arena_presets.py build` and compiled in (`arena_presets_embed(toolpath_core … TP01)`). |
| `presets/arena-schema.json` | Arena's own names, ranges and choice values for every control (`arena_presets.py harvest`). |
| `tools/tptest/` | The offline harness: renders, measures, benchmarks, pipes, dumps shaders. |
| `tools/sweep.py` | No control is silently dead. |
| `tools/check-shaders.sh` | glslc over the dumped shaders, for verify.sh and CI alike. |
| `tools/verify.sh` | All of it, at two rasters, plus the release-time checks done locally. |
| `demo/` | The browser demo. `plugin.js` holds a copy of every shader piece and a PORT of the CPU half; `vendor/` is the shared kit, not edited here. |
| `demo/tools/check_shaders.py` | The demo's shader copies have not drifted (run by `verify.sh`). |

Per frame: **detect → [blur ×2] → seed → flood ×N → resolve**, all on the lattice
(only when a region is grabbed: every frame in Live, once per job in Latch) →
**sample + readback + trace +
order** (when the job or the tool changes) → **stamp** (the new pieces in Latch, the
whole prefix in Live) → **overlay** (lines and the tool) → **composite** to the host.
A repeat of the same instant (from v0.1.1) is the composite alone, from the buffers
as they stand.

---

## Traps

Roughly in the order they will bite.

### ☠️ JFA has no error bound, and the one I first wrote down was false at 1080p

The spec asks for the field's error against an exact EDT with a bound "derived from
the known JFA failure cases". The first bound was one pixel, argued from the medial
axis: every competitor there is a pixel of the same digitised curve. It held at
320×180 and 1280×720 and **failed by hand at 1920×1080** (a disc 1.12 px out, a star
1.18). The error grew with the raster — a disc 0, 0.53, 1.12, 2.41 px at 180p,
720p, 1080p and 4K with the spec's 1+JFA and the "+2" finish — which the digitised
curve argument cannot explain.

What survives is narrower and true: JFA's failure on a digitised boundary is the thin
Voronoi wedge, which leaves a pixel holding the seed of a **neighbouring** cell;
neighbouring boundary seeds are 8-neighbours, at most √2 apart; so by the triangle
inequality that failure costs at most √2. It is only a bound if the flood's surviving
errors are all of that kind, and with the short finish they were not. So the finish
is now a second run of halving steps from 1/128 of the longest side (4, 2, 1 at
180p; 16 … 1 at 720p and 1080p; 32 … 1 at 4K), the bound is √2, and the worst
measured is 0.91 px (a disc at 4K). A check at two rasters would not have found
this: run the physics by hand at 1080p before believing a bound that grows nowhere.
(All of this was at the full raster. The field is now on a lattice of two pixels,
the same argument holds texel for texel, and the bound is √2 texels, 2.83 px; the
finish is 1/128 of the lattice's side, and the worst measured is 0.53 texels.)

### ☠️ Lengthening the flood made the known bad case benign

The first fixture for the negative control was nine one-pixel islands that the flood
without its prepass missed by 1.5 px. The longer finish repaired it on its own, so
"skip the prepass" stopped failing — `--negative` caught that at once. The fixture now
is four islands, found by searching sparse constellations against a model of the new
schedule: 5.7 px out at 320×180 and 23 px at 1280×720 without the prepass, exact
with it. A negative control's fixture is tied to the algorithm; change one, re-run
the other.

### ☠️ A bad case is a property of a lattice

The constellation is bad at 320×180 × 2^k, where the jump sequence scales with it,
and nowhere else in particular: embedded in 333×187, the flood without its prepass
got it exactly right. It is flooded at its own lattice — the largest 320×180 × 2^j
of FIELD TEXELS that fits the requested raster — so it is the known bad case at
every raster the check is asked for. Since the field moved onto a lattice of two
pixels, each island is drawn as a 2×2 block (one texel), and the job raster is
twice the lattice: at a requested 320×180 the constellation renders at 640×360,
the smallest raster whose lattice is 320×180.

### ☠️ Marching squares cuts every corner of every pass

A pocket's offset contours have a corner wherever the pocket does, and marching
squares joins a cell's two crossings with a chord that cuts it off — by up to a
quarter of the cell's diagonal. Worse, the field has a ridge (its medial axis)
running into that corner, and a crossing on a cell edge the ridge also crosses is
interpolated across the kink and lands off the contour. At 320×180 with r = 9 the
fillet came out as two arcs on centres half a pixel apart. `SharpenCorners` puts the
corner back where the straight runs either side meet (runs straight to 5°, turning
by more than 45°: a circle never qualifies). A first attempt, cell-local, from the
crossings' estimated gradients, was 0.5 px off on an off-grid corner; the `--march`
corner check caught it and it was replaced.

### ☠️ FFGLFBO cannot hold the flood

`FFGLFBO::GenerateColorTexture()` allocates every texture with `GL_RGBA, GL_FLOAT`
as the upload format (SDK b1afaf9). For RGBA16UI that is GL_INVALID_OPERATION even
with no data: no texture, an incomplete framebuffer. It also gives every buffer a
24-bit depth renderbuffer — 33 MB each at 4K. `PassBuffer` here is its own texture
and framebuffer, picks the upload format from the internal format, and saves and
restores the bindings it disturbs by hand (the `ffglex::Scoped*` bindings clear to 0
on exit instead of restoring).

### ☠️ The flood cost 11 ms at 4K, so it moved onto a lattice of two pixels

Twenty passes of RGBA16UI at 3840×2160: 10.8 ms of Live's 16.2 at 4K, a whole
60 fps frame. The field is now computed on a lattice of `kFieldScale` = 2 job
pixels a texel, **at every raster** — 2.9 ms of 9.0 at 4K. Not a cap: a cap at
1080 or 720 lines would leave 320×180 and 1280×720 at full resolution, and every
check in `verify.sh` measuring code 4K never runs. With a fixed 2, both verify
rasters run exactly what ships at 4K, and every tolerance was re-derived for it
(the table below) rather than widened until it passed. At 720p and 1080p it buys
nothing measurable: the field there costs ~20 passes' overhead, not their pixels.

What the lattice costs, stated: the region is a threshold of 2×2 means, so a wall
half way across a block moves a pixel INTO the pocket (never out), and a feature
narrower than the lattice — a one-pixel line, a lone pixel — is not seen at all;
the field's bound on curves is √2 texels, 2.83 px. `--lattice` measures the first
two out of the plugin's own field; its negative control floods at the full raster
and fails.

### ☠️ A field sampled from a coarser lattice bends every corner over a texel

The first run on the lattice put the fillet at 9.350 for r = 9 at 320×180 (0.35 px
out; it had been 8.981), and `--feed` at 89.64 px/s for 90. One cause: the trace
grid samples the field bilinearly, and where the field's ridge runs into an offset
contour's corner the samples bend over a whole texel — two trace cells. The corner
putback (`SharpenCorners`) read its straight runs from two points out, which were
still on the bend, so it saw no corner and the chord stayed; Douglas–Peucker then
merged the chord's two ends (0.18 px each way) into one vertex. The tool's corner
fell short, so the fillet read large, and the first pass started on a chamfer, so
the tool's first second along it was 0.36 px short. `Levels::fieldTexel` now sets
the reach in trace cells to cover a field texel; the fillet reads 8.981 again, the
feed is exact. `--feed` catching a tracer defect is not something it was designed
to do: keep the checks independent and they cross-examine each other.

### ☠️ A digitised distance lit one texel apart is a sunburst

The Engrave and Field bevels first took the field's gradient by central differences
one texel apart. A distance to a staircase boundary swings with the staircase, and
lit, every curve grew radial hairlines. Over a quarter of the tool's radius (or of
the band) it is smooth.

### ☠️ A reader that leaves kills --pipe with SIGPIPE

The fleet's contract says a closed stdout exits 1. With a real pipe the next write
raises SIGPIPE and the process dies with 141 and no word on stderr. `--pipe` ignores
SIGPIPE, so the write fails with EPIPE and the loop says so; verify.sh checks both a
closed stdout and a reader that takes ten bytes and leaves.

### ☠️ A colour triple's names run past 16 characters

`Stock Colour_Green` is 18. The host truncates silently. `--names` caught it before
the first commit; the green and blue members are `Stock_Green`, `Path_Blue`.

### ☠️ The sweep found two controls that looked dead and were not

`Light Angle`'s ends are 0 and 360 degrees: the same light, the same picture. And
Latch and Live agree wherever the clip is still, which in 90 frames of Reveal is
everywhere the tool has been. Swept 0 against 180 degrees, and in the Paths preview.

### ☠️ Mutation-test only a committed tree

The mutation below was applied to a clean, committed tree and reverted with
`git checkout`; nothing uncommitted was lost with it.

### Resolume's habits, found for v0.1.1

Each was a real defect in v0.1.0, and each has a check that shows it.

**Resolume draws every instant two or more times** (preview, output, thumbnails),
SetTime repeating the same time. Latch steps nothing per call (the tool moves by
Feed × dt, and dt is 0), so the pictures were already right. But Live grabbed the
region, flooded it, read the field back, traced, ordered and re-cut the part on
every draw: two draws an instant were two whole jobs, 13 ms at 720p and 18 ms at 4K
against a 16.7 ms frame. `--redraw` counted 120 grabs for 40 instants drawn three
times on v0.1.0's code, and 40 now; an instant drawn three times at 720p cost 14.4
ms then and 5.3 now. The guard is the fleet's (`kRepeatSeconds` 0.0005,
`kMaxRepeats` 8), judged on the host's raw time in the settled unit (as seconds
until the vote, the strict reading). A repeat composites the buffers as they stand
(`composite()`) and **returns before `nowSeconds()`**, so it casts no clock vote,
moves no `lastNow` and steps nothing. Put any new per-frame work after the guard,
or it runs on every repeat. More than 8 in a row is a stopped clock and every draw
counts again, so Live still follows the clip on a host whose clock stands still
(`--redraw`'s stopped case: 12 draws an instant, 4 grabs). `haveFrame` is false
until a draw has finished a frame, so a draw that failed or returned early is never
the one repeated.

**The wall-to-host switch stepped across two clocks' origins.** Until the unit is
voted the tool runs on the steady clock (wall time since the first frame). On the
frame the vote settled, `now − lastNow` was the gap between that and Resolume's
clock, about 88,113 s in on Arena 7.29: Latch took the 0.25 s clamp of it (the tool
leapt a quarter-second ahead) and Live's sweep, timed from a start on the wall
clock, jumped to wherever a day of feed modulo the job's cycle lands. The vote now
records `hostClockFrom`, the previous frame's raw time in the settled unit, and
ProcessOpenGL **rebases on that frame**: `lastNow` moves onto the host's clock and
`liveStart` shifts with it. **And Live's start moves by `step − dt`** whenever the
clamp or a backward step means Latch did not take the whole step: Live is timed
from its start, not stepped, so a 10 s jump threw the cut the whole 10 s and a step
back held it at the start until the clock caught up. `--clock` drives a ms host and
a seconds one from 88,113.55 s with the steady clock in lockstep
(`SetWallClockForTest`), so the votes are exact on a loaded machine, then steps the
host back 60 s (frame 20) and forward 10 s (frame 26). On v0.1.0's code the switch
frame moved the tool 22.5 px where 1.5 was due, and Live's jump 901.5 px for 22.5;
now the worst frame is 2.3e-9 px off.

**The host's GL state was reset, not restored, and the host's state reached the
passes.** v0.1.0 left the composite's four texture units bound to nothing, unit 0
active, no program, vertex array or array buffer (the `ffglex::Scoped*` helpers and
the stamp's own unbinding reset to 0), blending off and the blend equation at
FUNC_ADD whatever the host had (the stamp's MAX blend is switched by hand), the
clear colour at the last `PassBuffer::Clear`'s, the pack alignment at 4 after the
trace readback, and the host's read framebuffer replaced by its draw one. The other
way round, a host's blending, depth test, scissor or culling turned a full-screen
pass into something else, a bound pixel-pack buffer turned the trace grid's
readback pointer into an offset into it (a pack row length sheared the rows), and a
bound unpack buffer turned every allocation's null into an offset. **`HostGLState`
(`GLState.h`) wraps InitGL and ProcessOpenGL**: it saves everything those touch
(the viewport too) on entry, restores it on every way out (an allocation failure
returns early), and while the passes draw keeps blend, depth, scissor and cull off
and the pixel buffers unbound. `--glstate` dirties all of it before every frame and
wants it back, and the picture identical to a clean state's.

**The constructor ran a shell.** `diag::init` did `std::system( "mkdir -p '…'" )`
and wrote the log's first line from the constructor: 3.2–4.5 ms (11–13 µs now), and a quote in the
path ended the shell's quoting, so no folder and no log. Arena 7.29 deinitialises
one instance on another thread while it constructs the next, and the SDK's
prototype can be deleted mid-instantiateGL behind a slow constructor. **Never call
`diag::init` from the constructor**: InitGL calls it, and it makes the folder with
mkdir(2), a component at a time. The one exception is the preset installer's
logger, `presetLog`, which opens the log if `installBundled` has a line to write:
inside Arena or Avenue only, once per process. `--construct` must run alone, in its
own process (only the process's first constructor shows the cost): 50
constructions, the first under 1 ms, no folder, and the log there after InitGL.
verify.sh runs it with a quote in the folder's name and without.

**Over transparency it added light and drew nothing solid.** An effect's input and
output are premultiplied in Resolume. The composite added light at full strength:
the lit walls in Reveal (a cut into a transparent part, as with Invert) and Engrave,
Paths' tint, Bevel's highlight. Light with no alpha under it is added to the layer
below, a haze. And the marks (passes, rapids, the tool's ring) added no coverage,
and Outline took `max( clip.a, a )`. Now added light is scaled by the alpha it lands
on, and what is drawn goes over the clip, coverage and all: `alpha + drawn × (1 −
alpha)`, drawn being one minus the product of what each mark leaves uncovered (the
passes, the rapids at 0.7 and the tool in Paths; the tool alone in Reveal and
Engrave), and Outline `clip.a + a (1 − clip.a)`. Glow adds light by design and stays
additive. An opaque clip's picture is unchanged but for one 8-bit value on one pixel
of the card (GLSL rounding of the reordered expression). `--alpha` measures it on a
keyed card against its opaque twin.

### Inherited from the fleet, and all still true here

`ScopedFBOBinding` does not restore the viewport, and every `ffglex::Scoped*` clears
to 0 on exit rather than restoring: from v0.1.1 `HostGLState` captures the host's
viewport first (put back before the composite) and restores every binding they
clear on the way out. Every allocation still happens before this frame binds
anything; `SetParamInfo` clamps a STANDARD
default into 0..1 before `SetParamRange` can widen it; the core is an **OBJECT**
library; `SetTextParameter` must return `FF_SUCCESS` for the About block; the harness
drives a synthetic clock; `nm | grep -q` fails under pipefail when grep succeeds; an
option's range reads back 0..1 whatever its element count; Resolume's clock overflows
a float, so nothing absolute crosses into GLSL (the tool's progress is Feed × dt in
double, Live's is Feed × (now − start) in double, and no shader sees a time at all);
a buffer holding state across frames must survive a resize (the latched field and cut
stay at the job raster and are never reallocated by one); `max( luma * a, a )` is 1
for every opaque pixel (Luma or Alpha is `a (0.35 + 0.65 luma)`).

---

## Defects found in my own checks

Every one of these made a check pass or fail for the wrong reason, and every one was
found by the check disagreeing with something else — a second raster, a negative
control, a CPU re-computation — not by reading it.

- **`--fillet` scanned the wrong half of the arc.** Rows from 1.5 px to r(1 − 1/√2)
  from the wall found four points. The steep half is from r(1 − 1/√2) to r.
- **`--fillet` fitted a free circle, which is ill-conditioned on a quarter arc.**
  Every boundary point lay within 0.05 px of the true circle and the fit said radius
  7.84 for 9: a bigger radius with the centre further out fits nearly as well, and
  the pixels' wiggle chose. A fillet is tangent to both walls, so its centre is R in
  from each and R is the one thing fitted. Printing the points' distances from the
  expected centre is what showed it.
- **`--fillet` had a 1.5 px wall exclusion and row/column scans** that starved the fit
  at 180p; it now reads 61 rays from the corner, 15° to 75°, bilinear.
- **`--scallop` read rows where the inner passes had already turned the corner.** A
  "ridge" 3 px too wide was the rectangle's inner loops, not a scallop. Rows are now
  at least span + 2r from the top and bottom walls.
- **`--feed` drew the pocket white,** so the revealed cut had green in it and the
  tool's centroid came out 44 px off. The pocket is red, found at threshold 0.1.
- **`--latch` pressed Restart after the resize,** when the new job's raster
  reallocated the cut anyway, so a Restart that kept the cut still passed. Its
  negative control caught it. Restart is now checked at the job's own raster.
- **`--slot`'s wide slot on the lattice passed by float noise** (237e218): drawn as
  the least integer over 2r + 2k, it came out 22 px at 320×180 because the Tool
  Diameter control's round trip leaves r at 8.99999, and the slot sat in the derived
  worst case, its sampled peak 9.000 against r. Found by reading the check's own
  print ("22 px > 2r + 2k = 22.00") against the rule it claimed. Now 2r + 2k + 1,
  half a pixel of peak over the worst case, as the full-raster fixture had.
- **The √2 story above:** a bound argued, not measured, and false at 1080p.

---

## Would this hold on another rasteriser, at another raster?

One line per check. Every tolerance is derived, not fitted; every geometry check
runs at 320×180 and 1280×720 in `verify.sh`, and v0.1.0's ran at 640×480, 333×187
and 1920×1080 by hand (`--distance` also once at 3840×2160). The v0.1.1 host checks
are recorded only at verify.sh's rasters. k is `kFieldScale`, 2: every check runs on
the field's lattice, and the checks that read the pocket's walls read them where
the lattice put them (`latticeEdge`, the majority rule derived in the harness).

| check | what it measures | tolerance and where it comes from | raster dependence |
| --- | --- | --- | --- |
| `--distance` square, frame | the plugin's field (R32F, read back, one value a texel) against Felzenszwalb–Huttenlocher's exact EDT of the mask REDUCED to the lattice by the plugin's rule, in job pixels | **6 ULP** of the texel distance, times k: GLSL 4.10 §4.7.1 gives sqrt as 1/inversesqrt, 2 + 2.5 ULP, plus one rounding of the half-texel subtraction; the squared distances are exact integers, and the scaling by 2 is exact; the frame's wall is a multiple of a half, exact | none: rectilinear nearest centres lie along rows and columns of the lattice |
| `--distance` disc, ring, star, blobs | the same | **√2 texels = √2 k = 2.83 px**: the flood's failure on a digitised boundary leaves a texel the seed of a neighbouring cell, and neighbouring boundary seeds are 8-neighbours on the lattice (triangle inequality). Holds only if the finish grows with the lattice (above) | the finish is 1/128 of the lattice's longest side; measured 0.14 / 0.29 / 0.30 / 0.53 texels (0.28 / 0.58 / 0.59 / 1.05 px) at 180p / 720p / 1080p / 4K |
| `--distance` constellation | the same, the known bad case | **√2 texels** with the prepass (measured exact); must exceed it without | four 2×2 blocks, flooded on 320×180 × 2^j texels, its own lattice, whatever raster is asked for (640×360 job pixels at a requested 320×180) |
| `--lattice` | the field's size, and its sign at every job pixel against the harness's own 2×2 majority of the mask, on odd walls, an outside speck and a one-pixel hairline | **exact**: ceil(W/2) × ceil(H/2) texels, 0 pixels of the wrong sign; and the fixture must discriminate (the job-raster mask disagrees with the reduced one at > 0 pixels: 823 at 180p, 3,301 at 720p), or a full-raster field could pass | the fixture is placed from the raster and forced odd at every size |
| `--fillet` | a circle tangent to both WORKING walls (in a pixel at 180p, where the square's edges are odd; unmoved at 720p) fitted to 61 ray crossings of the cut coverage (bilinear) | **1 px** on the radius (the spec), now at the pixel in the worst case: the corner's cut across a field TEXEL, a quarter of its diagonal (0.71 px; the bilinear corner of min(x, y) sits 0.59 px in) + Douglas–Peucker 0.2 + a crossing 0.09 = 0.997 — and in fact the corner is put back exactly, since `SharpenCorners` reaches a texel out. Each point within **0.5 px** of the fitted circle (a crossing read off a one-pixel ramp, clamped on one side, moves by less than the ramp's half-width) | rays from 15° to 75° stay 0.13 r clear of both walls, so no tap reaches the black outside at r ≥ 8 px (r = 9 at 180p) |
| `--slot` narrow | cut coverage past mouth + k/2 + one trace cell + r + 1 px, the whole slot | **exactly 0**: the lattice only narrows a slot, so w/2 < r still; the sampled field never exceeds the true one; a trace sample reads r or more only if a texel it interpolates does, and all of those are left of the mouth, so no sample from mouth + k/2 on does, and a crossing lands at most a cell further; the stamp's ramp ends at r + 0.5 | the trace cell (1 px up to 1280 wide) and the texel are in the margin |
| `--slot` wide | the working slot's centre row, mouth to within a pixel of its working end wall | coverage **≥ 0.5** everywhere: the sampled peak is low by up to k/2 for the walls (each moves in by up to k/2) and k/2 for the texel centres nearest the middle, so it is at least w/2 − k, and w keeps half a pixel of peak over that: w/2 − k ≥ r + ½, w = 2r + 2k + 1 (23 px at 180p, 77 at 720p). At k = 1 with only the texel's half pixel to lose, the same rule gives the 2r + 2 this check used to draw. Not "the least integer over 2r + 2k", which 237e218 used: 22 at 180p, over only by the control's float round trip (r = 8.99999), in the worst case exactly (9.000 against 8.99999); 9124b4f | w and r both scale with the height |
| `--scallop` s > 2r | uncut run widths between 0.5 crossings, rows beside the straight part of the working left wall | **0.25 px**: two crossings, each read off a one-pixel ramp with one sample possibly clamped, worst case a(a − ½)/(a + ½) = 0.086 px each; the field, the trace and the passes are exact on a straight wall (the field is linear there, and bilinear at quarter texels is exact, even in 8-bit weights); the lattice moves the wall and every pass with it, which a width does not see | rows chosen from r, the span and the working walls at each raster |
| `--scallop` s ≤ 2r | the least coverage from the working wall | **≥ 0.5 − 2^-11**: at s = 2r bands meet at exactly 0.5, and the cut buffer is R16F | none |
| `--feed` | the tool's displacement over one second on a straight pass, at 60 and 30 fps | **1e-9 of Feed**: positions and time are double; one float ULP would be 1e-7. Blind to the lattice, except that a pass must start on a corner, not a chamfer (the trap above) | none: Feed is in job heights |
| `--feed` picture | the tool's ring centroid in the frame against its position | **one texel**: a symmetric antialiased ring sampled at pixel centres | the ring width scales with the height |
| `--latch` restart | pixels cut one frame after Restart | **one frame's capsule**, 2(r + 1)·Feed·dt + π(r + 1)², a pixel of antialiasing all round | computed from the raster |
| `--latch` resize | every fully cut pixel's four successors at twice the raster | **≥ 0.5625 − 1/256**: bilinear at a quarter texel, the nearest texel weighs 0.75², less the filter's 8-bit weights | the check resizes to twice whatever raster it is given |
| `--march` circles (no GL) | traced points of a cone's levels against their circles | **cell²/(8ρ)**: linear interpolation of a distance along a cell edge, second derivative ≤ 1/ρ | a fixed grid; no GL |
| `--march` corners (no GL) | a rectangle's inset contour, every point and every corner | **one float ULP** of the largest sample (38.5: 3.8e-6): the grid is float | a fixed grid; no GL |
| `--exact` (no GL) | the reference EDT against brute force | **exact**, in doubles of integers | random small masks |
| `--clock` (v0.1.1) | the tool's timeline τ (`TauForTest`) frame to frame, 32 frames, a ms host and a seconds host from 88,113.55 s, Latch and Live, the unit voted (nothing declared), a 60 s step back at frame 20 and a 10 s jump at 26 | **1e-6 of a frame's step**: τ is double and a host time of ~1e8 ms has a double ULP of 1.5e-8 ms. Want Feed/fps a frame, 0 for the step back, Feed × 0.25 for the jump, and the job must outlast the run | none: clock arithmetic, no pixels |
| `--redraw` (v0.1.1) | 40 frames of the moving card drawn three times at one SetTime against drawn once: Live and Latch in Reveal, Live in Paths, the tool shown; Live's grabs and traces; 12 draws at one time | **exact**, float for float, and frame 39 must differ from 40 or the comparison sees nothing; grabs 40 (Live) or 1 (Latch) for 40 frames; 4 a frame for 12 draws (one, then every draw past 8). The cost of an instant is printed, not judged: the GPU is shared | its rasters; the guard is on host time, not pixels |
| `--alpha` (v0.1.1) | a keyed card (transparent, a white rectangle whose outer band fades to alpha 0.01 over 4% of the height, premultiplied) and its opaque twin, 20 frames, Depth 1, black stock, every mode, Invert off and on | over full transparency each channel ≤ alpha; the soft edge in Engrave, Paths and Bevel, tool hidden, alpha × the twin to **1e-5**; Outline over the soft edge covered by its alpha | premultiplied arithmetic; any rasteriser |
| `--glstate` (v0.1.1) | every item of state the passes touch set to a non-default before each ProcessOpenGL and read after, four frames each of Live in Paths and Latch in Engrave; the picture against a clean state's; InitGL with all of it dirty | **exact**: state is equal or it is not; pictures float for float | this driver only; state restoration is API, not raster |
| `--construct` (v0.1.1) | 50 constructions in a fresh process, `TOOLPATH_LOG_DIR` naming a folder that does not exist yet (with a quote in its name unless set; verify.sh runs both) | first **under 1 ms**; no folder made by any constructor; after InitGL the log there, saying the plugin loaded | none (GL only for the InitGL at the end) |
| repeat (verify.sh, v0.1.1) | `--frames 40` drawn once and `--repeat 3`, Latch and Live, against `--frames 39` | `cmp` of the PNGs: equal, and frame 39 different | 320×180 |

Deliberately NOT relied on: exact cancellation (`--distance` compares to 6 ULP, not
equality), a free circle fit on a short arc, the order in which a driver visits
fragments (the flood's ties keep the incumbent and its neighbours are visited in a
fixed order, so it is a pure function of the mask), implicit derivatives (the flood
and resolve use `texelFetch` and no derivatives).

What might still differ on another rasteriser: the bilinear filtering of the cut and
the field in the composite (8-bit sub-texel weights on some GPUs — the `--latch`
tolerance allows for it, and at the job's own raster every tap is at a texel centre);
the bilinear sampling of the lattice's field onto the trace grid (at and under 1280
wide every sample is at a quarter texel, weights 1/4 and 3/4, exact in 8 bits; above
it, arbitrary weights, which no check at those rasters is tight enough to see);
the stamp's quads cover whole pixels by their centres, which every conforming
rasteriser agrees on; `sqrt` within its stated ULPs. The GL checks have never run on a
software rasteriser: CI would run them there if its runner could make a 4.1 context.

---

## Negative controls and the mutation

`tptest --negative` runs eight, and `--perturb BITS` runs any check verbosely against
one. Each perturbs the *plugin* — a `Perturb` bit the shipped plugin carries at zero
— never the harness's expectation. The v0.1.1 host checks (`--clock`, `--redraw`,
`--alpha`, `--glstate`, `--construct`) have no bit of their own; where the traps
above give v0.1.0's figures, they are from runs against v0.1.0's code. At 320×180:

| perturbation | what fails |
| --- | --- |
| no 1+JFA prepass (the spec's) | `--distance`: the constellation 5.69 texels (11.4 px) out, bound √2 texels (11.6 texels, 23.2 px, at 720p) |
| a square tool (the spec's) | `--fillet`: the fitted radius 2.25 for r = 9, points 0.64 px off any circle |
| the first pass at r/2 | `--slot`: 2,208 pixels cut in a slot 2 px narrower than the tool |
| the stepover read in radii | `--scallop`: no ridges at 1.25, 1.5 or 2 diameters |
| Feed / 60 a frame, whatever dt | `--feed`: 45 px/s against 90 at 30 fps (right at 60) |
| a resize that re-grabs the job | `--latch`: 15,304 of 16,608 successors uncut, the job at the new raster |
| a Restart that keeps the cut | `--latch`: 4,468 pixels still cut after Restart, bound 434 |
| the field at the full raster (`kPerturbFullResField`) | `--lattice`, on both counts: the field 320×180 against 160×90, and 823 pixels of the wrong sign — the odd walls, the speck and the hairline (1280×720 against 640×360 and 3,301 at 720p) |

And `--negative-offline`, with no GL: the reference EDT with a city-block distance
fails `--exact`; crossings put at the nearer sample, and corners left as chords, each
fail `--march`.

### The mutation

One character of the shipped GLSL, on a clean committed tree (237e218): in the
resolve pass, `( centreDistance( p, s.xy ) - 0.5 ) * Scale` → `+ 0.5` (every inside
distance to stock one texel, 2 px, too long). Caught by `--distance` (the square
2.000 px out against 6 ULP) and `--fillet` (radius 2.25 for 9 at 320×180, 29.0 for
36 at 1280×720) at both rasters, and by `--slot` at 320×180 (the narrow slot's field
rose from 7 to 9 = r, and 2,206 pixels were cut). **Not** caught by `--slot` at
1280×720 (35 against r = 36), `--scallop` (widths do not see a uniform offset),
`--feed`, `--latch` or `--lattice` (the sign is unchanged), correctly; nor by the
frame, whose field is the wall term alone, which this line no longer touches. The
curved shapes passed too: a uniform texel is under √2 texels, which is why the
rectilinear shapes are held to the ULP. Reverted with `git checkout
source/Shaders.cpp`; the tree was clean before and after.

The first mutation, before the lattice, changed `min( toStock, float( wall ) ) -
0.5`, a line that no longer exists; it was caught by `--distance` (square and frame)
and `--fillet`.

---

## The browser demo

`demo/` is the page at **toolpath-demo.stoatworks-labs.com**, a static-assets Worker
(`wrangler.toml`, no build step). Added 2026-09-24, after 0.1.0, from galvo's page.

**This plugin is not only a shader, so the page is two things.** The GPU half is the
plugin's own GLSL: `kVersion` and the ten bodies in `Shaders.cpp` are copied into
`demo/plugin.js` unedited and assembled the way `assemble()` does it, and
`demo/tools/check_shaders.py` (run by `verify.sh`, step "demo") fails if a character
of any of the eleven pieces drifts — it also fails if Shaders.cpp grows a piece the
check does not list. The CPU half — `Path.cpp` whole, `Controls.cpp`, and
computeField's flood schedule, buildPath, stamp and ProcessOpenGL's Latch/Live from
`Toolpath.cpp` — is **ported to JavaScript function for function**, because without
it there is no toolpath to show. **Nothing checks that port but a reader.** Change
any of those and change `plugin.js` by hand to match; a wrong port shows up as a
toolpath subtly the wrong shape, which nobody will notice.

It was cross-checked once, when written: the exact R32F grid the page read back
(exposed on `window.__toolpath.telemetry.lastGrid` for this purpose) was fed to the
real `Path.cpp` in a scratch harness — `TraceLevels`, `SimplifyLoop( 0.2 )`, `Order`
— on three jobs (the default bars job, 18 levels; Inside Out at stepover 0.8, 4
levels; the spot clip, 12 levels). Loops, points before and after simplification,
path vertices, cut length, duration and the sum of every coordinate agreed
**bit-exactly** (default job: 24 loops, 126 vertices, 20958.721591144145 px of
cutting). Keys are uint64 in the C++ and doubles in JS, exact below 2^53; the
controls are rounded through `Math.fround` where the C++ computes in `float`, which
is what made the radius and stepover identical. The JS trace costs 12–46 ms on a
960×540 grid in node on the M4 Max; headless SwiftShader reports 1–4 s for
"readback and trace" because the software rasteriser's backlog lands on the
`readPixels` stall.

What the page does differently, each forced and each said on the page:

- **The readback.** The plugin reads the R32F trace grid as `GL_RED`/`GL_FLOAT`.
  WebGL2 guarantees only `RGBA`/`FLOAT`, so the page asks
  `IMPLEMENTATION_COLOR_READ_FORMAT` and reads RED when offered (headless Chrome's SwiftShader did)
  and four floats a sample otherwise. Same floats. Unlike galvo, nothing drops to
  RGBA8: toolpath reads floats, which WebGL2 can do, not bytes of a float target.
- **Needs** `EXT_color_buffer_float` (R16F and R32F targets, MAX blending into the
  R16F cut) and `OES_texture_float_linear` (the field is sampled bilinearly). The
  page refuses by name without either rather than rendering a flat field.
- **Restart** is FF_TYPE_EVENT; the kit has no event type, so it is a toggle the
  renderer releases (readout's pattern). **The clock** is the page's, in seconds, so
  readout's unit voting is not ported, and nor is v0.1.1's rebase at the switch; the
  0.25 s frame cap is, and from v0.1.1 so is Live's start moving by `step − dt`
  (a hidden tab's jump), by hand. **No repeat guard**: the page draws each frame
  once. **No audio caveat**:
  toolpath has no audio path. **The About block is absent**, as on every page.
- **The integer uniforms** go through `setInt` and the three ivec2 ones through
  `gl.uniform2i` directly — the kit's `set()` would upload a float and GL would refuse
  it silently.

Decided without asking: **the clip list starts on the 75% colour bars** (two clean
rectangular pockets, eight inside corners, every fillet visible at the default
Luma 0.5; the repository's own test card is not a kit clip and the kit is not edited
per repo). **The presets are the page's own** (the plugin has no Preset control; its
Arena presets, from v0.1.1, are Resolume's menu, not a control the page could
carry). **Latch is
kept faithful**: region controls and a clip switch do nothing until Restart, as in
the plugin, and the hints say so rather than the page re-grabbing behind the
operator's back. A **stats line** under the canvas reports passes, loops, cut length,
job time at this feed, progress and the readback-and-trace cost.

---

## Arena-native presets (v0.1.1)

Six presets in Resolume's own preset menu, written by the fleet kit
(`~/Projects/infrastructure/stoatworks-backend/resolume-presets/`) into
`Presets/Video Effects/SW Toolpath/`, under one ledger keyed `TP01`. Toolpath has
no Preset control, so all six are Arena-only: Brass Plate, Roughing Pass, CAM
Preview, Engraved, Neon Outline, Edge Glow.

- **`presets/arena.json` is written by hand**: there is no Preset table to generate
  it from and no `tools/arena_presets_table.py`. Values are what Arena's REST API
  shows: 0..1 for every slider (the units live in `Controls.cpp`; Tool Diameter
  0.5566 is 6% of the height, Stepover 0.6316 is 1.3 diameters, Feed 0.4896 is 0.6
  heights a second), choices by option NAME, booleans as true/false. A colour is
  three controls (`Stock Colour`, `Stock_Green`, `Stock_Blue`; `Path Colour`,
  `Path_Green`, `Path_Blue`). Every control a preset does not name is written at
  its default, so a preset is the same picture whatever the effect was doing.
- **Then `arena_presets.py build <worktree>`** writes `presets/arena/**.xml`, which
  `cmake/ArenaPresets.cmake` (`arena_presets_embed(toolpath_core … TP01)`) compiles
  in. Commit both: the build only embeds the XML. verify.sh's "Arena presets" step
  is `build . --check`, skipped loudly when the kit is missing (`ARENA_PRESETS_KIT`
  overrides the path).
- **`keep` (no preset touches them):** Detect On, Threshold, Invert and Smooth (they
  define the pocket from this clip, which is the operator's business), Mix, and
  Arena's Opacity. Restart is an event and the About block is text and buttons:
  never carried.
- **The looks.** The four machining presets use Latch; Neon Outline and Edge Glow
  use Live so the field follows the clip, at Live's cost (about 5–7 ms a frame).
  Picked over a running latched job, a machining preset re-plans it from the same
  field and carries on from the same point (the Tool controls' rule); only a switch
  to Latch re-grabs, so the docs tell the operator to press Restart. In Arena all
  six were listed, recalled exactly and drawn as stills, never watched moving.
- **Against a running Arena:** `harvest` rewrites `presets/arena-schema.json` (redo
  it when a control changes; take a control out of `keep` and `build` stops until
  you do); `check` and `shots`
  need Arena restarted on the new build, because it reads the preset folder once,
  at startup.
- **The install:** the constructor calls `installBundled( &presetLog )` once per
  process, only inside Arena or Avenue. It replaces only a preset it wrote and the
  user hasn't edited, and never deletes one, so a renamed or dropped preset stays on
  users' disks: keep the names stable once shipped. `STOATWORKS_ARENA_PRESETS=off`
  stops it. `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are
  vendored by the kit's `sync.sh`: fix the master, never here.
- **Names are file names.** Arena lists a preset without its commas, so `build`
  refuses one.

---

## Decisions taken without asking

- **Lengths in frame heights.** Tool Diameter 1–25% of the height, Feed 0.05–8
  heights a second: the look does not change with the composition's raster, and every
  check means the same thing at every raster. The spec's "Feed in px per second" is
  what `--feed` measures, in job pixels.
- **Stepover in tool diameters**, 0.1 to 2: CAM's own unit, and 1.0 is exactly where
  scallops begin.
- **The frame's edge is a wall.** An all-white clip is a pocket the size of the frame.
  The resolve pass adds it as an integer distance; the tracer's virtual ring of
  samples half a cell outside the grid carries the wall's own field.
- **The field's sign and offset.** Inside positive; half a pixel off the centre
  distance, so a straight wall is exactly where the field says.
- **The flood is 1 + JFA + a finish from 1/128 of the longest side** (above), on the
  working lattice. The spec's 1+JFA is the prepass; the finish is mine.
- **The field on a lattice of two job pixels a texel, at every raster**
  (`kFieldScale`, 2026-09-23, asked for so Live fits a 4K frame). Fixed, not capped at
  a height, so the verify rasters run the 4K code (the trap above). Two, not four:
  at two the 4K field is 2.9 ms and the CPU trace (4.7 ms) is already the larger
  share of Live, so four would save under 2 ms at 4K and double every lattice term in
  every tolerance; and at 320×180 a tool of r = 9 px is still 4.5 texels. The
  region is the threshold of each 2×2 block's MEAN (texelFetch, so the host's
  filtering never enters), which for a clean mask is "more than half the block", a
  tie going outside, so the pocket only ever shrinks onto the lattice. Smooth's
  sigma is converted to texels, and under 0.3 texels (0.6 px) no blur runs: the
  block mean is already that much smoothing. An odd raster's last texel overhangs
  the frame by a pixel; the frame's wall is measured on the job raster and the
  sample and composite passes map the job's 0..1 onto the lattice's (`FieldUV`), so
  nothing moves at 333×187. The cut, the trace grid, the tool and every length stay
  in job pixels.
- **`SharpenCorners` reaches a field texel out**, not only a trace cell, when the
  grid is sampled from a coarser field (`Levels::fieldTexel`).
- **One sample a pixel up to 1280 wide on the trace grid**, sampling the lattice's
  field bilinearly. At 1280×720 and under every sample is at a quarter texel;
  above, a sample covers 1.5 px (1080p) or 3 px (4K) and Live's trace stays near
  4.6 ms.
- **Simplify to 0.2 px**, and put corners back first.
- **Pocket by pocket.** Loops form a forest (a loop's parent is the loop one level out
  it lies nearest to); Outside In cuts a loop before its children, Inside Out after.
  The job starts at the loop nearest the frame's bottom-left corner.
- **Rapids at 4× feed, cutting nothing.** Feed is the cutting speed.
- **Latch** grabs the region on the first frame after InitGL, on Restart, and on
  switching to Latch — not on a clip retrigger, which an FFGL effect cannot see. A
  resize never re-grabs; the job's field and cut are sampled into the new raster.
  Changing Tool Diameter, Stepover or Strategy mid-job re-plans the path from the same
  field and carries on at the same place on the timeline.
- **Live** re-grabs every frame and cuts the current path's prefix, Feed × time since
  the sweep began, with a one-second hold on the finished part before it starts over.
- **Detect On defaults to Luma**, not tinsel's Luma or Alpha: `Threshold` then reads
  as a luma, which is what "the bright part is the pocket" means.
- **Reveal's stock is opaque** (alpha 1 where uncut); the other modes keep the clip's
  alpha, and Glow and Outline raise it where they draw. From v0.1.1 the marks (passes,
  rapids, the tool's ring) raise it too, going over the clip coverage and all, and
  light added on top of the clip (lit walls, the Paths tint, Bevel's highlight) is
  scaled by the alpha it lands on (the trap above). Glow stays additive.
- **Colour triples** (`Stock Colour`, `Path Colour`) as FF_TYPE_RED/GREEN/BLUE so a
  host can show a swatch, with ≤ 16-character member names.
- **Restart is an event** (FF_TYPE_EVENT): a press is remembered until the next frame.
- **No Preset control, no OpenFX** (not required for 0.1.0). From v0.1.1 there are six
  Arena-native presets in Resolume's own menu ("Arena-native presets (v0.1.1)" below).
  The browser demo came after the release; see "The browser demo" above.
- **Test hooks live in the shipped plugin** (the `Perturb` bits, the `...ForTest`
  readers), always inert: the negative controls must perturb the plugin, not the
  harness's expectation.
- **`StoatworksAbout.h`, `StoatworksAboutLinks.h`, `StoatworksAboutParams.h` and
  `ATTRIBUTIONS.md` come from stoatworks-backend's** `sync-about.py` and
  `sync-attributions.py`, run once the project was registered (b0e9687, before the
  release). They began as hand copies of rebate's. Edit them there, not here.
- **The commit trailer names the model that did the work** (`Claude Opus 5.5`), as the
  session's instructions asked, over the brief's.

---

## What is actually verified, and what is assumed

### Verified by measurement, on an M4 Max running macOS 26.4.1 (2026-09-23)

Every number is `tools/verify.sh` on this machine against a fresh universal Release
build, at 320×180 and 1280×720, with the same checks passing at 640×480, 333×187 and
1920×1080 by hand.

- **Distance**, on the lattice of two pixels, against the exact EDT of the reduced
  mask. Square and frame exact (max 1e-4 px at 1080p and 4K, inside 6 ULP). Disc,
  ring, star, blobs, max in px: 0.28 / 0 / 0.08 / 0 at 320×180; 0.58 / 0.06 / 0 /
  0.15 at 1280×720; 0.59 / 0.44 / 0.03 / 0.20 at 1920×1080; 1.05 / 0.68 / 0.17 / 0.22
  at 3840×2160 (once, by hand) — the worst 0.53 texels against √2. The constellation
  exact at every raster; without the prepass 5.69 texels (11.4 px, lattice 320×180),
  11.60 (23.2 px, 640×360), 23.4 (46.9 px, 1280×720 at 4K); plain JFA 18.5, 38.6,
  78.6 px. At the full raster, before the lattice, the curved maxima were 0 / 0.36 /
  0.47 / 0.91 px: in texels the lattice's are no worse, in pixels up to 1.05.
- **Lattice.** The field 160×90 at 320×180 and 640×360 at 1280×720 (and ceil(W/2) ×
  ceil(H/2) at 333×187), 0 pixels of the wrong sign, on fixtures where the
  full-raster mask disagrees at 823 and 3,301 pixels.
- **Fillet.** Radius 8.981 for 9 at 320×180 (walls a pixel in, on the lattice),
  36.002 for 36 at 1280×720, all four corners; every boundary point within 0.057 /
  0.064 px of the fitted circle — the same figures as at the full raster.
- **Slot.** 16 px against 2r = 18: 0 pixels cut over 138 px of slot; 23 px (2r + 2k + 1):
  its centre row cut throughout (least coverage 1.0). 70 and 77 against 72 at 720p,
  the same; 24, 53 and 113 px at 333×187, 640×480 and 1920×1080.
- **Scallop.** 1.25, 1.5 and 2 diameters: ridge widths within 0.086, 0.150, 0.008 px
  (180p) and 0.075, 0.150, 0.009 (720p) of s − 2r; 0.5 and 1.0 diameters: no ridge,
  least coverage 1.0 and 0.5996.
- **Feed.** 90.000000 px/s (180p) and 360.000000 (720p) for Feed = 0.5 heights a
  second, at 60 and 30 fps, error ≤ 6e-14; the ring's centroid within 0.011 / 0.048 px.
- **Latch.** 364 pixels cut a frame after Restart (bound 434) at 180p, 5,788 (bound
  6,077) at 720p; every fully cut pixel still cut after the resize (least 0.76 / 0.70).
- **Offline.** 29 names within 16 characters and unique; the reference EDT equal to
  brute force on 41,795 pixels; circles within 0.90 of the cell²/(8ρ) bound; corners
  within 2.7e-7 (bound 3.8e-6); both orders visit every loop once with rapids only
  between loops.
- **Negative controls.** All eight fail their check; all three offline ones too.
- **Mutation.** Caught by two checks at both rasters and a third at 320×180 (above).
- **No dead controls**, all 25, with the four About buttons skipped.
- **Every shader compiles** through `glslc`, all ten, as the plugin assembles them.
- **`--pipe`** returns exactly two frames for two and a half, refuses an unknown cue,
  and exits 1 on a closed stdout and on a reader that leaves.
- **The bundle** is universal, exports `_plugMain`, carries
  `com.stoatworks.ffgl.toolpath`, ad-hoc signs, and `oxbow` reports `SW Toolpath` /
  `TP01` / `effect` and renders 120 frames through `plugMain`.
- **Render cost** at the defaults on the test card, best of three runs of 60 frames
  after a warm-up, `glFinish` both sides, on a shared GPU — one run of
  `build-universal/tptest --bench-4k --frames 60` after `verify.sh` passed, the
  field on its lattice:

  | | Latch ms | Live ms | the field ms | trace + order ms (CPU) |
  | --- | --- | --- | --- | --- |
  | 1280×720 | 0.08 | 6.5 | 1.8 | 4.6 |
  | 1920×1080 | 0.12 | 7.3 | 2.6 | 4.5 |
  | 3840×2160 | 0.16 | **9.0** | **2.9** | 4.7 |

  Before, with the field at the full raster (b58aa2f, the same machine, earlier the
  same day): Live 7.0 / 7.4 / **16.2**, the field 1.8 / 2.3 / **10.8**. So at 4K the
  field is 3.7× cheaper and Live 1.8×; at 720p and 1080p nothing measurable changed
  (the 1080p field read 2.6 against 2.3, within what a shared GPU moves between
  runs). The field is timed inside the plugin with `glFinish` on both sides; the
  trace includes the readback stall. A Latch job pays both once, when it is
  grabbed. These are the cost of one draw; before v0.1.1 Resolume's repeat draws
  made Live pay them two or more times an instant.

### Added for v0.1.1, on the same Mac

- **`tools/verify.sh` passes** from a fresh universal build: the geometry loop is now
  12 checks at each raster (`clock redraw alpha glstate` added before `negative`),
  then the `construct` step (a quoted log folder and a plain one), the `repeat` step
  (Latch and Live), the oxbow host step (`SW Toolpath` / `TP01` / `effect`, selftest
  through `plugMain`) and the "Arena presets" step.
- **Repeat draws.** `--redraw`: 40 grabs and 40 traces for 40 frames drawn three
  times (v0.1.0: 120 grabs); the pictures float for float; an instant at 720p 5.3 ms
  drawn three times (v0.1.0: 14.4).
- **Clock, GL state, keyed clips, the constructor:** `--clock`, `--glstate`,
  `--alpha` and `--construct` pass as the table above says. Opaque output: one 8-bit
  value on one pixel of the card moved (GLSL rounding).
- **In Arena 7.29 on macOS:** Toolpath loaded, and every one of the six Arena presets
  is listed and recalls exactly through the REST API (`arena_presets.py check`). Each
  was drawn there as a still on a test picture (`arena_presets.py shots`); none was
  checked moving. Nothing else was looked at in Arena.

### Assumed, or not done

- ☠️ **On macOS, Resolume has only checked the presets** (v0.1.1, Arena 7.29: listed,
  recalled exactly, drawn as stills). Everything else there was compiled, rendered
  and measured offline against the real plugin class in a headless CGL context,
  plus an `oxbow` load. The repeat guard, the clock rebase, `HostGLState`, the quiet
  constructor and the premultiplied composite are proven by the harness against
  what Arena 7.29 does, not watched in Arena.
- **Never seen on footage.** Every picture is the synthetic card. A thresholded clip
  of real video is a mask full of specks; each speck is a pocket or an island, and
  the ordering's cost (loops squared, capped) and the look are unjudged there.
- **The √2-texel bound is an argument from the failure mechanism, checked to 4K**
  (a lattice of 1920×1080). JFA has no proven bound; at 8K the finish grows again,
  but that raster was never run.
- **Live at 4K costs 9.0 ms a draw**, a little over half a 60 fps frame, of which the
  CPU trace is 4.7. Before v0.1.1 that was paid on every draw, two or more times an
  instant in Resolume; now once an instant, and a repeat is the composite alone.
  Whether Resolume, compositing its own layers, leaves that much of a frame is
  unmeasured.
- **The lattice's look is unjudged.** Two-pixel steps in the region, and a one-pixel
  line in the clip that never becomes a pocket, are measured, not seen on footage.
- **The trace at 1080p and 4K** is on a grid 1.5 and 3 px a sample; every check ran at
  or under 1280 wide, where it is one sample a pixel, except by hand at 1920×1080.
- **The clock-unit voting** is readout's, which has met Arena; this plugin's has met
  it in the Windows fleet gate (below), and v0.1.1's ran unobserved in Arena 7.29 on
  macOS while the presets were checked. The v0.1.1 rebase at the switch is proven by
  `--clock` with Arena's millisecond clock simulated, not watched in Arena.
- **Windows has only met Arena on software rendering**: v0.1.0's CI build in the
  fleet gate on win-lab (Arena 7.27.1, llvmpipe). See the README's status. v0.1.1 on
  Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
- **No OpenFX port.** Not required for 0.1.0.
- **The browser demo's CPU half is a port** that only a reader checks; `verify.sh`
  checks the demo's shader copies, not the port. Cross-checked once, 2026-09-24,
  bit-exact against `Path.cpp` on three grids; not re-checked since. v0.1.1 changed
  the port's Live clock by hand (Live's start moves by `step − dt`, as in the
  plugin), and nothing checks that either; the composite's alpha changes are shader
  text, so `check_shaders.py` covers them.
- **Nothing has been through a show.**

---

## Open questions

- **Should the trace follow the lattice?** The field now costs 2.9 ms at 4K and the
  CPU trace 4.7; the trace grid samples the lattice's field onto one sample a job
  pixel up to 1280 wide, which at 720p is four samples a texel. Tracing on the
  lattice itself would quarter the CPU work at and under 1280 wide, at the price of
  re-deriving `--slot`'s and `--fillet`'s cell terms again. (The field's own
  fraction was the question here; it is answered above: two, at every raster.)
- **Should there be a finishing pass along the medial axis?** Real CAM adds one, and
  it would remove the centre islands; it is a skeleton, which the flood's seeds could
  give (where the nearest outside seeds of neighbours disagree).
- **Should rapids be drawn in Reveal?** They cut nothing, so they are invisible there;
  a tool that visibly lifts and flies would read better.
- **Should Latch re-grab on a clip retrigger?** An effect cannot see one; a sudden
  change in the region (a threshold on the mask's difference) could stand in.
- **Is Live's one-second hold right?** The sweep restarts whenever it finishes, and a
  changing clip changes the path's length under it.

---

## Siblings

- **tinsel** — Detect On, `PassBuffer`'s idea, `sweep.py`, and the fleet's trap list.
- **galvo** — edges traced into ordered paths and driven along them at a physical rate.
- **rebate** — the harness, `--pipe`, `verify.sh`, the negative-control pattern, the
  About hand copies and the "Would this hold" table.
- **slowscan** — `--offline`, `--allow-no-gl` and the CI that knows the runner has no GL.
- **bassalt** — colour triples as consecutive red, green, blue parameters.
- **oxbow** — `oxbow probe` and `oxbow selftest` are what load this bundle as a host.
