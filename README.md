# honeydew

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. **In Resolume on macOS it's only been
> driven through Arena's REST API**: v0.1.2 loads in Resolume Arena 7.29, both plugins' controls
> were read back, and their twelve presets are listed, recalled exactly and drawn there as stills.
> Nobody has watched it in Arena's own window or used it in a show. The bundles are also read and
> driven by [oxbow](https://github.com/stoatworks-labs/oxbow), a real FFGL host that isn't
> Resolume. On Windows both plugins passed the fleet's Arena gate in Resolume Arena 7.27.1 on
> software rendering, for v0.1.0 and v0.1.1; v0.1.2 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins with every control as declared and listed and recalled all 12 presets exactly; the gate passed 15 checks and failed none (3 skipped). Everything else
> is measured by an offline harness that drives the real plugin classes headlessly on a
> synthetic clock, on this Mac's GPU at two rasters, and reads the chemistry back out of the
> plugin's own state and pixels.
> The chemistry is checked against its own literature: a stirred ferroin dish's period, read
> from the pixels, comes out at **101.19 s against 100.97 s** from the Oregonator. **The
> chemoconvection cells of the spec's third change aren't built.** The full rundown, with
> every number and what I haven't tried yet, is under [Status](#status).

Oscillating and clock reactions in a Petri dish on a lightbox, for Resolume Arena and
Avenue, as two FFGL plugins: **SW Honeydew**, a source that's the dish on its lightbox, and
**SW Honeydew Over**, an effect where your clip is the lightbox, filtered by the chemistry
and, where the chemistry is photosensitive, acting on it in turn. The colour-changing demos
from school chemistry, and nobody has to wash up afterwards.

![A ferroin Belousov–Zhabotinsky dish after fifteen minutes: pale blue oxidised rings
spreading from pacemakers across a red reduced layer, meeting at cusps where they
annihilate](docs/hero.png)

<sub>The source's defaults after 900 chemical seconds (30 s at Time-lapse 30×): a 60 mm
wide ferroin BZ layer in Flow, pacemakers firing target waves that annihilate where
they meet. Rendered by the plugin's offline harness (`hdtest`) rather than captured from
Resolume.</sub>

<!-- downloads:start -->

## Download

**[v0.1.1](https://github.com/stoatworks-labs/honeydew/releases/tag/v0.1.1)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`honeydew-0.1.1-macos-universal.dmg`](https://github.com/stoatworks-labs/honeydew/releases/download/v0.1.1/honeydew-0.1.1-macos-universal.dmg) | 649 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`honeydew-macos-universal.zip`](https://github.com/stoatworks-labs/honeydew/releases/latest/download/honeydew-macos-universal.zip) | 576 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`honeydew-0.1.1-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/honeydew/releases/download/v0.1.1/honeydew-0.1.1-windows-x86_64-setup.exe) | 274 KB |
| x64 · .zip archive | [`honeydew-windows-x86_64.zip`](https://github.com/stoatworks-labs/honeydew/releases/latest/download/honeydew-windows-x86_64.zip) | 318 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/honeydew/releases](https://github.com/stoatworks-labs/honeydew/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## Video

[![Honeydew: oscillating and clock reactions in a dish, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=EbBfD06QFAs)

*[Watch it](https://www.youtube.com/watch?v=EbBfD06QFAs) (88 seconds): ferroin target waves,
a stirred dish flipping red–blue–red, CDIMA Turing spots, the traffic light shaken back, the
chameleon's rings and a drop on every audio onset, then the Over on Resolume's demo clips:
a BZ filter, the iodine clock snapping on the bar, Briggs–Rauscher, the blue bottle and a
Ru(bpy)₃ dish under Light Coupling. It's all the plugin's own output, rendered by its
offline harness through `hdtest --pipe` rather than captured from Resolume.*

## The one idea

**A thin layer of real reagents in a dish on a lightbox.** Every reaction is a published
mechanism with its rate constants in mol/L and seconds, the species diffuse with real
diffusion coefficients across a dish whose width is in millimetres, and the colour is
**never a palette**. Each coloured species has a molar absorption spectrum ε(λ). The
layer's transmittance is Beer–Lambert, T(λ) = 10^(−Σ εᵢ(λ)cᵢℓ), through the layer's
Depth, and the picture is the lightbox's spectrum through T(λ), integrated against the CIE
1931 2° observer and taken to sRGB. So the red of ferroin and the blue of ferriin, the
amber of iodine and triiodide, the blue-black of the starch–iodine complex and the grey of
permanganate seen through manganate all fall out of the concentrations. Nobody picked them
off a colour wheel.

There are eight reactions (the **Reaction** option), and this is what falls out of each:

1. **Belousov–Zhabotinsky.** The Field–Körös–Noyes mechanism as the three-variable
   Oregonator, integrated per cell with a stiff second-order step, with the constants
   worked out from the recipe. **Ferroin** (red ⇄ blue), **Ru(bpy)₃** (orange ⇄ pale
   green, and photosensitive) or **Cerium** (colourless ⇄ yellow). You get target waves
   from pacemakers, waves that annihilate where they meet and, stirred, the whole dish
   flipping red–blue–red in unison. **Excitability** is the Oregonator's stoichiometric
   factor f. At the default (f = 1.4) the dish oscillates in bulk and a cut wave gets
   overrun; past the model's own boundary (f = 1.78 at the 1× recipe, the slider's 0.42;
   the textbook 1 + √2 belongs to the two-variable model) the layer is excitable and sits
   quiet until a Drop, and **Break Wave winds a pair of spirals** that turn forever.
   Under Ru(bpy)₃ the Over's clip is light that makes bromide, so a lit region is inhibited
   and waves stop at its edge.
2. **Briggs–Rauscher.** Iodate, hydrogen peroxide, malonic acid, Mn²⁺, acid and starch,
   stirred: **colourless → amber → blue-black** and round again. In Batch it runs down
   after some minutes. It's the De Kepper–Epstein mechanism, ten species in double on the
   CPU, and it's stirred only in this version.
3. **Iodine clock.** Harcourt–Esson: peroxide oxidises iodide slowly, thiosulfate turns
   the iodine straight back, and when the thiosulfate runs out the starch snaps the layer
   **colourless → blue-black**. It's a clock reaction, not an oscillator, so the cycle is
   **dosing**: a Drop of thiosulfate clears it and it runs again. **Clock Sync** sizes each
   dose from the closed form so the snap lands on the next beat or bar.
4. **CDIMA Turing.** Chlorine dioxide–iodine–malonic acid with starch, as the
   Lengyel–Epstein model: **stationary spots and stripes** at a wavelength the chemistry
   sets rather than the dish (0.12 mm at the recipe, so a 10 mm dish or Detail 1024).
   Light suppresses it, so a picture through the Over prints into it.
5. **Traffic Light.** Indigo carmine, glucose and sodium hydroxide. Left standing it goes
   **green → red → yellow** (oxidised, the one-electron red, the leuco form), and a
   **Shake** brings air in and runs it back. The green is a blue/yellow acid–base pair that
   moves with the base: ¼× base reads blue, 4× reads yellow. In Batch the glucose gets used
   up and each cycle is longer than the last.
6. **Blue Bottle.** The same engine with methylene blue on Pons et al. 2000's rate law:
   shaken, it's blue; left standing, colourless.
7. **Vanishing Valentine.** The same engine with resazurin. The first reduction to pink
   resorufin is **irreversible**, so the first shake's blue never comes back; after that
   it's pink ⇄ colourless with every shake.
8. **Chemical Chameleon.** Permanganate reduced by glucose in alkali: **purple → green →
   yellow-brown**, Mn(VII) → Mn(VI) → colloidal MnO₂. A dose turns it purple again; in
   Batch the colloid builds up dose by dose, Flow washes it out, and a drop in a still
   layer spreads into rings in that order. The blue the demonstration shows **doesn't fall
   out** of permanganate plus manganate through these spectra (it reads grey: AGENTS.md),
   so this plugin's sequence has no blue.

In **SW Honeydew Over** the clip is the lightbox. The layer is a per-pixel 3×3 filter on
the clip (exactly the identity for an empty dish), and **Light Coupling** lets the
clip's brightness act on the photosensitive chemistries, Ru(bpy)₃ BZ and CDIMA. **Seed
From Clip** excites the dish where the clip is bright.

![The Over effect on the harness's night-street card: a BZ dish's blue rings filtering
a red card, a dark band and a blue sign through it](docs/over.png)

<sub>SW Honeydew Over on the harness's test card after 300 chemical seconds. Rendered by
`hdtest`.</sub>

## Controls

- **Reaction:** Reaction (*Belousov–Zhabotinsky*, *Briggs–Rauscher*, *Iodine Clock*,
  *CDIMA Turing*, *Traffic Light*, *Blue Bottle*, *Vanishing Valentine*, *Chemical
  Chameleon*), Catalyst (*Ferroin*, *Ru(bpy)3*, *Cerium*; BZ only), Reactor (*Batch*: the
  reagents run down; *Flow*: a stirred-tank feed at the recipe, residence 300 s), Reset
  (a fresh dish), Seed (the pacemakers and the drops' positions), Excitability (BZ only,
  new in 0.1.1: the Oregonator's f from 1 to 4; 1.4 at the default oscillates, past 1.78
  at the 1× recipe the layer is excitable and Break Wave makes spirals).
- **Recipe:** Oxidant, Acid or Base, Reductant, Indicator: each one a log multiplier (¼× to
  4×, 0 at the bottom for none) of the reaction's cited recipe, below.
- **Vessel:** Vessel (*Full Frame*: the layer fills the picture; *Petri Dish*: a round
  dish with no-flux walls), Dish Width (10–300 mm: the picture's width), Depth (0.3–20 mm: the colour's path length), Stir (a bar's vortex and eddies; past
  0.6 the whole vessel mixes), Time-lapse (1–300× real time), Detail (128, 256, 512 or
  1024 cells across).
- **Drops:** Drop (the reaction's own dose: catalyst, thiosulfate, air, permanganate),
  Drop Size (1–20 mm), Drop Position (*Random*, *Centre*; the Over adds *Brightest*:
  where the clip is brightest), Break Wave (a pipette drawn through the waves: with
  Excitability in the excitable regime, a pair of spirals), Shake (air into the dish, with a burst of stirring), Auto Drop (0 or
  1–60 a chemical minute: the reaction's own drop, by itself, so Time-lapse speeds it up),
  Audio (Resolume's FFT buffer), Audio Drops, Audio Shakes (a drop or a shake per onset).
- **Clock:** Clock Sync (*Off*, *Beat*, *Bar*): the clock's thiosulfate, the blue-bottle
  family's air and the chameleon's permanganate are sized or timed so the snap, the fade
  or the green lands on the next beat or bar.
- **Light:** Lightbox (*Daylight D65*, *LED 5000K*, *Warm White*; the source only: the
  Over's light is its clip), Exposure (±2 stops); the Over adds Light Coupling (how much
  of the clip's brightness the photosensitive chemistries see; under Ru(bpy)₃ the useful
  range is about 0 to 0.03, and from 0.05 up, the default 0.5 included, a mid-grey clip stops
  the waves everywhere), Seed From Clip (acts when the dish is seeded: a Reaction change, a
  Reset or a new Seed) and Mix.

The 1× recipe each slider multiplies:

| reaction | Oxidant | Acid or Base | Reductant | Indicator |
| --- | --- | --- | --- | --- |
| Belousov–Zhabotinsky | NaBrO₃ 0.3 M | H⁺ 0.3 M | malonic acid 0.1 M | catalyst 1.0 mM |
| Briggs–Rauscher | KIO₃ 0.067 M (H₂O₂ 1.3 M follows it) | H⁺ 0.08 M | malonic acid 0.05 M; Mn²⁺ 0.02 M fixed | starch 5×10⁻⁴ M of sites |
| Iodine clock | H₂O₂ 0.1 M | H⁺ 0.05 M | Na₂S₂O₃ 5 mM; KI 0.05 M fixed | starch 5×10⁻⁴ M of sites |
| CDIMA Turing | ClO₂ 2.0 mM | H⁺ 1.0 mM | malonic acid 3.5 mM | starch/PVA 1.5 mM of sites |
| Traffic light | O₂ 2.6×10⁻⁴ M (air saturation: what a Shake delivers) | NaOH 0.08 M | glucose 0.054 M | indigo carmine 2×10⁻⁴ M |
| Blue bottle | O₂ 2.6×10⁻⁴ M | NaOH 0.08 M | glucose 0.054 M | methylene blue 4.6×10⁻⁵ M |
| Vanishing valentine | O₂ 2.6×10⁻⁴ M | NaOH 0.08 M | glucose 0.054 M | resazurin 3×10⁻⁵ M |
| Chemical chameleon | KMnO₄ 1.3 mM per dose | NaOH 0.25 M | glucose 0.05 M | KMnO₄ 1.3 mM in the dish at the start |

Every constant, and which ones are stand-ins, is in [docs/CHEMISTRY.md](docs/CHEMISTRY.md).
The source is opaque (the lightbox is the picture); the Over keeps the clip's alpha.

## Presets in Resolume's preset menu

From v0.1.2, Resolume's own preset menu (the dropdown at the top of the panel) has twelve:
six for SW Honeydew and six for SW Honeydew Over. Honeydew has no Preset control, so all twelve
are Arena-only. Each one starts from the defaults (Ferroin, Flow, all four recipe sliders at
1×, Excitability f 1.4, Full Frame, a 60 mm dish 1.5 mm deep, no stir, Time-lapse 30×, 4 mm
drops at Random, no Auto Drop, Clock Sync Off, Exposure 0; the source's Lightbox Daylight D65,
the Over's Light Coupling 0.5 and Seed From Clip on) and changes this:

SW Honeydew:

- **Petri Dish Waves**: a Petri dish. Target rings from about 30 s.
- **Spiral Waves**: Excitability f 2.64, Auto Drop on (about one drop a chemical minute), 6 mm
  drops, 60×. Broken fronts curl into spirals within 30 s.
- **Stirred Beaker**: a stirred Petri dish 3 mm deep. The whole dish flashes blue about every
  3.4 s.
- **Iodine Clock on the Beat**: the iodine clock in Batch, 3 mm deep, Clock Sync Beat.
- **Blue Bottle on the Bar**: the blue bottle in Batch, 7 mm deep, 100×, Clock Sync Bar.
- **Turing Spots**: CDIMA Turing in a 10 mm dish at 100×. Detail 512 forms finer spots, but the
  presets leave Detail to you.

SW Honeydew Over:

- **Waves over the Clip**: the defaults, a ferroin BZ dish in Flow filtering the clip.
- **Spirals over the Clip**: Spiral Waves over the clip. Its drops land at Random: Drop Position
  Brightest only suits footage with a moving highlight.
- **Light-Bent Waves**: Ru(bpy)₃ with Light Coupling 0.010, so the clip's light holds the waves
  back. At 0.05 or more the dish freezes on a mid-grey clip.
- **Turing Filter**: CDIMA Turing in a 10 mm dish at 100×. The clip's light erases the pattern.
- **Iodine Flash on the Beat** and **Blue Bottle Tint on the Bar**: their source versions, over
  the clip.

`presets/arena.json` has the exact names and values; the [user guide](docs/USER-GUIDE.md) says
what each control does.

There's nothing to install: the first time Arena or Avenue loads either plugin, it writes them
into `Documents/Resolume Arena/Presets/Sources/SW Honeydew/` and
`Documents/Resolume Arena/Presets/Video Effects/SW Honeydew Over/` (Avenue's own folders in
Avenue) before Resolume reads that folder. Loaded anywhere but Resolume, it writes nothing. No
preset touches Seed (the dish's identity), Audio, Audio Drops, Audio Shakes or Detail (its cost
on the GPU), and the Over's leave Mix and Arena's Opacity alone too. Reset, Drop, Break Wave and
Shake are buttons, so no preset presses them. Honeydew only replaces a preset it wrote and you
haven't changed: edit one and yours stays, delete one and it stays gone. Delete a plugin's folder
to get its presets back, or set `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

## Status

**v0.1.2, and still early days.** v0.1.0 and v0.1.1 came out on 4 and 5 October 2026. 0.1.1
added the Excitability control, so Break Wave's spirals are reachable (the slider past 0.42, a
Drop, then the button), and a fresh dish stirred hard gets going on its own. v0.1.2 adds the
presets above, and:

- **Clock Sync works in Resolume.** Resolume draws every frame more than once, and Clock Sync
  treated any draw with no time in it as "off" and threw its held dose away, so the iodine
  clock, the traffic light, the blue bottle and the valentine never dosed. Their snaps and fades
  now land on the beat or the bar. Only setting Clock Sync to Off clears a dose now.
- **Audio Drops and Audio Shakes follow the music.** In Resolume they fired about four times too
  often, because a draw with no time in it applied a whole release to the onset detector. It's
  one per onset now.
- **The preview, the output and the thumbnails show the same dish**, and the extra draws cost
  almost nothing: on a repeat of a moment already drawn nothing steps and the last dish is drawn
  again. A button pressed meanwhile is noted and acted on at the next real frame.
- **Lighter on the GPU.** The dish is read back to the CPU only while Clock Sync needs it (the
  iodine clock, the three dye reactions and the chameleon), so Resolume's thread waits about
  0.1 ms a frame for the plugin instead of 0.6–1.3 ms.
- **SW Honeydew Over on keyed clips**: Seed From Clip, Light Coupling and Drop Position
  Brightest now see a half-transparent edge at its real brightness. The clip comes in
  premultiplied and they multiplied it by its alpha again. Opaque clips look the same.
- **Both plugins leave Resolume's drawing state as they found it** when they load and unload
  too (loading left the host's vertex array, array buffer and a texture unbound), and the Over's
  colours no longer depend on the host's pixel upload alignment (at 8 its spectral tables were
  sheared).
- **The log folder is made without a shell**, so a quote in its path no longer stops the log.

A 0.1.1 composition looks the same, apart from those fixes. There's a
[user guide](https://stoatworks-labs.com/software/honeydew/guide/)
([PDF](docs/USER-GUIDE.pdf)), a [project page](https://stoatworks-labs.com/software/honeydew/)
and a [browser demo](https://honeydew-demo.stoatworks-labs.com/) (below), but no OpenFX port.

**macOS, v0.1.2 in Resolume Arena 7.29**: Resolume has only driven it through its REST API.
Both plugins load and their controls were read back; every one of the twelve presets is listed
under SW Honeydew or SW Honeydew Over and recalls exactly the values `presets/arena.json` asks
for, read back through the API; and each was drawn there as a still (the Over's on a test
picture). Nobody has watched it moving in Arena's window or put it in a show, so the fixes above
are proven by the harness, not in Resolume. `oxbow probe` also reads the bundles as a host does
(`SW Honeydew` / `HD01` / source, `SW Honeydew Over` / `HD02` / effect) and `oxbow selftest`
renders 120 frames through each. It's built and measured on macOS (Apple Silicon), and the macOS
build is Developer ID-signed and notarised.

### In Resolume Arena, on Windows

v0.1.2 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins with every control as declared and listed and recalled all 12 presets exactly; the gate passed 15 checks and failed none (3 skipped).

For v0.1.0 and v0.1.1 both plugins have been loaded on Windows. The DLLs release.yml built
from the tagged tree load, register and render in Resolume Arena 7.27.1 on software rendering (win-lab, Mesa
llvmpipe, no GPU, no sound device), with every control matching what the plugins declare
(33 and 36 host controls in 0.1.1, Arena's own Opacity included), Arena's log clean and
Arena still alive at the end, in the fleet's Arena gate: 15 of 15 checks, the audio rows
skipped, for 0.1.0 and again for 0.1.1. In the 0.1.1 run 10 of the source's controls were
confirmed live one at a time (Reaction, Catalyst, Reductant, Indicator, Vessel, Depth, Drop
Size, Clock Sync, Lightbox, Exposure) and 11 read inconclusive, Excitability among them, with
none dead. The dish's waves move every frame, so no two grabs of the picture are alike, and a
fresh dish now starting coherently pushed the gate's noise floor up. On the Over 15 were
confirmed live, 8 inconclusive and Seed From Clip inert (it only acts on a Reset, which the
gate never presses). The harness's own sweep (all 56 parameters move the picture) covers
the rest. Software rendering says nothing about a GPU or about speed.

**Not built: the chemoconvection cells.** The spec's third change asked for a
depth-resolved Boussinesq solver (a Convection control, `--rayleigh`,
`--chemoconvection`) for the blue-bottle family in a still layer. It was triaged last,
after the two-dimensional set, and it isn't in this version: there's no solver, no checks
and no Convection control, because a control that does nothing fails the sweep and would be
lying to you. A still layer takes oxygen in through its surface by a stated closure instead
(AGENTS.md).

What's measured, on this machine, at 1280x720 and 320x180 on the GPU (the chemical
numbers are the same at both rasters, to the digit printed):

| | |
| --- | --- |
| the light | 20 species reproduce their cited λmax and ε_max (11 of the peaks stand-ins, named); 20 cited solutions land in their named hues; D65 through an empty dish is sRGB white within 2×10⁻³ |
| Beer–Lambert | a uniform dish's pixels within 1.9×10⁻⁷ of the double integral at 1.5 mm and 1.3×10⁻⁷ at 3 mm (the per-channel square would be off by 0.315); an empty dish returns the lightbox within 1.5×10⁻⁷ and the Over returns its clip to the float |
| the Over | Mix 0 returns the clip bit for bit; with Light Coupling 0, 80 s of a Ru-BZ wave on the card and on black agree in every state float (0 differ) |
| Oregonator | stirred ferroin: period 101.19 s against 100.97 in double (bound 1.39 from the step's own error and a frame); oxidised 10.0% of the time against 9.9%; the Tyson–Fife two-variable reduction would be 23% off at this recipe, and is not used |
| trigger waves (Excitability 0.69: f = 2.6) | 0.0566, 0.1017, 0.1728 mm/s at ½×, 1×, 2× acid against the 1-D double solution's 0.0564, 0.1008, 0.1718 (each inside its Richardson bound); acid exponent 0.80, and 0.1017 against Field & Noyes 1974's law's 0.1200: a pushed front at these constants, reported |
| spirals (Excitability 0.69: f = 2.6) | after a Break Wave on a plane wave, 159 of 160 samples hold exactly one +1 and one −1 phase singularity; the arms sweep 8 of 8 probes every 86.0 s |
| spirals from the controls | from the defaults plus Excitability 0.7 (f 2.64), a Drop and the Break Wave button: the drop's wave reaches the pipette at 143 s, and after the press the pair's two cores are followed through 160 of 160 samples (moving at most 3.2 cells in 2 s; 16 samples also hold a second pair that comes and goes), the arms sweeping 7 of 8 probes every 97.0 s; at the default Excitability (f 1.4) the same press leaves a pair in 0 of 160 samples: the bulk firing overruns the ends, as 0.1.0 did |
| a fresh stirred dish | at Stir 1 from Reset, on the user's clock (0.5 chemical s a frame), the catalyst's dish mean rises through half the model's peak at 15 s and 115 s; seeded exactly on the rest state (0.1.0) it never rises in 300 s |
| light (Excitability 0.69: f = 2.6) | Ru(bpy)₃: a 1.6 mm lit band at full light stops a wave, below the model's own threshold (φ 0.0014–0.0019) it crosses; ferroin ignores the light |
| the clock | Batch: snaps at 50.75, 25.25, 12.50 s at ½×, 1×, 2× H₂O₂ against the closed form's 50.66, 25.01, 12.42 (bound a frame + the step); Flow: 46.75, 24.25, 12.25 against 46.70, 24.00, 12.17 |
| Clock Sync | Bar at 120 BPM: the clock's 6 snaps within 0.017 s of a bar (bound 0.037), the blue bottle's 15 fades within 0.017 (0.050), the chameleon's 3 green peaks on the bar; at 97 BPM 0.018, 0.046, 0.004 s; from v0.1.2 all 16 checks pass again with every frame drawn three times (0.1.1: 12 failed) |
| repeat draws (v0.1.2) | every frame drawn three times at one host time, as Resolume draws the preview, the output and the thumbnails, against drawn once: the iodine clock on the beat at 120 BPM makes 14 doses both ways (0.1.1: 14 and 0), the blue bottle on the bar at 97 BPM 3 and 3 (3 and 0), the Over's Audio Drops on music 17 and 17 (17 and 68); pictures and state identical, both rasters; the dish read back once a frame only where Clock Sync reads it (480 and 960 readbacks, then 0 and 0; 0.1.1 read back on every draw); a stopped host clock counts again after 8 repeats. Rendered three ways in verify (the clock, music, a stirred light-coupled dish with Auto Drop), once and three times an instant agree byte for byte (0.1.1: all 57,600 pixels of the clock's picture differed) |
| Briggs–Rauscher | Batch: 11 peaks, mean period 248.00 s against 248.04 in double (the gaps lengthen from about 130 s to 640 s as the batch runs down), the last at 2505 s (reference 2504); Flow (residence 800 s): 20 peaks, 140.33 against 140.28; from pixels 11 and 19 cycles colourless → amber → blue-black, 0 out of order |
| traffic light | green → red → yellow after a Shake, back to green on the next, 2 cycles; red at 258.5 s (reference 260.5, bound 5.1), yellow at 687.0 (683.0, bound 7.3); the green lasts 258.5 s, 584.5 with twice the air, 89.5 with twice the glucose, 46.0 with twice the base; Batch: 413.5, 426.0, 439.0 s on successive doses; the fresh dish's hue 213 (blue) at ¼× base, 134 (green) at 1×, 69 (yellow) at 4× |
| blue bottle | blue first, 2 fades on 2 doses of air, the first at 814.5 s (reference 809.0, bound 8.0), 436.5 with half the air; the fade's pixel hue 193 |
| valentine | blue → purple → colourless → purple → colourless; blue first, then pink; resazurin 3×10⁻¹⁰ of the dye after the first fade and never above it; 0 blue readings after it |
| chameleon | purple → colourless → green → yellow → amber, 0 reversals; green at 39.75 s (reference 39.75), yellow-brown at 63.75 (63.75), bound 0.25; twice the base: green at 19.00; a 5.6 mm drop's rings purple, green, yellow from the centre, each where the reference puts it; MnO₂ after four doses 1.6, 2.9, 4.0, 5.0×10⁻⁴ M in Batch, 2.6, 3.0, 3.0, 3.0×10⁻⁵ in Flow |
| Turing | after 1271 s (eight e-foldings): wavelength 0.1220 mm at 512 and 1024 cells and at 10 and 5 mm, within one FFT bin of the fastest mode's 0.1205; contrast 0.66–0.69; without starch the 300 s time-average has contrast 0.0016 while the mean swings 0.11–24.9 (an oscillation, no pattern); under the Over's white clip the pattern's contrast falls from 0.655 to 0.0001 |
| stirring | a colloid patch's variance decays at −0.003, 0.090, 0.275 per s at Stir 0, 0.5, 1; BZ's catalyst spread across the dish is 0.999 of its peak still and 0.000 stirred |
| units | wave speed 0.1017 mm/s at 0.1 mm cells and 0.1196 at 0.2 mm, across two Dish Widths, three Details and two rasters (equal cells agree within 3×10⁻⁵); the 0.2/0.1 ratio 1.176 against the 1-D line's own 1.175: the discretisation's, not a units error |
| clock | from a host clock at 499,000,000 ms every frame's dt is within 6×10⁻¹¹ s; the hand-over from the wall clock to the host's passes at most a frame, never a step across the two clocks; 240 frames at 20× are 80.000005 chemical s; at 300× the substep cap bites on 30 of 30 frames and the 135.6 dropped seconds are counted |
| resize | a same-shape resize keeps the state bit-identical; 16:9 → 4:3 resamples the centre column within 63 of a 646 field |
| audio | the first frame after a clip trigger, loud, fires nothing; the next onset drops; from v0.1.2 ten seconds of music analysed three times an instant gives the onsets, kick and level of analysing it once (25 and 25 onsets; 0.1.1: 25 and 115) |
| alpha (v0.1.2) | the Over's premultiplied clip: an opaque 0.6 grey and a white at 60% coverage seed the dish alike and light a Ru(bpy)₃ dish alike, float for float, and Drop Position Brightest picks a 70% white over an opaque 0.5 grey (column 38 of 64; 0.1.1 dropped in column 0); the transparent band passes through as it came |
| GL state | through InitGL, three frames and DeInitGL, a host's own program, vertex array, array buffer, textures on six units (the sixth active), framebuffer, viewport, draw buffer, blend, scissor, clear colour, colour mask and pack and unpack alignment all come back as it left them, both plugins; a host's unpack alignment of 8 moves no pixel (0.1.1: InitGL left the vertex array, the array buffer and a texture unbound, every frame left no program and units 0–3 empty, and the Over's colours moved by 4.3×10⁻³) |
| the log (v0.1.2) | each plugin's first constructor takes microseconds and makes no log folder; InitGL makes it, through a path with a quote and a space in it (0.1.1: not made) |
| Arena presets (v0.1.2) | the preset XML compiled into both plugins is what `presets/arena.json` says (the preset kit's `build . --check`) |
| negative controls | **25** deliberately wrong models, **all 25** detected |
| mutants | **5** one-character changes (three GLSL, two C++), **all 5** caught |
| dead controls | **56** parameters over both plugins, all live in their context; with the context table emptied 8 go dead and 12 barely alive (AGENTS.md) |

On Apple's software renderer at 320x180 the cheap, state-reading set repeats (Beer,
Mix 0, the clock, stirring, GL state, resize, priming, alpha). The cross-context comparison of
the Over prints a skip there, and the repeat-draw check runs on the GPU only, because that
renderer gives two contexts different floats (measured, AGENTS.md); the long chemistry runs
take minutes each there, so they only run on the GPU too.

Render cost (`hdtest --bench`, the median frame, v0.1.2): **SW Honeydew, BZ at Detail 256,
0.60 ms at 720p, 0.59 at 1080p, 0.99 at 4K; SW Honeydew Over 0.58, 0.76 and 1.39 ms**;
Briggs–Rauscher on the CPU 0.89, 1.20 and 1.75 ms; the blue bottle 0.41, 0.42 and 0.79 ms; BZ
at Detail 1024 1.44, 1.50 and 1.97 ms. That's 2.5–12% of a 60 fps frame. The chemistry costs
what the grid costs, whatever the raster: the raster only pays for the composite. The bench's
"returns in" column is how long the host's thread waits for the plugin to hand the frame back:
about 0.1 ms from v0.1.2 (0.1.1 read the dish back every frame and made it wait 0.6–1.3 ms),
except Briggs–Rauscher's 0.7 ms (its worker threads, below).

What **isn't** verified yet:

- **Spirals need the Excitability slider past 0.42 (f 1.78 at the 1× recipe) and a Drop
  first.** At the default (f = 1.4, the 0.1.0 dish) Break Wave still makes none: the dish
  oscillates in bulk and overruns the ends. The harness's wave checks run at f = 2.6
  through the control.
- **The substep cap bites well below 300× when stirred**: BZ at Stir 1 and Detail 256
  runs slow above about 32× (at 60× the stirred period reads 192 s, not 101), and CDIMA on
  a 10 mm dish above about 200× at Detail 512 and 150× at 1024. It's counted and logged,
  never banked, but the chemistry then runs slower than Time-lapse says.
- **A fresh dish starts a touch above its rest state** (HBrO₂ × 1.01), because in 0.1.0 a
  dish seeded exactly on the Oregonator's unstable fixed point and stirred hard sat there
  for 1500 s. The first firing of a still dish is now coherent rather than seeded by
  noise, and the targets grow from it as before.
- **In Resolume on macOS, only driven through Arena's REST API** (v0.1.2: loaded, presets
  recalled, stills drawn), and on Windows only on software rendering with no sound device
  (v0.1.1; v0.1.2 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins with every control as declared and listed and recalled all 12 presets exactly; the gate passed 15 checks and failed none (3 skipped)): the clock unit on macOS, the transport's bar
  phase, the FFT bins, real audio and Clock Sync landing on Arena's own beat haven't been
  watched in a host. The repeat-draw fixes are proven by the harness drawing every frame three
  times, as Resolume does, not in Arena's window.
- **Briggs–Rauscher starts its CPU worker threads every frame**, so the host's thread waits
  about 0.7 ms a frame on it, where the GPU reactions keep it to about 0.1 ms. Known, not fixed.
- **The Over's Exposure above 0 can push colour above alpha** on a half-transparent edge of a
  keyed clip (more light than coverage). Known, not fixed.
- **The Over doesn't scale its clip coordinates for a padded host texture** (one whose
  hardware size is bigger than the picture). Known, not fixed.
- **Under Ru(bpy)₃ the useful Light Coupling is about 0 to 0.03.** From 0.05 up, the default
  0.5 included, a mid-grey clip stops the waves everywhere. The slider isn't remapped.
- **The plugin is held to the cited models, not to a dish.** Eleven of the twenty
  spectral peaks and a number of rate and diffusion constants are stand-ins (each marked
  in CHEMISTRY.md); the pacemakers, the stirring, the aeration, the Flow residence and
  the drop's mixing are closures with a stated form that nothing measures.
- **Chemoconvection isn't built** (above).
- **In Flow the blue bottle and the valentine never go colourless** (the feed keeps
  oxygen in), so their demonstrations need Batch.
- **Briggs–Rauscher in a Petri Dish** shows its 32-column CPU grid as a staircase at the
  rim.
- **Briggs–Rauscher is stirred only**, on the CPU in double; its period is the
  mechanism's at the recipe (minutes), not a demonstration's seconds.
- **The chameleon has no blue**: permanganate plus manganate reads grey through these
  spectra, and I couldn't find hypomanganate's kinetics or spectrum to cite.
- **Past the substep cap** (96 a frame: Time-lapse 300× on BZ at Detail 1024) the
  chemistry runs slower than Time-lapse says, counted and logged, never banked.
- **Wave speed is 18% faster at 0.2 mm cells** than at 0.1 mm (Detail 256 on a 60 mm
  dish): the front is thinner than a cell, and the 1-D double line does the same.

## Browser demo

**<https://honeydew-demo.stoatworks-labs.com/>** has both plugins in a web page, running the
plugin's **own C++ compiled to WebAssembly** (`Honeydew.cpp` and everything it calls, with
the FFGL SDK's classes; `demo/wasm/glue.cpp` plays the host) and its **own GLSL** under
WebGL2. The page refuses any shader text that isn't one of the programs the plugin
assembles. Briggs–Rauscher's CPU engine runs too, single-threaded. `demo/tools/check_shaders.py`
(run by `tools/verify.sh` and before every deploy) proves the shaders are the shipped ones
and that the `.wasm` was built from the current sources. It has no transport and no audio;
the page lists what else differs. Measured on this Mac against the plugin: a stirred dish's
period 100.61 s (`--oregonator` 101.19), the iodine clock's snap 25.08 s (closed form 25.01).

## Build

C++17 + GLSL 4.10, CMake, FFGL 2.1 (SDK vendored as a submodule). macOS builds are
universal (arm64 + x86_64); Windows needs GLEW via vcpkg.

    git clone --recursive https://github.com/stoatworks-labs/honeydew
    cmake -B build -DCMAKE_BUILD_TYPE=Release
    cmake --build build
    cmake --install build          # both bundles into Resolume's Extra Effects

## Building and testing

The offline harness renders the real plugin classes headlessly:

    ./build/hdtest --out /tmp/dish.png --frames 600    the source
    ./build/hdtest --over --out /tmp/over.png          the effect, on a night-street card
    ./build/hdtest --spectra      each species' peak and each cited solution's hue (no GL)
    ./build/hdtest --beer         a uniform dish against the double Beer-Lambert integral
    ./build/hdtest --over-check   Mix 0 bit for bit; Light Coupling 0 is independence
    ./build/hdtest --oregonator   a stirred BZ dish's period against the Oregonator
    ./build/hdtest --fieldnoyes   trigger-wave speed against the 1-D solution, three acids
    ./build/hdtest --spiral       Break Wave leaves one +1/-1 pair (f 2.6 through the control)
    ./build/hdtest --excitable    from the controls: Excitability 0.7, a Drop, Break Wave: a persistent pair; none at the default
    ./build/hdtest --freshstir    a fresh dish at Stir 1 from Reset starts on the user's clock
    ./build/hdtest --photo        light stops a Ru(bpy)3 wave, not a ferroin one
    ./build/hdtest --clock        the snap against the Harcourt-Esson closed form
    ./build/hdtest --sync         Bar sync at 120 and 97 BPM, three reactions
    ./build/hdtest --briggs       the Briggs-Rauscher period against De Kepper-Epstein
    ./build/hdtest --traffic      green > red > yellow, the trends, Batch, the pKa
    ./build/hdtest --bluebottle   the fade, and the valentine's blue that never returns
    ./build/hdtest --chameleon    purple > green > brown, the rings, MnO2 in Batch and Flow
    ./build/hdtest --turing       the Lengyel-Epstein wavelength; no starch; light
    ./build/hdtest --stir         mixing decays variance; stirred BZ is in phase
    ./build/hdtest --units        mm/s depend on the cell alone
    ./build/hdtest --timebase     Resolume's 499 million ms clock, the hand-over; the substep cap counts
    ./build/hdtest --resize       (and --prime, --state: one mode per run)
    ./build/hdtest --state        a host's own GL state through InitGL, three frames and DeInitGL
    ./build/hdtest --repeats      every frame drawn three times an instant = drawn once
    ./build/hdtest --alpha        the Over's premultiplied clip: coverage is light
    ./build/hdtest --diag         a quick constructor; the log folder through a quoted path (alone)
    ./build/hdtest --names        (and --transport, --timebase-law, --follower: one mode per run, no GL)
    ./build/hdtest --sync --repeat 3    any mode with every frame drawn three times, as Resolume does
    ./build/hdtest --negative     every check above, against a wrong model
    ./build/hdtest --offline      the no-GL subset and its negative controls (what CI runs)
    tools/mutate.sh               one character changed, a check must fail
    python3 tools/sweep.py        no control is silently dead
    ./build/hdtest --bench        720p through 4K, both plugins, and how long the host waits
    tools/verify.sh               all of it, the software renderer too

CI runs `--offline` (which takes in `--follower` and its negative control) and the shader
compile, nothing else: the v0.1.2 GL checks (`--repeats`, `--alpha`, `--diag`, the new
`--state`), verify.sh's "Repeat draws" step and its "Arena presets" step run only in
`tools/verify.sh`, on a Mac with a GPU.

The presets in Resolume's menu are written by hand in `presets/arena.json`.
`arena_presets.py build .`, from the fleet's preset kit
(stoatworks-backend/resolume-presets), turns that into the XML under `presets/arena/`, which is
committed and compiled into both plugins, and `tools/verify.sh` checks it is current.

Filming uses the fleet's frame format and cue sheets (`frame Name value` lines; options by
name; a wrong name or value is refused):

    ./build/hdtest --pipe --frames 1800 --size 1280x720 --script cues.txt \
      | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 60 -i - dish.mp4
    ffmpeg -i clip.mov -vf fps=60 -f rawvideo -pix_fmt rgba -s 1280x720 - \
      | ./build/hdtest --over --pipe --size 1280x720 \
      | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 60 -i - over.mp4

`--beat` feeds a beat into the Audio buffer, and `--music` the same beat with a hi-hat wash on
top, so the onset detector sees flux on every frame, as it does in music.

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT.

The reactions are their discoverers' and the mechanisms their authors' (Field, Körös
and Noyes; De Kepper and Epstein; Lengyel and Epstein; Liebhafsky and Mohammad; Pons and
co-workers; and the rest, in CHEMISTRY.md). Nothing is copied from anyone's source.
