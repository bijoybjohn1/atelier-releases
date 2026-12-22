<p align="center">
  <img src="docs/banner.png" alt="Atelier by Bunny Desi'n: Every mark begins here. Watercolour, oil and dry media, simulated." width="100%">
</p>

<h3 align="center">A painting studio where the paint is simulated, not stamped.</h3>

<p align="center">
  <a href="https://github.com/bijoybjohn1/atelier-releases/releases"><img src="https://img.shields.io/badge/Download_for_Windows-c98a5e?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows"></a>
  &nbsp;
  <a href="https://github.com/bijoybjohn1/atelier-releases/releases"><img src="https://img.shields.io/github/v/release/bijoybjohn1/atelier-releases?include_prereleases&style=for-the-badge&label=version&color=1b252b" alt="Latest version"></a>
</p>

<p align="center">
  Watercolour that flows, blooms and dries · Oil paint you can mix, pile up and scrape · Pencils, pens and pastels that catch the paper's grain
</p>

---

## Why Atelier is different

Most digital painting apps paint by **stamping a picture of a brush** over and over along your stroke. That's fast and predictable, but the paint never does anything once it lands: it can't run, soak in, mix on the canvas or dry.

Atelier works the other way round. Every stroke puts **water and pigment** onto a simulated sheet of paper or canvas, and a physics simulation running on your graphics card decides what happens next, many times a second.

| | A typical painting app | Atelier |
|---|---|---|
| **A brush stroke** | Copies of a brush image, blended together | Water, pigment or paint laid onto a surface that reacts |
| **Watercolour** | A texture or filter that *looks* wet | Water that flows, spreads into wet areas, soaks into the paper and evaporates |
| **Blooms, runs and drips** | Drawn by special brushes | Happen on their own when there's enough water, as on real paper |
| **Mixing colours** | Averages the screen colours, so blue + yellow can turn grey | Mixes pigments by how they absorb and reflect light, so blue + yellow makes green |
| **Oil and acrylic** | Flat colour with a texture on top | Paint with thickness: it builds up into impasto, gets picked up by the brush and mixes on the canvas |
| **Paper and canvas** | A texture overlay | 15 surfaces whose grain changes how water soaks in and how pencil and pastel catch |
| **After the stroke** | Done | Still wet: you can add water, dry it, blow it or tilt the sheet |

The goal is simple: **if it would happen with real paint, it should happen in Atelier**, and nothing is faked on top to make it look that way.

## What you can paint with

### 💧 Watercolour
- **Wet-on-wet that really spreads:** drop colour into a damp wash and it feathers out by itself.
- **Pigment that moves, then settles:** colour stays mobile while the paper is wet and locks in as it dries, so you get hard edges, soft edges, granulation and backruns.
- **Water tools no other brush has:** **Wet** (re-wet an area), **Dry** (dry it now), **Blow** (push wet paint like blowing through a straw), **Tilt** (tip the sheet and let gravity pull the water), **Lift** (take colour back out).
- **Spray Paint:** mist and splatter that drip where the paint piles up, because the drips come from the simulation.

<table>
<tr>
<td valign="top"><img src="docs/screenshots/tools.jpg" alt="Tools: Paint, Lift, Blend, Lasso, Pick, Wet, Dry, Smear, Blow, Tilt" width="64"></td>
<td valign="top">
<img src="docs/screenshots/settings-watercolour.jpg" alt="Watercolour brush settings: Size, Water, Pigment, Pickup, Smoothing" width="560"><br>
<sub>The watercolour brush: how much water and pigment it carries, and how much it picks back up.</sub><br><br>
<img src="docs/screenshots/settings-tilt.jpg" alt="Tilt settings: Horizontal, Vertical, Gravity, Level paper" width="620"><br>
<sub>Tilt the sheet and set how strongly gravity pulls the water.</sub><br><br>
<sub>Left: the tools. Wet, Dry, Smear, Blow and Tilt work on wet paint.</sub>
</td>
</tr>
</table>

### 🎨 Oil and acrylic
- **Paint with body:** strokes have height, so thick paint stands up as impasto and catches the light.
- **Bristle brushes and a palette knife:** Van Gogh Impasto, Sargent Filbert, Palette Knife and Bristle Mixer pick up the paint underneath and drag it along, mixing as they go.
- **Glazing:** thin layers over dry paint.
- **A brush that runs out:** a loaded brush empties as you paint, just like a real one. Reload when you need more.

<p><img src="docs/screenshots/settings-oil.jpg" alt="Oil brush settings: Size, Flow, Mix, Wet, Impasto, Glaze, Smoothing" width="620"><br>
<sub>Every oil brush has Flow, Mix (how much it blends with paint already there), Wet, Impasto and Glaze.</sub></p>

### ✏️ Drawing and pastel
- **Pencil, Charcoal Pencil, Ballpoint Pen, Fine-tip Ink Pen, Ink, Marker, Crayon and Soft and Grainy Pastels.**
- **Pressure that behaves like a real pencil:** press lightly to skim the top of the paper's tooth, harder to fill the valleys.
- **They follow the paper:** the same pencil looks different on smooth Bristol, rough watercolour paper or sanded pastel paper.

<p><img src="docs/screenshots/brush-panel.jpg" alt="The brush panel with Favourites, Pencils, Pens, Pastels, Painting brushes and Oil paint brushes" width="240"><br>
<sub>Brushes are grouped by medium. Star the ones you use most to keep them in Favourites.</sub></p>

