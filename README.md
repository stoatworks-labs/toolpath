# toolpath

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. On macOS, Resolume has only checked
> v0.1.1's presets: in Arena 7.29 it loads, all six are listed and each recalls exactly through
> Arena's REST API, and each was drawn there as a still, never watched moving. On Windows, v0.1.0
> passed the fleet's Arena checks; v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none. On macOS it's also loaded
> by [oxbow](https://github.com/stoatworks-labs/oxbow), which is a proper FFGL host but isn't
> Resolume. The machining is measured rather than taken on trust. An offline harness drives the
> real plugin class in a headless GL context and reads each claim back out of the plugin's own
> field or out of the picture: how close the distance field is, fillets whose radius reads back
> within 0.02 px of the tool's, slots too narrow to enter, the ridges a big stepover leaves, and
> the feed rate. Eight negative controls show each check can fail. The numbers are under
> [Status](#status).

CNC pocketing from a distance field, as an FFGL effect for
[Resolume](https://resolume.com) Arena and Avenue. It takes the bright part of your clip as a
pocket and machines it out the way a router would, pass after pass, with the tool working its
way round and the cut it leaves behind. It's stuck with everything a real router is stuck with,
too: round inside corners, slots too narrow to get into, and ridges of stock if you get greedy
with the stepover.

![A test card machined as pockets and lit as recesses: a rectangle with a slot off it cut in concentric rectangular passes with ridges of stock between them, the narrower slot beside it left uncut, an L, an orange disc and a ring cut in concentric rings, and the tool's outline at work on the ring](docs/hero.png)

<sub>One frame rendered by `tptest`, the offline harness, rather than captured from
Resolume. Engrave mode, with the stepover at 1.3 tool diameters so the ridges show,
six and a half seconds into the job.</sub>

<!-- downloads:start -->

## Download

**[v0.1.0](https://github.com/stoatworks-labs/toolpath/releases/tag/v0.1.0)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`toolpath-0.1.0-macos-universal.dmg`](https://github.com/stoatworks-labs/toolpath/releases/download/v0.1.0/toolpath-0.1.0-macos-universal.dmg) | 255 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`toolpath-macos-universal.zip`](https://github.com/stoatworks-labs/toolpath/releases/latest/download/toolpath-macos-universal.zip) | 215 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`toolpath-0.1.0-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/toolpath/releases/download/v0.1.0/toolpath-0.1.0-windows-x86_64-setup.exe) | 236 KB |
| x64 · .zip archive | [`toolpath-windows-x86_64.zip`](https://github.com/stoatworks-labs/toolpath/releases/latest/download/toolpath-windows-x86_64.zip) | 131 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/toolpath/releases](https://github.com/stoatworks-labs/toolpath/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## The one idea

A CNC router clears a pocket with a round tool. The tool's centre can only go
where the whole disc fits, and what it takes away is everywhere the disc has been
(in morphology terms, the pocket *opened* by a disc of the tool's radius). The path
that does it is a set of offset contours of the pocket, which are the level sets of
its *distance field* at r, r + s, r + 2s … for tool radius r and stepover s.

So one distance field is the whole CAM job. The bright part of the clip is the
pocket, and its field comes from jump flooding on the GPU. The CPU traces the
offset levels into ordered paths, and a tool runs along them at a feed rate,
stamping its disc into a cut buffer that persists. The cut buffer is the finished
part.

![The same card as a CAM preview: every offset pass drawn as a cyan line, the rapids between pockets as faint straight lines, the tool's ring on the ring pocket, and the cut so far tinted](docs/paths.png)

<sub>`Mode: Paths` shows the job itself: every pass, the rapids between pockets and
the tool.</sub>

## What falls out

None of this is drawn in. It's the geometry doing what geometry does:

- **Inside corners keep a fillet of exactly the tool's radius.** The first pass
  runs r in from each wall and meets itself at a corner r in from both, and the
  disc there reaches a quarter circle of radius r and no further.
- **A slot narrower than the tool is never entered.** Inside a slot w wide the
  field never exceeds w/2, so where w < 2r there's no level r to trace.
- **A stepover wider than the tool leaves scallops.** Each pass cuts a band 2r
  wide; past s = 2r the bands stop touching and ridges of stock s − 2r wide stand
  between them.
- **A big pocket takes longer than a small one.** The tool moves at `Feed`, and a
  big pocket is more path.

The same field also gives you a glow, a bevel and an outline at a distance for
free, under `Mode: Field`.

### The honest limit

The pocket is a threshold of the picture taken on a lattice of two pixels a
texel: a texel counts as pocket when more than half of its 2×2 block is. So its
walls are two-pixel steps, a wall that falls half way across a block moves a pixel
in (never out), and anything narrower than the lattice, like a one-pixel line or a
single pixel, isn't seen at all. The field is measured between texel centres, and
the flood isn't an exact distance transform: it's exact on straight walls and
within √2 texels (2.83 px) on curves. Working on that lattice rather than the full
raster is what takes Live at 4K from 16 ms a frame to 9. The trace runs on a grid
of at most 1280 samples across, so above 1280 wide a pass is placed to within one
sample of a coarser grid.

There's one tool and one depth, with no ramping or plunging, no
climb-or-conventional choice and no finishing pass along the medial axis. So a
pocket whose last pass falls short of its middle keeps an island there, as a real
job would without a cleanup pass.

[![Toolpath — CNC pocketing from a distance field, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=awPH12ObwPU)

*[Watch it](https://www.youtube.com/watch?v=awPH12ObwPU) (51 seconds): Latch
clearing a clip's bright shapes outside in, Paths drawing every offset pass and the
rapids, a stepover past the tool's diameter leaving ridges of stock, Engrave with its
light turning, Field drawing the distance itself, and Live following the clip with
limbs narrower than the tool left uncut. It's all the plugin's own output. An FFGL
plugin doesn't have a window to film, so the footage comes from this repo's offline
harness (`tptest --pipe`, driven by a cue sheet) rather than a screen, and the clips
are Resolume's bundled demo media.*

## Controls

| Group | |
| --- | --- |
| **Region** | Detect On (Luma, Alpha, Chroma, Luma or Alpha), Threshold, Invert, Smooth (a blur before the threshold). |
| **Tool** | Tool Diameter (1–25% of the frame height), Stepover (0.1–2 tool diameters), Strategy (Outside In, Inside Out), Feed (0.05–8 frame heights a second), Restart, Geometry (Latch: grab the region once and machine it; Live: follow the clip and re-cut every frame). |
| **Render** | Mode (Reveal, Engrave, Paths, Field), Stock Colour, Depth, Light Angle, Path Colour, Show Tool. |
| **Field** | Field Mode (Glow, Bevel, Outline), Distance, Width, Falloff. |
| **Output** | Mix. |

The defaults grab the bright part of the clip once and clear it outside in, with a
tool 4% of the frame high at a 45% stepover, moving 0.6 frame heights a second
through aluminium-grey stock. `Restart` grabs the clip again and starts a new job.

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu (the dropdown at the top of the effect's
panel) has six for SW Toolpath. Toolpath has no Preset control, so all six are
Arena-only:

- **Brass Plate**: brass stock, cleared inside out with a 6% tool, the cut a
  little deeper than the default, the tool shown.
- **Roughing Pass**: a big 8% tool at a stepover of 1.3 diameters, so ridges of
  stock stand between the passes, fed fast.
- **CAM Preview**: Paths, every pass in cyan at a stepover of 0.8 diameters, the
  tool shown.
- **Engraved**: Engrave with a fine 3% tool, cut deep and fast, the tool hidden.
- **Neon Outline**: Field's Outline in magenta, a thin line 2% of the frame out
  from the shape.
- **Edge Glow**: Field's Glow in orange, wide and soft, straight off the shape's
  edge.

`presets/arena.json` has the exact names and values, and [Controls](#controls) and
the [user guide](docs/USER-GUIDE.md) say what those values do. The four machining
looks use Latch, so they cut the clip as it was when the job was grabbed; picked
over a latched job, one re-plans it and carries on, so press Restart to start
afresh on what's there now. The two Field looks use Live, so they follow the clip,
and Live costs about 5–7 ms a frame.

There's nothing to install: the first time Arena or Avenue loads Toolpath, it
writes them into `Documents/Resolume Arena/Presets/Video Effects/SW Toolpath/`
(Avenue's own folders in Avenue) before Resolume reads that folder. Loaded anywhere
but Resolume, it writes nothing. No preset touches the Region group (Detect On,
Threshold, Invert, Smooth), which is what makes the pocket out of your clip, or Mix,
or Arena's Opacity; every other control a preset doesn't name goes back to its
default. Toolpath only replaces a preset it wrote and you haven't changed: edit one
and yours stays, delete one and it stays gone. Delete the `SW Toolpath` folder to
get them all back, or set `STOATWORKS_ARENA_PRESETS=off` to stop it writing
anything.

## Status

**v0.1.1, and still early days.** v0.1.0 came out on 23 September 2026. v0.1.1
adds the presets above, and:

- Live is much lighter in Resolume. Resolume draws each frame more than once, for
  its preview, its output and its thumbnails, and Live grabbed the clip, worked out
  the field and traced the job again on every one of those draws. The picture was
  already right; the cost was two or three times what it needed to be. Live now does
  its work once a frame: in the harness, a 720p frame drawn three times came down
  from 14.4 ms to 5.3 ms.
- No leap as the clip starts. A few frames in, the plugin switches from its own
  clock to Resolume's, and the tool leapt a quarter of a second ahead there. And in
  Live a jump in Resolume's time threw the cut forward or back by the whole jump.
  Now Live moves on exactly as Latch does: a step back holds the tool where it is,
  and a jump forward moves it a quarter of a second at most.
- Keyed and transparent clips. Engrave, Paths, Field's Bevel, and Reveal with
  Invert no longer paint light into transparent parts of the clip, which Resolume
  added to the layer below as a haze, and a soft edge is lit in proportion to its
  alpha. The passes, the rapids, the tool's ring and Field's Outline are solid over
  transparency, where before they were colour with nothing under it. Glow still adds
  light, as it should. Opaque clips look the same (one 8-bit value on one pixel of
  the test card moved: GLSL rounding).
- Toolpath hands Resolume's graphics state back as it found it, and whatever
  Resolume leaves switched on no longer reaches its passes.
- Adding the effect is quicker: creating it no longer runs a shell command (3 to
  4.5 ms), which also failed outright if your home folder's name had an apostrophe
  in it, so nothing was ever logged.

**macOS, v0.1.1 in Resolume Arena 7.29**: Resolume has only checked the presets.
Toolpath loaded, and every one of the six presets is listed under SW Toolpath and
recalls exactly the values `presets/arena.json` asks for, read back through Arena's
REST API. Each was drawn there as a still on a test picture; none was watched
moving, so the fixes above are proven by the harness, not in Resolume.

### Measured offline, on macOS

`tools/verify.sh` passes on my Mac (M4 Max, macOS 26.4.1) against a fresh
universal Release build, running every geometry check at two rasters, 320×180 and
1280×720. v0.1.0's checks also passed at 640×480, 333×187 and 1920×1080, and
`--distance` at 3840×2160. Here's what that shows, in numbers:

| check | result |
| --- | --- |
| `--distance` | against an exact EDT of the mask on the field's lattice (two pixels a texel): a square and the bare frame **exact** (6 ULP); a disc, ring, star and blobs within **0.58 px** at 720p, **0.59** at 1080p, **1.05** at 4K (0.53 texels), against a bound of √2 texels, 2.83 px; the known bad case, four one-texel islands, **exact** — and **23 px** out without the 1+JFA prepass |
| `--lattice` | the field is half the raster each way, and its sign at every pixel is the 2×2 majority's, on a fixture where the full-raster mask differs at 823 pixels (320×180) and 3,301 (1280×720) |
| `--fillet` | a square pocket's four inside corners: fillet radius **8.981** for r = 9 (320×180) and **36.002** for r = 36 (1280×720), every boundary point within 0.06 px of that circle |
| `--slot` | a slot 2 px narrower than the tool: **0** pixels cut beyond the tool's reach from its mouth; 5 px wider (the lattice can take 2 px off its peak, and half a pixel is kept over that): its centre row cut from mouth to end |
| `--scallop` | at stepovers of 1.25, 1.5 and 2 diameters the ridges are s − 2r wide to within **0.15 px** (tolerance 0.25); at 0.5 and exactly 1 diameter there are none |
| `--feed` | **90.000000 px/s** for Feed = 90 px/s, at 60 and at 30 fps, error 1e-14; the tool's ring in the picture within 0.05 px of where the tool is |
| `--latch` | Restart leaves one frame's cut (364 pixels against a bound of 434); a resize to twice the raster keeps every fully cut pixel cut |
| `--clock` | from v0.1.1: a host clock in milliseconds, as Resolume sends it, and one in seconds, both starting 88,113.55 s in and voted on. Every frame moves the tool by exactly Feed × dt, across the switch to the host's clock too, in Latch and in Live; a 60 s step back moves it by 0 and a 10 s jump by the quarter-second clamp, Live as Latch. Worst off: 2.3e-9 px. On v0.1.0's code the switch frame moved the tool 22.5 px where 1.5 was due, and Live's jump 901.5 px for 22.5 |
| `--redraw` | from v0.1.1: 40 frames each drawn three times at one host time, as Resolume draws its preview, output and thumbnails, are the same picture, float for float, as drawn once (Live and Latch in Reveal, Live in Paths); Live grabs and traces the clip **40** times for those 40 frames, where v0.1.0 did it **120** times. A clock that stops still counts: past eight draws at one time every draw is a frame again |
| `--alpha` | from v0.1.1: over a premultiplied keyed clip, no pixel the clip leaves transparent carries colour its alpha doesn't cover, in every mode, Invert off and on; a soft edge is its alpha times the opaque clip's picture, to 1e-5; Outline goes over a soft edge, coverage and all |
| `--glstate` | from v0.1.1: a host that leaves blending, a depth test, a scissor, culling, four texture units, a program, a vertex array, buffers, pixel buffers, alignments, row lengths, a clear colour and a separate read framebuffer set gets every one of them back on every frame, and the picture is identical to one drawn from a clean state (Live in Paths, Latch in Engrave, and InitGL) |
| `--construct` | from v0.1.1: 50 constructions in a fresh process, the first **11–13 µs** (budget 1 ms), no log folder made by any of them; after InitGL the log is there, through a folder name with a quote in it and one without. v0.1.0's first constructor ran a shell, 3.2–4.5 ms |
| repeat | from v0.1.1, in `verify.sh`: 40 frames drawn once and three times an instant are the same PNG, Latch and Live, and frame 39 differs |
| `--negative` | eight perturbed plugins — no prepass, a square tool, the first pass at r/2, the stepover read in radii, a feed per frame, a resize that re-grabs, a Restart that keeps the cut, the field at the full raster — each **fails** its check. The v0.1.1 host checks above have no perturbed plugin of their own; where a row gives v0.1.0's figure, it's from a run against v0.1.0's code |
| mutation | one character of the shipped GLSL (`- 0.5` → `+ 0.5` in the field's resolve pass) was caught by `--distance`, `--fillet` and (at 320×180) `--slot`, then reverted |
| `--offline` | the parameter names, the reference EDT against brute force (0 of 41,795 pixels disagree), the tracer on analytic fields and its two negative controls, with no GL |
| `tools/sweep.py` | all **25** controls measurably change the picture |
| shaders | all 10, as the plugin assembles them, compile through `glslc` |
| `--pipe` | 2.5 frames in, exactly 2 out; an unknown cue refused; a closed stdout and a reader that leaves both exit 1 |
| the bundle | universal (`x86_64 arm64`), exports `plugMain`, ad-hoc signs; `oxbow` reports `SW Toolpath` / `TP01` / `effect` and renders 120 frames through `plugMain` |
| Arena presets | from v0.1.1: the preset XML compiled into the plugin is what `presets/arena.json` says |

Render cost at the defaults on the test card, best of three runs of 60 frames
after a warm-up, `glFinish` both sides, on a GPU that was busy with other things
too. It's one run of `tptest --bench-4k`, with the field on its lattice of two
pixels a texel:

| | Latch | Live | the field | trace and order (CPU) |
| --- | --- | --- | --- | --- |
| 1280×720 | 0.08 ms | 6.5 ms | 1.8 ms | 4.6 ms |
| 1920×1080 | 0.12 ms | 7.3 ms | 2.6 ms | 4.5 ms |
| 3840×2160 | 0.16 ms | **9.0 ms** | **2.9 ms** | 4.7 ms |

With the field at the full raster, earlier the same day, Live took 7.0, 7.4 and
16.2 ms and the field 1.8, 2.3 and 10.8 ms. Latch pays for the field and the
trace once, when a job is grabbed, and after that a frame is a few capsules and a
composite. Live pays for both every frame. At 4K that used to be the whole of a
60 fps frame and is now a little over half of one. At 720p and 1080p the lattice
buys nothing measurable (the field there costs twenty-odd passes, not their
pixels), and the CPU trace is now the bigger share of Live at every raster. These
are macOS figures only.

They're the cost of one draw. Before v0.1.1, Resolume paid Live's cost on every draw
it made of a frame, two or more times a frame, so Live at 4K could take more than a
whole 60 fps frame there. From v0.1.1 Live does its work once a frame, and every
other draw of that frame only composites the picture again.

### Not established

On macOS, **Resolume has only checked v0.1.1's presets** (above). Everything else
was compiled, rendered and measured offline against the real plugin class in a
headless CGL context, plus an `oxbow` load. I haven't tested how 25 controls in
five groups look in Arena's inspector, what Resolume's clock does to Latch across
a clip retrigger, or whether a Live job at 4K keeps up inside Resolume's own
frame. The look has only been seen on footage through the harness, on Resolume's
bundled demo clips for the video above; every measurement is on synthetic images.

On Windows, v0.1.0's CI build passed the fleet Arena gate 9 of 9 on win-lab
(Resolume Arena 7.27.1, Mesa llvmpipe, no GPU, 2026-09-24): it loads from Extra
Effects, registers as `SW Toolpath` / `TP01` / effect, all 31 host controls match
the declaration, it renders, and Arena's log stays clean. Some controls were
inconclusive at the gate's thumbnail size, a different set in each of two runs,
and `tools/sweep.py` proves every one of them live. Software rendering says
nothing about a GPU or about speed. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.

There's no OpenFX port, as it wasn't in scope for 0.1.0. The
[user guide](https://stoatworks-labs.com/software/toolpath/guide/) is on the website. The
[browser demo](https://toolpath-demo.stoatworks-labs.com/) runs the plugin's own
shaders, but its tracer and path planner are a hand port to JavaScript, and
nothing checks a port except somebody reading it.

## Build

You'll need CMake 3.15+, a C++17 compiler and the FFGL SDK submodule.

```bash
git clone --recursive https://github.com/stoatworks-labs/toolpath
cd toolpath
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
cmake --install build     # into ~/Documents/Resolume Arena/Extra Effects
```

macOS builds are universal (Apple Silicon + Intel) by default. Add
`-DCMAKE_OSX_ARCHITECTURES=arm64` for a quicker dev build. Windows needs GLEW via vcpkg.

## Building and testing

The offline harness renders the plugin class itself, headless, on a synthetic
60 fps clock:

```bash
./build/tptest --out /tmp/frame.png --size 1920x1080   # the test card
./build/tptest --list                                  # every control, kind and default
./build/tptest --distance --fillet --slot              # each claim, measured
./build/tptest --scallop --feed --latch --lattice
./build/tptest --clock --redraw                        # Resolume's clock; each instant drawn three times
./build/tptest --alpha --glstate                       # keyed clips; the host's GL state handed back
./build/tptest --construct                             # creating it takes microseconds (run it alone)
./build/tptest --frames 40 --repeat 3 --out /tmp/r.png # any render, each frame drawn three times
./build/tptest --negative                              # and the checks can fail
./build/tptest --offline                               # the checks that need no GL
./build/tptest --bench                                 # 720p and 1080p, Latch and Live (--bench-4k: once)
python3 tools/sweep.py                                 # no control is silently dead
tools/verify.sh                                        # all of it, on a fresh universal build
```

Every check takes `--size`, so run it at 320×180 as well as whatever raster you
care about. Footage goes through the plugin's own shaders with `--pipe`, in the
fleet's frame format:

```bash
ffmpeg -i in.mov -f rawvideo -pix_fmt rgba - \
  | ./build/tptest --pipe --size 1920x1080 --script cues.txt \
  | ffmpeg -f rawvideo -pix_fmt rgba -s 1920x1080 -i - out.mov
```

The presets in Resolume's menu are written by hand in `presets/arena.json`.
`arena_presets.py build .`, from the fleet's preset kit
(stoatworks-backend/resolume-presets), turns that into the XML under
`presets/arena/`, which is committed and compiled into the plugin, and
`tools/verify.sh` checks it's current.

See [`CLAUDE.md`](CLAUDE.md) for the full command reference and
[`AGENTS.md`](AGENTS.md) for the geometry and the traps.

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT — see [LICENSE](LICENSE).
