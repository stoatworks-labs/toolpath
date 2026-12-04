# toolpath

CNC pocketing from a distance field, as an FFGL **effect** for Resolume Arena/Avenue.
C++/GLSL, CMake MODULE → universal `.bundle` (macOS) + Windows `.dll`. MIT.

Read `AGENTS.md` before changing the flood, the tracer, the ordering, the tool's clock,
or any check's tolerance.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Universal (what ships): `cmake -B build-universal -DCMAKE_BUILD_TYPE=Release`
- Build: `cmake --build build --parallel`
- Install into Arena: `cmake --install build` — **not run from a session**, it writes
  into `~/Documents/Resolume Arena/Extra Effects`
- Render a frame offline: `./build/tptest --out /tmp/f.png --size 1920x1080 --frames 240`
- Set anything by name: `--set "Mode=2" --set "Stepover=0.63" --set "Geometry=1"`
  (0..1 for sliders, the element index for options)
- Press an event before a frame: `--press "Restart@45"`
- List parameters, kinds, defaults and ranges: `./build/tptest --list`
- Other sources: `--source white`, `--source black` (default: the test card)
- The exact GLSL the plugin compiles: `./build/tptest --dump-shaders DIR`
- Footage through the real shaders — **`--pipe`**, raw RGBA frames in, raw RGBA frames
  out, with `--size WxH`, `--fps N` (frame n is clocked at n / fps) and an optional
  `--script` of `frame Parameter Name value` cues, linearly interpolated between
  cues (an event such as Restart is pressed on the frame its cue rises through 0.5);
  a cue naming no parameter is refused with exit 2, a partial frame at the end of
  stdin ends the stream cleanly, a failed render or a closed stdout (or a reader that
  leaves) exits 1:
  `ffmpeg … -f rawvideo -pix_fmt rgba - | ./build/tptest --pipe --size 1920x1080 [--script cues.txt] | ffmpeg …`

## Verify
- Everything: `tools/verify.sh` (fresh universal build + glslc + the demo's shader
  copies + the no-GL checks + 12 GL checks at 320x180 AND 1280x720 + construct +
  repeat + --pipe + the sweep + a bench + the bundle + `oxbow probe`/`selftest` +
  the Arena presets)
- The shaders alone: `tools/check-shaders.sh build/tptest` (needs `brew install shaderc`)
- The field is an exact EDT of its lattice (6 ULP straight, √2 texels curved):
  `./build/tptest --distance`
- The field IS on the working lattice (size, and sign at every pixel):
  `./build/tptest --lattice`
- Inside corners keep a fillet of radius r: `./build/tptest --fillet`
- A slot under 2r never entered, over 2r cut: `./build/tptest --slot`
- Ridges s − 2r past s = 2r, none below: `./build/tptest --scallop`
- Feed px of path a second, at 60 and 30 fps: `./build/tptest --feed`
- Restart clears the part; a resize keeps it: `./build/tptest --latch`
- The host's habits (Arena 7.29), GL, all in verify.sh's geometry loop at both rasters:
  `--clock` (a ms host and a seconds one from 88,113.55 s, unit voted, steady clock in
  lockstep: τ moves by Feed × dt every frame across the switch, Live as Latch through a
  60 s step back and a 10 s jump), `--redraw` (three draws an instant = one, float for
  float; Live grabs and traces once an instant; past 8 repeats every draw counts),
  `--alpha` (a premultiplied keyed card and its opaque twin: nothing lights a
  transparent pixel, a soft edge is alpha × the twin), `--glstate` (every bit of host
  state the passes touch dirtied before each frame: all handed back, picture unchanged;
  InitGL too)