### 🧪 A real paint box
- **57 named pigments** with their real pigment codes (PY3, PR108, PB29 …), mixed in a **mixing cup** and saved to a **palette**.
- **Mixing by light, not by pixels:** colours combine the way pigments do, which keeps mixes clean and natural.

<table>
<tr>
<td valign="top" width="58%"><img src="docs/screenshots/mixing-cup.jpg" alt="Mixing cup with Cadmium Yellow Light, Ultramarine Blue and Hansa Yellow Light making green" width="100%"><br><sub>Yellow and blue in the cup make green, as real paint does.</sub></td>
<td valign="top"><img src="docs/screenshots/pigments.jpg" alt="Pigment selector with swatches labelled by pigment code" width="100%"><br><sub>Pigments by their real codes.</sub></td>
</tr>
</table>

<p><img src="docs/screenshots/mix-details.jpg" alt="Mix details: the mix's reflectance curve and the Kubelka-Munk mixing model" width="360"><br>
<sub>Mix details shows how the mix reflects light across the spectrum.</sub></p>

### 📄 15 papers and canvases
Hot Press, Cold Press and Rough watercolour paper · Bristol, Sketch Paper and Newsprint · Pastel Paper, Sanded Pastel Paper, Toned Grey and Black paper · Cotton Canvas, Fine Linen, Rough Linen, Canvas Board and Gesso Panel. Each one changes how the paint soaks in, spreads and grips.

<p><img src="docs/screenshots/choose-your-surface.jpg" alt="New painting dialog with 15 papers and canvases grouped by watercolour, drawing, pastel and canvas" width="720"><br>
<sub>Pick a surface and a shape when you start a painting.</sub></p>

### 🖼️ And everything you'd expect
Layers for each medium plus image layers for references, lasso selections, undo and redo, project files that keep your layers and palette, and PNG export.

<p><img src="docs/screenshots/layers.jpg" alt="Layers: Oil painting, Watercolor, Dry media, Canvas and Add image layer" width="232"><br>
<sub>Each medium paints on its own layer.</sub></p>

## Coming in a future release: the Brush & Canvas Lab

Every brush and paper in Atelier is made and tuned in the **Brush & Canvas Lab**, the workshop behind the app. Today it is a tool for development only. It is planned for a future release, so you can make your own brushes and surfaces.

- **Design brushes:** choose how the tip is made (from your own image, generated, or a built-in shape), how it touches the paper (stamp, continuous or multi-point) and which material it paints (watercolour, oil or dry media).
- **Generate brush tips:** Round, Flat, Filbert, Chisel, Fan, Knife, Pencil point and Sponge, shaped with hairs, streaks, clumping, grain and breakup.
- **Test as you go:** a test paper painted by the same simulation as the Painter, on any surface and in any shape.
- **Make papers and canvases:** from an image or generated, with relief, absorption, drying speed and how wet the paper starts.

<p><img src="docs/screenshots/lab-brushes.jpg" alt="The Lab's brush list beside a live test paper with a watercolour stroke running" width="100%"><br>
<sub>Brushes on the left, a live test paper in the middle: this watercolour stroke is running down the sheet on its own.</sub></p>

<p><img src="docs/screenshots/lab-tip-generator.jpg" alt="The tip generator with a Fan tip and sliders for hairs, streaks, clumping and grain" width="300"><br>
<sub>The tip generator, making a fan brush.</sub></p>

<p><img src="docs/screenshots/lab-canvases.jpg" alt="The Lab's canvas editor with Rough Linen selected, its height map and settings for relief, absorption and drying" width="100%"><br>
<sub>Editing a surface: Rough Linen with its height map, relief, absorption and drying speed.</sub></p>

## Download and start

1. Go to **[Releases](https://github.com/bijoybjohn1/atelier-releases/releases)** and open the newest version.
2. Under **Assets**, download **`Atelier-<version>-win-x64.zip`**.
   *(Not "Source code": GitHub adds those two files to every release, and they only contain this page.)*
3. Right-click the zip → **Extract All**, open the **Atelier** folder and double-click **Atelier.exe**.

There's nothing to install. To remove Atelier, delete the folder.

> **"Windows protected your PC"?** This early version isn't code-signed yet, so Windows doesn't recognise it. Click **More info**, then **Run anyway**. Windows usually only asks the first time you open it.

**Your work stays on your computer.** Atelier needs no account and no internet connection. Settings, recent files and crash-recovery copies are kept in an **Atelier Data** folder next to `Atelier.exe`, and your paintings are saved wherever you choose.

## What you need

- **Windows 10 or 11** (64-bit)
- **A graphics card that supports WebGPU** (most cards from the last several years). The paint simulation runs on the graphics card, so a faster card means smoother wet paint.
- **A pen tablet is recommended** for pressure, but a mouse works too.

## This is a beta

Atelier is in active development, and versions marked **Pre-release** are early builds. Things may change between versions, and some rough edges are expected. Bug reports and impressions are very welcome: please open an **[issue](https://github.com/bijoybjohn1/atelier-releases/issues)** with what you did, what you expected and, if you can, a screenshot.

---

<p align="center">
  <b>Atelier</b> is created by <b>Bunny Desi'n Studios</b> · Solo developed by <b>Bijoy B John</b><br>
  <sub>© Bunny Desi'n. All rights reserved.</sub>
</p>
