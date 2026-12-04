# Toolpath user guide

Toolpath is CNC pocketing for [Resolume](https://resolume.com) Arena and Avenue, as an FFGL
effect. It treats the bright part of your clip as a pocket to clear from a block of stock with a
round cutter, works out the passes a CAM program would, then runs the tool along them at a feed
rate, cutting a disc wherever it goes.

Nothing about the machined part is drawn on. The rounded inside corners, the slot too narrow to
get into and the ridges a wide stepover leaves are all just the geometry of a round tool doing
what round tools do, which is why machinists sigh when you draw them a square inside corner.

![A test card machined as pockets and lit as recesses: a rectangle cut in concentric rectangular passes with ridges of stock between them, the narrower slot off it left uncut, an L, an orange disc and a ring cut in concentric rings, and the tool's outline at work on the ring](hero.png)

*The repo's test card through the plugin in Engrave mode, rendered by the offline harness rather
than captured from Resolume. The stepover is at 1.3 tool diameters so the ridges show, six and a
half seconds into the job. The thinner of the two slots off the rectangle is narrower than the
tool and hasn't been touched. The small dark ring beside the white disc is where that disc was
when the job was grabbed: the disc has moved on, and the tool's still cutting where it used to
be.*

> **Before you rely on this:** this is **v0.1.1**, and it's still early days. The
> machining is measured rather than taken on trust, by a harness that drives the real plugin class
> and reads each claim back out of the plugin's own distance field or out of the picture:
>
> - the field is exact to 6 ULP on straight-walled shapes, and within **1.05 px** of an exact
>   distance transform on curved ones at 4K (0.58 px at 720p), against a bound of 2.83 px
> - a square pocket's inside corners keep a fillet of radius **8.981** for a tool radius of 9 px,
>   and **36.002** for 36
> - a slot 2 px narrower than the tool has **0** pixels cut past the tool's reach from its mouth,
>   and one 5 px wider is cut from end to end
> - past a stepover of one tool diameter, the ridges left are the width the geometry predicts to
>   within **0.15 px**
> - the tool covers **90.000000** px of path a second for a Feed of 90 px a second, at 60 and at
>   30 fps
>
> Eight faults planted on purpose are shown to make those checks fail, and all 25 controls are
> shown to change the picture.
>
> On macOS, Resolume has only checked v0.1.1's presets: in Resolume Arena 7.29 it loads, all six
> presets are listed and each recalls exactly through Arena's REST API, and each was drawn there
> as a still on a test picture, never watched moving. Apart from that, the one host it's run in
> there is the fleet's own test host, `oxbow`, for 120 frames. On Windows, a build of v0.1.0
> loads, registers and renders in Resolume Arena 7.27.1, with every control matching what the
> plugin declares, but that was on software rendering, so it says nothing about a GPU. Some
> controls couldn't be shown moving there at the gate's thumbnail size, and which ones changed
> from run to run; the harness sweep shows every one of them live. v0.1.1 on Windows:
> Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none. Try it on a spare layer before you put it in a show.
>
> This codebase was created with AI assistance, directed and reviewed by a human author.

---

## Installing

Every download carries one effect, **SW Toolpath**. Drop it into Resolume's effects folder and
restart Resolume:

```
macOS    ~/Documents/Resolume Arena/Extra Effects/
Windows  %USERPROFILE%\Documents\Resolume Arena\Extra Effects\
```

Avenue uses the same layout under its own folder name. The effect then appears in the effects
browser as **SW Toolpath**.

The macOS download is a universal build (Apple silicon and Intel), as a `.dmg` or a `.zip`. It's
Developer ID-signed and notarised, so the bundle just loads. The Windows download is an x64
installer or a `.zip`. It isn't code-signed, so the installer trips SmartScreen once: **More
info** → **Run anyway**.

---

## One distance field is the whole job

A router clears a pocket with a round tool. The centre of the tool can only go where the whole
disc fits inside the pocket, and what gets removed is everywhere the disc has been. So the path
a CAM program writes is a set of *offset outlines* of the pocket: one a tool radius in from every
wall, the next a stepover further in, the next a stepover further again, until there's no room
left.

Every one of those outlines can be read off a single picture, the pocket's *distance field*,
which says for every pixel how far it is from the nearest wall. The first pass is everywhere the
field reads one tool radius, the second is where it reads a radius plus a stepover, and so on.
Toolpath works out that field from your clip on the GPU, traces the outlines into an ordered job
and drives the tool along it.

Because the tool is round and the passes are offsets, the things a machinist would recognise
fall out of it without anything having to draw them:

- **Inside corners come out rounded**, with a fillet of exactly the tool's radius. The disc can't
  reach any further into a corner.
- **A slot narrower than the tool is never entered.** There's nowhere inside it that a whole
  disc fits.
- **A stepover wider than the tool leaves ridges of stock** standing between the passes, because
  each pass only clears a band one tool diameter wide.
- **A big pocket takes longer than a small one.** The tool moves at Feed, and a big pocket is more
  path.

The same distance field also makes a glow, a bevel or an outline at any distance from the shape,
with no machining at all. That's **Mode → Field**.

---

## Start here

Put SW Toolpath on a layer with something bright on a dark background: white text, a logo,
simple shapes. Leave every control alone. The defaults take the bright part of the clip once, on
the first frame, and clear it **outside in** with a tool 4% of the frame high at a stepover of
0.45 tool diameters, moving at 0.6 frame heights a second, through aluminium-grey stock. The whole
frame turns into stock, and the tool (a white ring) starts to cut the clip back out of it. When
the job's done, the finished part stays on screen.

**On ordinary footage, lower Threshold first.** The default Threshold of 0.5 on Luma takes only
the parts of the picture brighter than mid-grey, and on most footage that's just the highlights,
so most of the frame is never pocket. For darker footage, bring Threshold down until the region
you want is caught (in Paths you can see what it takes), or turn on Invert to cut the dark part
instead, or set Detect On to Chroma to cut the coloured part. Then press Restart, because a
latched job only looks at the clip again when you do.

Then, in this order:

1. **Restart.** Grabs the clip's current frame again, clears the part and starts a new job.
   Press it whenever the clip has changed and you want the tool to cut what's there now.
2. **Mode → Paths.** The CAM preview: every pass as a line, the rapids between pockets as faint
   straight lines, and what's been cut so far tinted. This is the job the tool is running.
3. **Stepover → past halfway** (above one tool diameter). Ridges of uncut stock appear between the
   passes. **Tool Diameter** down gives more, finer passes and lets the tool into narrower slots.
4. **Mode → Engrave.** The clip everywhere, with the cut sunk into it and lit, and a bevel rising
   to the pocket's walls.
5. **Geometry → Live.** The region is taken from every frame, so the pocket follows a moving clip,
   and the tool re-cuts the current path from its start, over and over, with a one-second hold on
   the finished part each time round.
6. **Mode → Field**, then **Field Mode → Glow or Outline** and raise **Distance**. A glow or a
   line at a set distance from the shape, straight from the field.

---

## Lengths are frame heights; time is seconds

Every length in the plugin (the tool, the Smooth blur, Field mode's Distance and Width) is a
**fraction of the frame's height**, not a number of pixels. A tool 4% of the frame high is the
same tool at 720p and at 4K, so the look doesn't change when the composition's resolution does.
Stepover is in **tool diameters**, which is CAM's own unit.

Feed is in **frame heights per second of the host's clock**, not per frame. At the default of 0.6
the tool covers 648 px of path a second in a 1080p composition, whether that composition runs at
30 fps or 60. A frame that takes longer than a quarter of a second to arrive only moves the tool
on by a quarter of a second's worth.

The tool follows the clock Resolume gives the plugin. For the first few frames after it loads, the
plugin runs on its own steady clock while it works out whether Resolume counts time in seconds or
milliseconds, then it switches to Resolume's. From v0.1.1 the switch is just another frame; before,
the tool leapt a quarter of a second ahead there. A jump in Resolume's time is taken the same way
in Live as in Latch: a step back holds the tool where it is, and a jump forward moves it on a
quarter of a second at most. Before v0.1.1, Live's cut was thrown forward or back by the whole
jump.

Resolume draws each frame more than once, for its preview, its output and its thumbnails, at the
same time. From v0.1.1 only the first draw of a frame moves the tool or does any work; the others
show the same picture again.

I haven't yet seen what Resolume's clock does to a job in progress in Resolume when a clip is
retriggered or the composition is paused.

---

## Latch and Live

**Geometry** decides when the plugin looks at the clip.

- **Latch** (the default) takes the region **once** and machines that shape. It takes it on the
  first frame after the effect loads, when you press **Restart**, and when you switch Geometry to
  Latch. The tool advances along the job a little every frame and the cut builds up, like a real
  part. The clip can do whatever it likes in the meantime: Reveal and Engrave show the clip *as it is now*
  through the cut, but the cut is the shape the clip had when the job was grabbed. When the job
  ends, the part holds until Restart.
- **Live** takes the region from **every** frame, plans a new job every frame, and cuts the
  current job's path from its start as far as Feed has taken the tool since the sweep began. The
  pocket follows the clip. When the tool reaches the end, the finished part holds for one second
  and the sweep starts again. "Every frame" means once a frame: from v0.1.1 it isn't done again
  for each of the views Resolume draws of that frame.

An effect can't see a clip being retriggered, so Latch doesn't re-grab when one is. Press
Restart.

In Latch, **changing Tool Diameter, Stepover or Strategy mid-job** re-plans the path from the same
latched shape and carries on from the same point in the job, and what's already cut stays cut.
Changing a **Region** control does nothing to a latched job until you press Restart, because the
region isn't looked at again until then.

A latched job keeps the resolution it was grabbed at. If the composition changes size, the part
is stretched onto the new frame rather than thrown away.

---

## The Region group

What counts as the pocket.

**Detect On** — which property of the clip is measured:

| Detect On | What it measures |
| --- | --- |
| **Luma** | The default. Brightness, with the clip's alpha divided out first, so a soft alpha edge does not read as a brightness ramp. The bright part is the pocket. |
| **Alpha** | The clip's alpha. The opaque part is the pocket. |
| **Chroma** | How far each pixel's colour is from its own grey, plus a quarter of its brightness. A saturated colour reads high; a white reads only 0.25, so at the default Threshold it is not a pocket. |
| **Luma or Alpha** | Alpha × (0.35 + 0.65 × luma). Transparent is 0, opaque black 0.35, opaque white 1. At the default Threshold of 0.5 an opaque dark mark is **not** a pocket: take Threshold under 0.35 to count every opaque pixel. |

**Threshold** — 0 to 1; 0.5 by default. A place counts as pocket when the measured value is above this.
The decision is made on a lattice of two pixels by two: a 2×2 block is pocket when its average is
above Threshold, which for a clean-edged shape means when more than half of it is.

**Invert** — off by default. Swaps pocket and stock: the dark part becomes the pocket. The edge of
the frame always counts as a wall, so an inverted picture of bright shapes on black is one big
pocket bounded by the frame, with the shapes standing in it as islands.

**Smooth** — 0 to 1; 0.2 by default. A Gaussian blur of the measured value before the threshold,
from none up to a blur of 1% of the frame height (the default is 0.2%, about 2 px at 1080p). It
rounds off the region's corners and removes specks, which on real footage would each become a
pocket or an island of its own. A blur of under about 0.6 px isn't applied at all, so at small
compositions the low end of the slider does nothing.

---

## The Tool group

The cutter and the job.

**Tool Diameter** — 1% to 25% of the frame height; **4%** by default. The slider is geometric:
its middle is 5%. The tool's size sets everything: how far the first pass sits from each wall
(one radius), how round the inside corners come out (one radius), and how narrow a slot can be
before the tool won't go in (one diameter). A bigger tool clears a pocket in fewer passes and
leaves more of its detail uncut.

**Stepover** — 0.1 to 2 tool diameters, linear; **0.45** by default. How far apart the passes are.
Up to 1.0 each pass overlaps or meets the last and the pocket floor is cleared. **Above 1.0**
(the middle of the slider is 1.05) the passes stop touching and a ridge of stock stands between
each pair; at 2.0 the ridges are a whole tool diameter wide. Small stepovers mean many passes and
a slower job.

**Strategy** — the order the passes are cut in.

| Strategy | What it does |
| --- | --- |
| **Outside In** | The default. Each pocket's outermost pass first, working in towards the middle. |
| **Inside Out** | Each pocket's innermost passes first, working out to the wall. |

Either way the job goes **pocket by pocket**: one pocket is finished before the tool moves to the
next, the nearest one first, starting from the bottom-left corner of the frame. Between passes and
between pockets the tool makes a **rapid**: it lifts, crosses in a straight line at four times
Feed, and cuts nothing.

**Feed** — 0.05 to 8 frame heights a second; **0.6** by default. The slider is geometric: its
middle is about 0.63. The tool's speed along the path while it is cutting. Double it and the same
job takes half as long. See *Lengths are frame heights; time is seconds* above.

**Restart** — a button. In Latch: grab the clip's current frame as the new region, clear the part
and start the job from the beginning. In Live: start the sweep again from the beginning of the
path.

**Geometry** — **Latch** (the default) or **Live**. See *Latch and Live* above.

---

## The Render group

What the output looks like.

**Mode** — what is drawn:

| Mode | What you see |
| --- | --- |
| **Reveal** | The default. The frame is solid **Stock Colour**; wherever the tool has cut, the clip shows through, with the walls of the cut shaded by the light. Uncut stock is opaque, whatever the clip's alpha. Where the clip shows through it keeps its own alpha, and the light on the walls is scaled by it. |
| **Engrave** | The clip everywhere, with the cut sunk into it: the floor of the cut darkened, its walls catching the light or in shadow, and within a tool diameter of the pocket's own wall the floor rising in a bevel. The light on the walls is scaled by the clip's alpha. |
| **Paths** | The CAM preview. The clip dimmed to about a third, every cutting pass drawn as a line in **Path Colour**, the rapids as fainter, darker lines, and what has been cut so far tinted with Path Colour. The tint is scaled by the clip's alpha; the passes and rapids are drawn over it, solid over transparency too. |
| **Field** | No machining. A glow, bevel or outline straight from the distance field, set by the Field group. The tool does not move in Field mode: a latched job pauses, and carries on when you switch back. |

**Over a keyed or transparent clip.** Resolume hands an effect its clip with the colour already
multiplied by the alpha (premultiplied), and adds whatever colour comes back over the layers
beneath. So from v0.1.1, light the plugin adds on top of the clip (the lit walls in Reveal and
Engrave, the tint in Paths, the highlight on Field's Bevel) is scaled by the alpha it lands on:
over a fully transparent part of the clip there's nothing to light, and over a soft edge only that
much. What's drawn (the passes, the rapids, the tool's ring and Field's Outline) goes over the
clip, colour and coverage both, so it's solid over transparency. Glow still adds light, by design.
Before v0.1.1, Engrave, Paths, Bevel, and Reveal with Invert lit transparent areas, which showed as
a haze over the layer below, and the marks were colour with nothing under them. On an opaque clip
nothing changed.

**Stock Colour** — the colour of the uncut stock in Reveal; aluminium grey (0.62, 0.64, 0.67) by
default. It's declared as a colour, so a host can show it as a swatch. Only Reveal uses it.

**Depth** — 0 to 1; 0.5 by default. How deep the cut looks: how strongly its walls are lit and
shaded in Reveal and Engrave, how dark Engrave's floor is, and how strong Engrave's bevel and Field
mode's Bevel are. At 0 the cut is flat, and Engrave shows the clip unchanged. Paths, Glow and
Outline ignore it.

**Light Angle** — the direction the light comes from, once round the circle over the slider;
**135°**, from the top left, by default. Both ends of the slider are the same light. Used by
Reveal, Engrave and Field mode's Bevel.

**Path Colour** — the colour of the passes and the tint of what is cut in Paths, and of the glow
and the outline in Field mode; cyan (0.20, 0.85, 1.00) by default. It's a colour, like Stock
Colour.

**Show Tool** — on by default. Draws the tool as a white ring its own diameter wide, where it is
now, in Reveal, Engrave and Paths. It's never drawn in Field mode. When a latched job is finished,
the ring rests at the end of the path. The ring is solid over a transparent part of the clip
(from v0.1.1).

---

## The Field group

These act only when **Mode** is **Field**. The field follows **Geometry** like everything else: in
Latch it's the field of the region grabbed at the start of the job, not of the clip as it plays,
so a glow on a moving clip stays where the clip was. Field mode only follows moving footage in
Live, or catches up once each time you press Restart.

**Field Mode** — which effect:

| Field Mode | What it draws |
| --- | --- |
| **Glow** | The default. Path Colour added to the clip **outside** the region, starting Distance out from its edge (solid between the edge and there) and falling away over about Width. Nothing is added inside the region. The glow also raises the output's alpha where it is drawn. |
| **Bevel** | **Inside** the region, a slope Width wide starting Distance in from the edge, lit from Light Angle, as strong as Depth says. The clip's own colours are shaded, and the side facing the light gets a faint white highlight on top, scaled by the clip's alpha. |
| **Outline** | A line in Path Colour, Width wide, Distance outside the region's edge. It's drawn over the clip, coverage and all, so it raises the output's alpha where it is drawn and is solid over transparency. |

**Distance** — 0 to 25% of the frame height, linear; **0** by default. How far from the region's
edge the effect starts: outwards for Glow and Outline, inwards for Bevel.

**Width** — 0.2% to 10% of the frame height; **2%** by default. The slider is geometric: its
middle is about 1.4%. How far the glow falls away, how wide the bevel's slope is, how thick the
outline is.

**Falloff** — 0 to 1; 0.5 by default. Shapes the effect's profile. For **Glow**, at 0 it falls
away as a Gaussian (full near the edge, then gone), and at 1 as an exponential, with a longer
tail. For **Bevel**, 0 is a straight chamfer and 1 bends it towards a round-over. For **Outline**,
it softens the line's edges; at 0 they are as hard as a pixel allows.

---

## The Output group

**Mix** — the effect against the untouched clip; 1 by default. Zero is the clip as it arrived.
The job keeps running underneath whatever Mix says, so bringing Mix back up shows the part as it's
been cut all along.

---

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu, the dropdown at the top of the effect's panel, has six
for SW Toolpath. Toolpath has no Preset control of its own, so all six are Arena-only:

- **Brass Plate**: Reveal through brass-coloured stock, cleared **Inside Out** with a 6% tool at
  a stepover of 0.45, Feed 1.2 frame heights a second, Depth 0.7, the tool shown.
- **Roughing Pass**: Reveal through the aluminium-grey stock with a big 8% tool at a stepover of
  **1.3** diameters, so ridges of stock stand between the passes, Feed 2, Depth 0.6.
- **CAM Preview**: Paths, the passes in cyan, a 4% tool at a stepover of 0.8, the default Feed,
  the tool shown.
- **Engraved**: Engrave with a fine 3% tool at a stepover of 0.6, Feed 3, Depth 0.8, the tool
  hidden.
- **Neon Outline**: Field, **Outline** in magenta, a line 1% of the frame's height thick and 2%
  out from the shape, Falloff 0.3.
- **Edge Glow**: Field, **Glow** in orange, starting right at the shape's edge and falling away
  over about 4% of the frame's height, Falloff 0.7.

`presets/arena.json` in the source has the exact names and values; the control sections above say
what those values do. Every control a preset doesn't name goes back to its default, so a preset
gives the same look whatever you had before.

The four machining looks use **Latch**, so each cuts the shape the clip had when the job was
grabbed. Picked while a latched job is running, one re-plans that job and carries on from the same
point, as changing Tool Diameter, Stepover or Strategy by hand does, so press **Restart** to start
afresh on the clip as it is now. The two Field looks use **Live**, so they follow the clip as it
plays, and Live costs about 5–7 ms a frame (see Performance).

There's nothing to install. The first time Arena or Avenue loads Toolpath, it writes them into
`Documents/Resolume Arena/Presets/Video Effects/SW Toolpath/` (Avenue's own folders in Avenue)
before Resolume reads that folder, so they're there on the first launch. Loaded anywhere but
Resolume, it writes nothing. No preset touches the Region group (**Detect On**, **Threshold**,
**Invert**, **Smooth**), because that's what makes the pocket out of your particular clip, or
**Mix**, or Arena's own Opacity. Toolpath only replaces a preset it wrote and you haven't changed:
edit one and yours stays, delete one and it stays gone. Delete the whole folder to get them all
back. Set the environment variable `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

---

## How it works

Whenever a region is grabbed (every frame in Live, once per job in Latch):

1. **Detect.** Measure the clip (Detect On) on a lattice of two pixels by two, averaging each
   block, blur it (Smooth), and threshold it (Threshold, Invert). Every point is now pocket or
   stock.
2. **Flood.** A **jump flood** on the GPU finds, for every point, its nearest point of the other
   kind: a first pass one step wide, then passes at halving distances from about half the frame's
   longer side down to one, then a short second run of halving steps to repair the flood's known
   mistakes on curves. Distances are compared as exact integers, so the result is the same on any
   GPU.
3. **Resolve.** Turn that into the **distance field**: inside the pocket, how far to the nearest
   wall (the frame's edge counts as one), in pixels; outside, minus how far to the pocket.

Then, whenever the job or the tool changes:

4. **Trace.** Read the field back to the CPU and trace its outlines at one tool radius, a radius
   plus a stepover, and so on, by marching squares, on a grid of at most 1280 samples across. Put
   back the sharp corners marching squares shaves off, and simplify each outline to within 0.2 px.
5. **Order.** Arrange the outlines into a job, one pocket at a time, outside in or inside out,
   entering each at the point nearest the tool, with rapids between.

And every frame:

6. **Cut.** Move the tool along the job at Feed and stamp its disc along every piece of path it
   covered into the **cut buffer**, which is the part. A pixel the tool passes twice is no more cut
   than one it passes once. In Latch the cut buffer persists from frame to frame; in Live it's
   redrawn from the start of the path every frame.
7. **Composite** the clip, the cut and the field into the output for the Mode you have chosen,
   with the passes and the tool drawn over it, and mix against the clip at Mix.

Nothing in there knows about corners, slots or ridges. They come out of the passes and the round
stamp.

---

## Performance

Measured by the offline harness on an M4 Max at the defaults, on the test card, best of three
runs of 60 frames, on a GPU that was busy with other things too, in milliseconds per frame:

| | Latch | Live | of which the field (GPU) | of which trace and order (CPU) |
| --- | --- | --- | --- | --- |
| 1280×720 | 0.08 | 6.5 | 1.8 | 4.6 |
| 1920×1080 | 0.12 | 7.3 | 2.6 | 4.5 |
| 3840×2160 | 0.16 | **9.0** | **2.9** | 4.7 |

**Latch is nearly free once a job is running**: it pays for the field and the trace once, when the
job is grabbed, and after that a frame is a few stamps and a composite. It pays for the trace
again whenever Tool Diameter, Stepover or Strategy changes, so dragging one of those sliders costs
about 4.5 ms on the test card on each frame it moves. **Live pays for both every frame**: at 4K
that's a little over half of a 60 fps frame, the bigger share of it on the CPU. The trace's cost
was measured on the test card's handful of clean shapes. A thresholded piece of real footage with
lots of specks makes more outlines, and I haven't measured what that costs.

Those are the cost of one draw. Resolume draws each frame more than once, for its preview, its
output and its thumbnails. Before v0.1.1, Live paid its whole cost on every one of those draws,
two or more times a frame, so at 4K it could take more than a whole 60 fps frame in Resolume. From
v0.1.1 only the first draw of a frame does the work, and the others just composite the picture
again: in the harness, a 720p frame of Live drawn three times came down from 14.4 ms to 5.3 ms.

The buffers the plugin keeps come to up to about 29 MB at 1080p and 103 MB at 4K, worked out from
what it allocates rather than measured. Nothing was timed inside Resolume, and nothing was timed
on Windows.

---

## If it looks wrong

**The whole frame is grey.** That's Reveal before the tool has cut anything. If it stays grey,
there's no pocket: nothing in the clip was above Threshold on the frame the job was grabbed (the
first frame the effect saw may have been black), or it's all narrower than the tool. Lower
Threshold, try another Detect On, or turn on Invert, and then press Restart, because in Latch the
region is only looked at again then.

**Changing Threshold, Detect On, Smooth or Invert does nothing.** Geometry is on Latch, which took
the region once. Press Restart after changing them, or switch to Live while you set them up.

**The cut isn't where the clip is.** Latch cut the shape the clip had when the job was grabbed;
the clip has moved or changed since. Press Restart, or use Live.

**The tool has stopped and nothing moves.** A Latch job is finished and holds the part. Press
Restart. Or Mode is on Field, which pauses the tool.

**A narrow part of the shape is never cut.** It's narrower than the tool, so it's the slot the
tool can't get into. Lower Tool Diameter. Anything narrower than about two pixels, such as a
one-pixel line, is never part of the pocket at all.

**Stripes of stock are left between the passes.** Stepover is above one tool diameter. Bring it
to 1.0 or below, just under the middle of the slider.

**A small island of stock is left in the middle of a pocket.** The last pass fell short of the
middle, and there's no finishing pass. A slightly different Tool Diameter or Stepover usually
moves it or clears it.

**The corners of the region look stepped.** The region is decided on a lattice of two pixels by
two. Raise Smooth.

**On footage, the job is hundreds of tiny pockets.** Every speck above Threshold is a pocket and
every speck below it inside a pocket is an island. Raise Smooth and move Threshold, or use a
cleaner source: a matte, a logo, a key.

**The glow doesn't follow the clip.** Field mode follows Geometry: in Latch it draws the field of
the grabbed region, not the live clip. Set Geometry to Live, or press Restart to catch it up once.

**Only the highlights are cut, or only a few specks.** The default Threshold of 0.5 on Luma takes
only what is brighter than mid-grey, which on ordinary footage is little of the frame. Lower
Threshold, or turn on Invert to cut the dark part, or set Detect On to Chroma to cut the coloured
part, and press Restart.

**The glow or outline is invisible.** Check Path Colour isn't close to the clip's own colours,
and that Width isn't at the very bottom. A Bevel needs Depth above 0.

**Frame rate drops.** Live at 4K, or a sweep of Tool Diameter or Stepover in progress. Use Latch
where the clip doesn't need following. Before v0.1.1, Live did its whole job again for every view
Resolume drew of a frame, so it cost two or three times as much in Resolume: if you're on v0.1.0,
update.

**A haze, or lit walls, over the transparent part of a keyed clip.** From v0.1.1 it shouldn't
happen: only Glow adds light there, and that's meant. If Reveal, Engrave, Paths or Bevel still
light a transparent area, it's a bug worth reporting, with the host and version.

**The tool jumps a little way along a moment after the effect loads.** From v0.1.1 it shouldn't.
That was the plugin switching to Resolume's clock, and it moved the tool a quarter of a second on.
If you still see it, it's a bug worth reporting.

**SW Toolpath isn't in the effects browser.** Check the folder under Installing, and that
Resolume was restarted.

**The effect does nothing at all.** A shader that won't compile looks just like that, and the
actual message is in the log:

```
macOS    ~/Library/Logs/toolpath/toolpath.YYYY-MM-DD.log
Windows  %LOCALAPPDATA%\toolpath\logs\toolpath.YYYY-MM-DD.log
```

It records the plugin's build at load, the GL vendor, renderer and version, which shader failed
if one did, a buffer that could not be allocated, at frame 60 the host's clock reading and the
unit the plugin has settled on for it, and, in Resolume, what the preset installer wrote. From
v0.1.1 the folder and the file are made with the first line logged, not by a shell command when
Resolume creates the effect, and on macOS an apostrophe in your home folder's name no longer stops
the log being written.

---

## Known limits

- **On macOS, Resolume has only checked the presets.** In Arena 7.29, v0.1.1 loads, all six
  presets are listed and each recalls exactly through Arena's REST API, and each was drawn as a
  still on a test picture; none was watched moving. Nobody has worked it in Arena's own window. I
  haven't tested how the 25 controls in five groups, the colour swatches and the Restart button
  look in the inspector, what Resolume's clock does to a latched job across a clip retrigger, or
  whether a Live job at 4K keeps up inside Resolume's own frame. The v0.1.1 fixes (Live's work
  once a frame, the clock switch, keyed clips, the graphics state) are proven by the offline
  harness, not in Resolume. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
- **Only ever measured on synthetic images.** The only footage it has seen is Resolume's bundled
  demo clips, through the offline harness, for the
  [project video](https://www.youtube.com/watch?v=awPH12ObwPU).
- **The region is taken on a lattice of two pixels a side.** Its walls are two-pixel steps, a wall
  that falls half way across a block moves a pixel into the pocket (never out), and anything
  narrower than the lattice, like a one-pixel line or a single pixel, isn't seen at all.
- **The distance field isn't exact** everywhere: it's exact on straight walls and within 2.83 px
  on curves (1.05 px was the worst measured, at 4K).
- **The passes are traced on a grid of at most 1280 samples across**, so above 1280 wide a pass is
  placed to within one sample of that coarser grid.
- **One tool, one depth.** No ramping or plunging, no choice of climb or conventional cutting, and
  no finishing pass along the middle of a pocket, so a pocket whose last pass falls short of its
  middle keeps an island there, as a real job without a clean-up pass would.
- **Rapids are only drawn in Paths.** They cut nothing, so in Reveal and Engrave the only sign of
  one is the tool's ring crossing, if Show Tool is on.
- **Latch can't see a clip retrigger.** Press Restart.
- **Only ever measured on one Apple silicon Mac.** The macOS build contains an Intel slice, and
  nothing here says it has been run.
- **No Preset control.** The six presets are only in Resolume's own preset menu (see *Presets in
  Resolume's preset menu*). No OpenFX version.
- **There's a browser demo** at [toolpath-demo.stoatworks-labs.com](https://toolpath-demo.stoatworks-labs.com).
  It's a port to a web page rather than the plugin itself: the shaders run in WebGL2 and any CPU
  half is rewritten in JavaScript. The page lists what it doesn't reproduce.

---

## About

The last group, **About**, carries the plugin's name, version, licence and maker, and buttons
that open this user guide, the project page, the source on GitHub and the support page in your
browser.

## Reporting something

[github.com/stoatworks-labs/toolpath/issues](https://github.com/stoatworks-labs/toolpath/issues).
A screenshot, the Mode, Geometry, Tool Diameter and Stepover settings, what the clip is, and the
composition's resolution and frame rate are usually enough. If the effect did nothing, attach the
log. Shout if something's broken; I'd rather hear about it.