- `--construct`, **run alone** (it times the process's first constructor): 50
  constructions, the first under 1 ms, no log folder; the log there after InitGL.
  `TOOLPATH_LOG_DIR` names the folder (main makes one with a quote in it otherwise);
  verify.sh runs both
- `--repeat N` (any render mode) draws every frame N times at one SetTime. verify.sh's
  "repeat" step: `--frames 40` once and `--repeat 3`, Latch and Live, `cmp`'d, and
  frame 39 must differ
- The checks can fail: `./build/tptest --negative` (eight, unchanged; the v0.1.1 host
  checks have no bit of their own); one perturbation verbosely:
  `./build/tptest --perturb BITS --fillet` (bits in `Toolpath.h`)
- Everything with no GL (what CI runs): `./build/tptest --offline` (`--names`,
  `--exact`, `--march`, `--negative-offline`)
- On a machine with no GL: add `--allow-no-gl` to the GL checks for a loud SKIP
- Every check takes `--size WxH`; CI runs them at 320x180
- No dead controls: `python3 tools/sweep.py` (`--size WxH`, `--jobs N`)
- Render cost: `./build/tptest --bench` (720p, 1080p); `--bench-4k` (all three) once, by hand
- What a host sees: `~/Projects/resolume/oxbow/build/oxbow probe build-universal/Toolpath.bundle`
- The demo's shaders are still the plugin's: `python3 demo/tools/check_shaders.py`
- The Arena presets are current: verify.sh's "Arena presets" step runs the kit's
  `arena_presets.py build . --check` (path overridable with `ARENA_PRESETS_KIT`;
  skipped loudly without the backend checkout)

## Arena presets
- SW Toolpath (`presets/arena/Video Effects/SW Toolpath/`) has six, all Arena-only (no
  Preset control): Brass Plate, Roughing Pass, CAM Preview, Engraved, Neon Outline, Edge
  Glow. One ledger, keyed `TP01` (`arena_presets_embed(toolpath_core … TP01)`).
- **`presets/arena.json` is hand-written** (no table script here). Edit it, then
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  for `presets/arena/**.xml`. Commit both: the build only embeds the XML. Sliders 0..1
  (units in `Controls.cpp`), choices by option NAME; every control a preset doesn't name
  is written at its default.
- `keep`: Detect On, Threshold, Invert, Smooth (they define the pocket from this clip),
  Mix, Opacity. Restart and the About block are never carried.
- The machining four use Latch; Neon Outline and Edge Glow use Live (about 5–7 ms a frame).
- `presets/arena-schema.json` is `arena_presets.py harvest` against a running Arena; redo it
  when a control changes. `check` and `shots` need Arena restarted on the new build.
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the kit's
  `sync.sh`; edit the master. The constructor calls `installBundled( &presetLog )`, which
  writes only inside Arena/Avenue, once per process. `STOATWORKS_ARENA_PRESETS=off` stops it.

## Notes
- **One field is the whole job.** Detect → threshold → flood (1+JFA, then a finish
  that grows with the lattice) → a signed field, inside positive, the frame's edge a
  wall. `Path.cpp` traces its levels r, r + s … on the CPU, puts corners back, and
  orders them pocket by pocket. The GPU stamps the tool's disc along the path into
  the cut buffer. A wrong pass is almost always a `Path.cpp` fix.
- **The field is on a lattice of `kFieldScale` = 2 job pixels a texel, at every
  raster** (detect averages each 2×2 block; a texel is inside when more than half
  its block is). It holds JOB pixels. The cut, the trace grid and the tool stay at
  the job raster. Every check's tolerance is derived for the lattice; `--lattice`
  proves it is the one in use. Change `kFieldScale` and re-derive them all
  (AGENTS.md).
- **Lengths are frame heights**, converted in `Controls.cpp`; the tool, the stepover
  and the feed are in JOB pixels (the raster the region was grabbed at).
- **Nothing absolute crosses from the host clock.** Latch advances Feed × dt, Live
  sweeps Feed × (now − start), both in double; dt is clamped to 0.25 s, and when the
  clamp or a step back means dt ≠ the step, `liveStart` moves by `step − dt` so Live
  moves exactly as Latch.
- **The wall-to-host switch rebases.** The frame the unit vote settles records
  `hostClockFrom` (the previous frame's raw time, in the settled unit); ProcessOpenGL
  moves `lastNow` and `liveStart` onto the host's clock there, never stepping across
  the two clocks' origins (that leapt the tool 0.25 s and threw Live's sweep).
- **Repeat draws:** Resolume draws every instant 2+ times at one SetTime. A draw whose
  host time moved less than `kRepeatSeconds` (0.0005) only composites the buffers as
  they stand (`composite()`) and returns BEFORE `nowSeconds()`: no vote, no step, no
  grab, no trace. More than `kMaxRepeats` (8) in a row is a stopped clock. Put new
  per-frame work after the guard, or Live pays it on every draw again.
- **`HostGLState` (`GLState.h`)** wraps InitGL and ProcessOpenGL: the host's state
  (viewport, units 0–3, program, VAO, array/pack/unpack buffers, read and draw
  framebuffers, blend and equation, clear colour, alignments, row lengths) saved on
  entry and restored on every way out; blend, depth, scissor and cull off and the
  pixel buffers unbound while the passes draw. `--glstate` dirties all of it first.
- **Never call `diag::init` from the constructor.** InitGL opens the log (mkdir(2), never
  a shell: a quote in the path broke `mkdir -p '…'`). The one exception is `presetLog`,
  the preset installer's logger, inside Arena/Avenue only.
- **The composite is premultiplied.** Light added on top of the clip (lit walls, the
  Paths tint, Bevel's highlight) is scaled by the alpha it lands on; the marks, the
  tool and Outline go over the clip, coverage and all; Glow stays additive. The demo
  carries the same GLSL (check_shaders.py).
- **A latched job keeps its raster.** The field and the cut stay at the size they
  were grabbed at and are sampled into the output; a resize never re-grabs.
  `--latch` checks it.
- **The flood carries both seeds** (nearest outside, nearest inside) in RGBA16UI with
  squared integer distances, so it is a pure function of the mask on any driver.
  RGBA16UI is why `PassBuffer` is not an `FFGLFBO`.
- **`Perturb` bits are test hooks**, always 0 in the plugin; they exist so
  `--negative` can prove the checks fail. `path::TracePerturb` likewise for the tracer.
- **Parameter names must be unique and ≤ 16 characters** — `--names` checks; a colour
  triple's green and blue are `Stock_Green`, not `Stock Colour_Green`.
- `SetParamInfo` clamps a STANDARD default into 0..1 before `SetParamRange` can widen
  it, so every slider is 0..1 and `Controls.cpp` holds the units, with inverses.
  Options are mapped by index.
- Override `SetTextParameter` to return FF_SUCCESS for the About block, or no host can
  instantiate the plugin at all.
- `toolpath_core` is an OBJECT library, not STATIC — the plugin registers itself from
  a file-scope constructor nothing references by name.
- macOS build must be universal. Verify with `lipo`, never the build log.
- FFGL id is `TP01`, display name `SW Toolpath`.

## Not done yet
- **v0.1.1 next** (v0.1.0 released 2026-09-23): the Arena presets and the host fixes.
- **On macOS Resolume has only checked the presets** (v0.1.1, Arena 7.29: all six listed
  and recalled exactly through REST, `arena_presets.py check`; drawn as stills, not
  checked moving). Everything else numeric is measured offline on macOS, plus an
  `oxbow` load. On Windows, v0.1.0's CI build met Arena 7.27.1 in the fleet gate on
  win-lab (software rendering); see the README's status. v0.1.1 on Windows:
  Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
- Never seen on footage, only on the synthetic card.
- No OpenFX port, no Preset control (the Arena presets above are Resolume's menu only).
- The demo has no repeat guard, and its Live clock port (`step − dt`) is checked by
  nobody.
- **The browser demo's CPU half is a port and nothing checks it.** `demo/plugin.js`
  re-implements `Path.cpp`, `Controls.cpp` and the buildPath/Latch/Live parts of
  `Toolpath.cpp` in JavaScript. `check_shaders.py` covers the GLSL only. Change any of
  those and change the page by hand to match.
- `StoatworksAbout.h` and `ATTRIBUTIONS.md` are generated by stoatworks-backend's
  sync-about.py and sync-attributions.py; edit them there.

## Browser demo

`demo/` is the page at **toolpath-demo.stoatworks-labs.com**, deployed from
`wrangler.toml` in this repo by `.github/workflows/deploy.yml` on every push to main
that touches more than docs (before 2026-09-24 it was `cf-run npx wrangler deploy` by
hand) — no build step; what is committed is what is served. `demo/vendor/` is the
shared kit from
`~/Projects/infrastructure/stoatworks-backend/resolume-demo/` (plus
`support-footer/support-footer.js`) and is not a place to edit.

Verify a deploy **by content, never by status code** — a stale page answers a
cheerful 200:

    curl -s 'https://toolpath-demo.stoatworks-labs.com/?cb=1' | grep -o '<title>[^<]*'

## Diagnostics

`source/Diag.{h,cpp}` — log file only, no crash handler (this runs inside Resolume).
The folder and file are made on the first line logged: InitGL's, or inside Resolume the
preset installer's from the first constructor. Never by a shell.

    ~/Library/Logs/toolpath/toolpath.YYYY-MM-DD.log        (macOS)
    %LOCALAPPDATA%\toolpath\logs\toolpath.YYYY-MM-DD.log   (Windows)
