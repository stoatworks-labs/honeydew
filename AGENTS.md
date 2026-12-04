# honeydew — for agents

The why behind the code. `CLAUDE.md` has the commands; `docs/CHEMISTRY.md` has
every constant with its source (or its stand-in status); this file has the
reasoning, the traps that were actually hit, and what is and is not known.
Built 2026-10-04 in one session (the Mac slept once, at about 07:14, and the
build resumed from the tree) from `~/Projects/resolume/specs/SPEC-honeydew.md`,
which changed in place four times while the build ran (the traffic light, the
rest of the blue-bottle family, chemoconvection, the chemical chameleon). The
briefs are `BRIEF.md` and `BRIEF-ADDENDUM.md` beside it.

Public at github.com/stoatworks-labs/honeydew, released at **v0.1.0** on
2026-10-04 and **v0.1.1** on 2026-10-05. **v0.1.2** adds twelve Arena-native
presets (below) and the fixes under "Resolume's habits, found for v0.1.2" in the
traps. On macOS Resolume has only driven it through its REST API (Arena 7.29: both
plugins harvested, the presets listed, recalled and drawn as stills), the first
time either plugin had been in Resolume on macOS; v0.1.2 on Windows:
Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins with every control as declared and listed and recalled all 12 presets exactly; the gate passed 15 checks and failed none (3 skipped).

## The one idea

**A thin layer of real reagents in a dish on a lightbox.** Every reaction is a
published mechanism with its rate constants in mol/L and seconds; the species
diffuse with diffusion coefficients in cm²/s across a dish whose width is in
millimetres; and the colour is never a palette. Each coloured species has a
molar absorption spectrum ε(λ) (a sum of Gaussians fitted to the cited peaks,
41 samples from 380 to 780 nm); the layer's transmittance is Beer–Lambert
through the Depth; the picture is the lightbox's spectrum through it,
integrated against the CIE 1931 2° observer and taken to sRGB. The red of
ferroin and the blue of ferriin, the amber of iodine, the blue-black of the
starch–iodine complex and the grey of permanganate-with-manganate all fall out
of concentrations, and the harness checks the pixels against a double-precision
CPU integral of the same chemistry.

The house-style claim is that the plugin IS the chemistry, so the harness asks
it for the published facts: the Oregonator's period, the trigger wave's speed
against the 1-D solution of the same PDE, the Harcourt–Esson clock's switch
time from its closed form, the Briggs–Rauscher period from the De
Kepper–Epstein mechanism in double, the Lengyel–Epstein wavelength, the blue
bottle's fade against the well-mixed model, and the chameleon's chain.

## How a frame goes

0. **A repeat?** (`isRepeat`, from 0.1.2): Resolume draws each instant two or
   more times (the preview, the output, the thumbnails), SetTime restating the
   same time. A draw whose host time moved by less than `kRepeatSeconds`
   (0.0005 s, in the host's unit once voted, raw until then) and not backwards is
   a repeat, for up to `kMaxRepeats` (8) in a row; past that the host clock has
   stopped and every call counts again (stepping by nothing). A repeat runs only
   step 4's button reading (presses are noted, acted on at the next real frame)
   and recomposites the last dish onto this draw's target (step 10): no time,
   transport, audio, Clock Sync, drops, chemistry or readback.
1. **Time** (`Honeydew.cpp`, `Clock.h`): the host's elapsed time, frame to
   frame, in double (the unit voted against the wall clock: conway's and
   rosette's code); a jump (backwards, or over 1 s) passes no time. Chemical
   time is host dt × Time-lapse (1–300×).
2. **Transport** (`Transport.h`): `SetBeatInfo( bpm, barPhase )` gives the
   seconds to the next beat or bar; with no host transport the plugin runs its
   own phase at the last BPM it saw (120 at first).
3. **Audio**: an onset (primed: the first frame after a trigger fires nothing)
   is a Drop (Audio Drops) or a Shake (Audio Shakes). A frame that passes no
   time moves no envelope; only the very first frame may snap (0.1.2).
4. **Presses and the sync**: Reset reseeds; Drop, Break Wave and Shake are
   events; Clock Sync holds a quarter of the period after a transition, then
   sizes (the clock, the dye family) or times (the chameleon) the next dose so
   the transition lands on the next beat or bar. A frame that passes no time (the
   clock's hand-over, a jump, a stopped clock) leaves the sync as it is: only
   Clock Sync = Off clears a held dose (from 0.1.2; before, any dt of 0 did).
5. **The grid**: columns from Detail (128/256/512/1024), rows from the raster's
   ASPECT, never its size. The cell is Dish Width / columns, in mm. A changed
   shape resamples the state before any pass binds.
6. **Seed**: both state textures are written from the reaction's `FreshState`
   with a 2% hash noise; BZ gets its pacemaker sites (one per 24×24-cell block
   with probability 0.3, radius 2.5 cells); the Over with Seed From Clip
   excites the bright parts of the clip. The clip is premultiplied, so its
   light is the luma of its rgb as it comes (seed, step B's light and the
   Brightest thumbnail alike), never × alpha again (0.1.2).
7. **Steps**: `ChemicalClock::Plan` splits the frame's chemical time into
   substeps from the diffusion bound (dt ≤ 0.2 h²/D_max) and the reaction's
   own limit, capped at 96 a frame (the rest is dropped, never banked, and
   logged). Each substep is step A (the reaction, per texel: ROS2 for the
   Oregonator and Lengyel–Epstein, an exact titration for the clock, exact
   exponentials for the dye family and the chameleon's chain), then step B
   (five-point diffusion with no-flux edges inside the Petri mask, the Flow
   feed, the clip's light, the doses and drops). Stirred, an advect pass
   (semi-Lagrangian through a Rankine vortex) and a relax pass (towards the
   dish mean) run too. Briggs–Rauscher runs instead on the CPU in double
   (`BrEngine`): ten species, 32 columns, worker threads, uploaded as the
   state.
8. **Reductions**: a column pass and a total pass give the dish means the
   sync needs. From 0.1.2 they are read back to the CPU (`readMean`, two 1x1
   `glGetTexImage`s) only while Clock Sync is on for a reaction it acts on (the
   clock, the dye family, the chameleon), because a readback makes the host's
   thread wait for the GPU; `MeanState()` reads them on demand for the harness
   and the demo. The Over's Brightest thumbnail is read back only for a drop that
   needs it.
9. **Colour**: per pixel, the species' concentrations from the nearest cell
   (hand bilinear), the iodine speciation and the starch's Langmuir binding,
   the absorbance Σ εᵢ(λ)cᵢ, `T = exp( −ln10 · A · depth )` at 41 wavelengths,
   the lightbox's weights (source) or the primaries' weights (the Over's 3×3
   filter matrix `I + Σ Wₖ ( Tₖ − 1 )`, exactly the identity for an empty
   dish), Exposure, then sRGB.
10. **Composite**: the source is opaque (the lightbox is the picture); the
    Over is `clip + Mix · ( filtered − clip )` with the clip's alpha, a
    `texelFetch` of the clip so Mix 0 is bit-exact.

### The state

Two RGBA32F textures per cell, A and B, eight channels whose meaning is the
reaction's (`Chemistry.h`, `FreshState`): BZ holds the Oregonator's x, y, z,
the bromate and the malonic acid; the clock holds H₂O₂, I⁻, I₂ (+I₃⁻) and
thiosulfate; CDIMA holds u, v; the dye family holds the dye's forms, oxygen,
glucose and hydroxide; the chameleon holds MnO₄⁻, MnO₄²⁻, MnO₂ and glucose.
Everything chemical reads them with `texelFetch`; only the advect pass reads
between texels.

## Decisions taken without asking

- **Three-variable Oregonator, not Tyson–Fife.** At the recipe (0.3 M
  bromate, 0.3 M H⁺) q = 9.5e-5 against ε′ = 1.8e-4, so the bromide is not
  fast at rest and the two-variable reduction misses the period by 23% (77.6 s
  against 101.0 s). The plugin integrates x, y, z with ROS2 per texel;
  `--oregonator` reports the reduction's error.
- **f = 1.4 at the recipe**, so the dish oscillates in bulk and the pacemakers
  lead it (targets); the excitable checks (`--fieldnoyes`, `--spiral`,
  `--photo`) set f = 2.6 — in 0.1.0 through a test hook, since 0.1.1 through
  the Excitability control. k₅ = 1 M⁻¹ s⁻¹ (Tyson's order) is the one
  Oregonator STAND-IN.
- **Excitability (0.1.1)**: the user's f, 1 to 4 geometric (f = 4^v), default
  0.2427 = 1.4 so a 0.1.0 composition looks the same. BZ only; APPENDED after
  the last 0.1.0 control (FFGL's ABI is by index: host 27 in the source, 29 in
  the Over), the About block still last, in the **Reaction** group (it is a
  property of the reaction, like Catalyst; on the demo page, which lists
  controls in declared order, it therefore sits in a second Reaction block at
  the end). The regime boundary is the model's own, not the textbook's: the
  three-variable model at the 1× recipe stops oscillating at **f 1.78**
  (slider 0.42; `chem::BZHopfF`, bisection on the ODE), at 2.16 with twice the
  acid, and at ½× acid never oscillates; Jahnke & Winfree's 1 + √2 is the
  two-variable model's with q → 0. The demo read-out asks the plugin.
- **A fresh BZ dish starts a touch above its rest state** (`kFreshKick`, HBrO₂
  × 1.01, the kick the harness's references use). 0.1.0 seeded the exact
  rest state and a dish stirred hard never started (below).
- **Pacemakers are a closure.** A real dish's targets come from dust and
  scratches; here a hashed site per 24×24-cell block with probability 0.3,
  radius 2.5 cells, a raised bromate there. Seed changes them.
- **The pushed-front speed is reported, not gated, against Field & Noyes.**
  The plugin's 0.1017 mm/s at 1× is held to the 1-D double solution of the
  same PDE (0.1008); Field & Noyes 1974's law gives 0.1200 and the exponent
  on [H⁺] comes out 0.80 against their 0.5 — the Oregonator at these
  constants is a pushed front, not their pulled one. Both numbers are printed.
- **Briggs–Rauscher is stirred-only and runs on the CPU in double.** Ten
  species, rtol 1e-4, a 32-column grid with diffusion and relaxation, no
  vortex. A float GPU step of this stiffness was not going to hold 1%.
  Flow's residence is 800 s (1/156 and 1/400 quench the transcribed model).
- **CDIMA's malonic acid is 3.5 mM, not the table's 2.25 mM**: the table's
  value sits 10% outside the reduced model's Turing region. The Turing
  wavelength is 0.12 mm (the fastest-growing mode; the onset's k_c gives
  0.108), so the pattern wants a ~10 mm dish or Detail 1024.
- **The chameleon renders without hypomanganate** and the sequence is
  purple → grey → green → yellow-brown (see "The blue", below). Clock Sync
  TIMES its dose, because the manganate peak lands ln(β/α)/(β − α) after a
  dose whatever its size.
- **The dye family is one engine with the dye as data**: the oxidised form,
  the one-electron form (the traffic light's red; the valentine's resorufin
  for the irreversible step), the leuco form, oxygen, glucose, hydroxide.
  Pons 2000's rate law (k₁ 2000 M⁻¹ s⁻¹, k₂ from k_obs 0.0042 s⁻¹) is the
  mandated one; the indigo carmine and resazurin constants are STAND-INS by
  analogy, calibrated to demonstration timings. Indigo carmine's pK_a is
  taken as 12.6 so the 1× recipe (pH 12.9) reads green and ¼× reads blue.
- **Aeration is a closure.** A still layer takes oxygen through its top at
  k_La = 2 D_O₂ / d² (1 + 20 Stir²); a Shake is a burst decaying over 0.7 s
  of real time at 200× that, plus the stirring burst. The methylene blue
  dimer (K 2000 M⁻¹, a STAND-IN) falls out of a monomer–dimer equilibrium.
- **Stirring is a closure**: a Rankine vortex (ω = 4π·Stir rad/s), an eddy
  diffusivity 2·Stir² mm²/s, and above Stir 0.6 a relaxation of every cell
  towards the dish mean (3·((Stir − 0.6)/0.4)³ s⁻¹), so Stir 1 is a stirred
  beaker and 0.3 is a bar turning in a layer.
- **Flow is a CSTR** with a 300 s residence (a STAND-IN; BR's 800 s), the
  feed at the recipe; Batch runs down (BZ's malonic acid is spent over ~3600
  s at the recipe, the clock's and the chameleon's reagents by their doses,
  the dye family's glucose by its cycles).
- **Reactor defaults to Flow** so BZ never runs down on stage; Batch is the
  demonstration.
- **Convection is not built**, and the control is declared by neither plugin
  (below).
- **Recipe sliders are log ¼×–4× with 0 at the bottom meaning none**: an
  Indicator of 0 is an empty dish, which is what `--beer` uses to prove the
  Over's identity.
- **Dish Width 10–300 mm, Depth 0.3–20 mm, Time-lapse 1–300×, Drop Size 1–20
  mm, Auto Drop 0 / 1–60 a minute, Exposure ±2 stops**, all geometric; the
  defaults are 60 mm, 1.5 mm, 30×, 4 mm.
- **Drop Position** is Random, Centre and (the Over only, last) Brightest, so
  the shared options keep their indices.
- **The lightboxes**: D65 is the CIE table; LED 5000K and Warm White are a
  450 nm pump plus a phosphor band (modelled, CHEMISTRY.md). Through an empty
  dish D65 is sRGB white to 2e-3. **The Over has no Lightbox**: its light is
  the clip, filtered through the display primaries; the first sweep found the
  declared one dead (both ends identical) and it was withdrawn rather than
  given a meaning it does not have.
- **Clock Sync** holds a quarter of the period after a transition
  (`kSyncHold`) and leads the bar by 0.25 s (`kSyncLead`). The clock's dose
  is the closed form's, plus twice the iodine already present (it takes two
  thiosulfate each) and with the iodide the titration gives back; in Flow the
  H₂O₂ relaxes to the feed and the switch time is found by bisection. The dye
  family's shake is sized by bisection over the well-mixed model, retrying up
  to three boundaries if the fade cannot land on the next one; if none lands
  it gives a full shake and logs it. Only Clock Sync = Off clears a held dose
  (0.1.2; the traps say why).
- **Light Coupling keeps its 0..1 range** although Ru(bpy)₃ BZ's useful range is
  about 0 to 0.03: from 0.05 up, the default 0.5 included, a mid-grey clip stops
  the waves everywhere. Documented, not remapped (0.1.2): a remap would change
  what every saved value means. The Light-Bent Waves preset sits at 0.010.
- **Auto Drop counts chemical minutes** (`covered × autoRate / 60`), so Time-lapse
  multiplies it: at the default 30× the slider's bottom (1 a minute) is a drop
  every 2 s of real time.
- **The `--names` check covers the GLSL's #defines**: the 70 constants the
  shaders use for reactions, species and parameter slots are checked against
  the C++ enums, so a reordered enum cannot silently point a shader at the
  wrong slot.
- **Commit trailer** is the brief's `Claude Fable 5.1`.

## The blue (the chameleon's disputed colour)

The spec asked whether permanganate and manganate seen together read blue. Through
these spectra they do not: at 25% of the Mn as manganate (1.3 mM in 1.5 mm) the
mixture is hue 305, saturation 0.40 (purple); at 50% hue 278, saturation 0.19
(a grey); at 75% hue 163, saturation 0.25 (a grey-green). Blue would be ~240.
So the "blue" the demonstration shows needs hypomanganate (Mn V, near 670 nm),
whose kinetics and spectrum were not found to cite, and the plugin follows the
hypomanganate account by omission: purple → grey → green → yellow-brown.
`--spectra` prints the three mixtures every run.

## Convection is not built

The spec's third change asked for depth-resolved chemoconvection (Boussinesq
in the blue-bottle family, a Convection control, `--rayleigh` against
Chandrasekhar's rigid–free Ra_c 1100.65 and k_c·d 2.682, `--chemoconvection`
against Pons 2000/2008). It was triaged last and the 2-D set, the docs and
verify came first, as the spec said to do if the solver threatened the rest.
It is not in 0.1.0: no solver, no checks, and **the Convection control is
declared by neither plugin** (`Controls.cpp` says why in place), because a
control that does nothing fails the sweep and lies to the user. The aeration
closure above is what a still layer gets. Status says so plainly.

## The traps

**Tyson–Fife is not a reduction at this recipe.** The first BZ was the
two-variable model and missed the Oregonator's period by 23%, because q and ε′
are the same order (the bromide is not fast at rest at 0.3 M bromate). Three
variables, and the reduction's error is printed by `--oregonator` so nobody
puts it back.

**Implicit Euler per texel was 5% off the double reference**; ROS2 (one
`inverse( mat3 )` and two solves a step, L-stable, second order) holds it
within the Richardson bound. The bound is real: every reference is run at its
step and at half its step and the plugin at its substep and half (the test
hook `SetSubstepScaleForTest( 0.5 )`), and the bound is a frame plus twice
each difference.

**Halving the substep must actually halve it.** The first `SetSubstepScaleForTest`
scaled the diffusion bound only; a reaction-limited plan ran the same substeps
twice and the Richardson term read 0. It now scales whichever limit wins and
forces at least twice the substeps.

**A period read at the pixel minima jitters by a frame or two**; the period
is read at mid-level crossings now (and the Oregonator's at the red
channel's).

**Fixed-step ROS2 on Lengyel–Epstein blows up at small σ.** With no starch
(σ = 1) the model is a relaxation oscillator whose activator crashes within a
fraction of a t′, and the step that is fine at σ 151 (0.034 s) diverges at
0.0085 s; stable at 0.004 s, measured on the CPU at the 1× recipe (0.0085 at
σ 2.5, 0.017 at 5.5, 0.068 from 11.5 up). The reaction limit now scales with
σ/15 up to 1 (0.0034, 0.0057, 0.0126, 0.0264 s at those σ). A stiff solver's
stable step is a function of the recipe, not a constant: derive it from the
recipe or measure it across the control's range. **Fleet-wide.**

**A Turing pattern needs its e-foldings.** The fastest-growing mode grows at
0.0063 s⁻¹ (e-fold 159 s) at the recipe; 120 s showed nothing and the check
was failing honestly. It runs eight e-foldings now (1271 s) and holds the
wavelength to the fastest mode, not the onset's k_c (0.1205 against 0.1077
mm: one FFT bin apart on a 10 mm dish, so the distinction is real).

**"Stays uniform" is a time-average, not a snapshot.** Without starch the
cells' phases sit a little apart from the 2% seed noise and at a spike the
instantaneous contrast reaches 2; what a Turing pattern has and an
oscillation has not is a time-average with structure (0.69 against 0.0016
over 300 s). A no-pattern check that reads one frame fails on phase waves.
**Fleet-wide** for any oscillating medium.

**The rig's default Reactor (Flow) silently changed what three checks
measured.** Flow washes the clock's thiosulfate, the chameleon's permanganate
and the stir tracer out; `--clock` read 10% early, the chameleon's rings
never formed and the sync landed early. Every check now sets its reactor, and
the Flow cases have their own closed forms (the clock's with the H₂O₂
relaxing to the feed; the chameleon's peak with k₀ in it). A check must set
every control it depends on. **Fleet-wide.**

**The starch–iodine complex dims red, not blue.** Its band is at 620 nm, so
the "blue-black" snap is a fall in the RED channel; the clock's switch is
read there, and the BR's blue-black needed the Langmuir binding (the free
triiodide alone is amber) before it showed at 7 mm.

**The sync's clock dose was short by the iodine already there**, and by the
iodide the titration returns: the closed form assumes a fresh dish. Both are
in the dose now; the sync holds to a frame at 120 and 97 BPM.

**The dye sync got stuck when the next bar was too near**: no shake size
lands a fade in 0.3 s. It retries the next boundary (up to three) and, if
none lands, gives a full shake and logs it rather than freezing.

**A Shake's burst skews the timing** the fade checks read, so the checks dose
oxygen through `DoseForTest` (the shake without its stirring burst) and read
the fades from the state as well as the pixels.

**Literature dye strengths are opaque at 7 mm.** Methylene blue at Pons's
4.6e-5 M is fine; indigo carmine at 1e-3 M and resazurin at 1e-4 M were
black. The traffic light runs 2e-4 M and the valentine 3e-5 M, chosen to
absorb about one unit in 7 mm, and CHEMISTRY.md says so.

**The semiquinone at 0.3× the first step's rate made the red linger** for
most of the cycle (the demonstration's red is brief); it is 1.0× (a
STAND-IN either way).

**The traffic light's transitions are a slow hue drift across a class
boundary**, and the float colour sits ~1e-4 from the double's, so the
reference and the plugin can cross a boundary two frames apart with the same
chemistry. The bound is a frame, plus the Richardson term, plus 1% of the
time (687 against 683 s on a 7.3 s bound). A classifier's edge needs slack in
proportion to the slowness of the thing crossing it. **Fleet-wide.**

**The chameleon's rings needed the drop to be part-mixed.** With the glucose
flat, the drop's edge (thin in permanganate) reduced first as the spec says,
but with D(MnO₄⁻) 1.5e-5 cm²/s the rings never separated in a 4 mm drop; a
drop spreads a radial glucose profile as it lands (it thins the glucose where
it falls), and the rings come in the right order.

**The stir tracer must survive both reactors.** Thiosulfate is eaten at once;
iodine is washed out in Flow; the MnO₂ colloid (D 1e-7) is the tracer that
stays put until the stirring moves it.

**Briggs–Rauscher's Flow at the usual 1/156 s⁻¹ quenched the transcribed
model**, and so did 1/400; 800 s sustains it. The model's own period (248 s
in Batch, 140 in Flow) is what the plugin is held to, not the demonstration's
"every few seconds" — the De Kepper–Epstein constants at Shakhashiri's
proportions give minutes, and CHEMISTRY.md says which chain of custody the
constants have (Binous via Paredes).

**Wave speed depends on Detail**: at 0.2 mm cells the front is thinner than a
cell and runs 18% fast. `--units` gates speed within equal-cell groups across
Dish Width and raster, and holds the plugin's 0.2 mm / 0.1 mm ratio (1.176) to
the 1-D double line's own at the same cells (1.175, bound 0.05): the
discretisation's effect, not a units error. It prints the converged 1-D speed
(0.0874 mm/s at 0.025 mm) beside it. The first version only reported the
ratio, and its negative control (a cell fixed at 0.1 mm whatever Dish Width
says, which doubles the 0.2 mm group) PASSED — a check that gates only within
groups cannot see a wrong unit shared by a group.

**A wrong model shared by the reference and the plugin is not a negative
control.** The Oregonator's negative doubled ε in the model object the
reference integrated AND handed the plugin, so both moved together (period
106.6 against 106.6) and the check passed. The reference keeps the recipe;
only the plugin's ε is doubled (107.1 against 101.0, bound 1.75: caught).
Two of twenty negatives were found this way on the first full run. The
negative run is the only thing that finds this. **Fleet-wide.**

**Apple's software renderer gives two contexts different floats.** Two Over
rigs on the SAME card, Light Coupling 0, agree exactly on the GPU for 80 s of
a Ru-BZ wave and differ on the software renderer from frame 5 (5e-4 to 2e-3
by the end, growing as the excitable medium amplifies rounding). A bit-exact
cross-context comparison proves nothing there, so `--over-check` runs a
third rig as the control and prints a `skip` with the numbers where the
control differs; on the GPU the comparison stays exact (0 floats differ, the
control 0). Same-context comparisons (Mix 0 bit for bit) hold on both.
**Fleet-wide** for any check that compares two contexts' float state.

**The Over's Beer check sampled the card's dark band** on its first run (a
transmittance through black is black); it samples the plain grey region.

**`bindMRT`'s GLenum initialiser list narrowed** (`GL_COLOR_ATTACHMENT0 + i`
is an int) and MSVC would have refused it; `static_cast`. `Params` was used
before its typedef in `Chemistry.h` and clang said so in the second file to
include it, not the first.

**The Mac slept mid-build** (07:14); nothing was lost but a stale `build/`
timestamp. Commit as you go.

Carried from the fleet and respected here: `SetTextParameter` returns
`FF_SUCCESS` for About; an OBJECT library with file-scope registrations;
`SetBeatInfo` for the transport; an option reads back 0..1 whatever its count
(map by index); `FF_TYPE_INTEGER` for Seed (0 to 9999); allocate before binding;
scoped bindings cleared to 0 and `unbindTextureUnits`; GL state captured and
restored including the colour mask and the draw buffer, and from 0.1.2 the
host's program, the 2-D texture on units 0-3, the draw and read framebuffers,
the pixel pack and unpack buffers and alignments, with `ScopedGLState` guarding
InitGL and DeInitGL as well as ProcessOpenGL (the passes run on unit 0 with no
pixel buffer bound and alignment 4); names within 16 bytes
and unique as Arena addresses them, none with a `/`; no `M_PI`, `<cmath>`
included; `packed`, `smooth`, `sample`, `noise1..4` and the 4.10 reserved
list never identifiers; integer hashing (PCG) only; the clock-unit vote and
double time; primed onsets; `far`/`near` avoided; from 0.1.2 the fleet's repeat
guard (`kRepeatSeconds` 0.0005, `kMaxRepeats` 8, a stopped clock counting every
call again), not a variant, and the log folder made by mkdir(2), never a shell.

### Resolume's habits, found for v0.1.2

Each was a real defect, and each has a check that fails on v0.1.1's code (the
old-against-new table is in the code commit, dd02f69).

**Clock Sync used "no time passed" to mean "off".** The sync branch ran only on
a frame with `hostDt > 0`, and its `else` threw the held dose away. Every repeat
draw passes no time, so under Resolume's double draw the held dose was cleared
between every pair of real frames and the clock, the traffic light, the blue
bottle and the valentine never dosed: `--repeats` counts 14 doses drawn once and
0 drawn three times on the old code (the blue bottle on the bar, 3 and 0), and
`--sync --repeat 3` failed 12 of its 16 checks. Only Clock Sync = Off clears a
dose now. **A "nothing happened this frame" signal must never double as a
mode switch.**

**A dt of 0 applied a whole release to the audio follower** (compander's bug,
here too). `coefficient()` returned 1 (snap to the target) for any dt of 0, so
each repeat draw dropped the held kick to nothing, the peak to the level and the
flux floor to the repeat's zero flux, and then every rise in the music cleared
the floor: 25 onsets in ten seconds of `--music` analysed once, 115 analysed
three times an instant (`--follower`); the Over's Audio Drops 17 against 68 in
`--repeats`. A dt of 0 now moves nothing; only the very first frame may snap.
Refractory never counts a negative dt.

**The repeat guard is the fleet's, and goes first.** `isRepeat()` sits before the
clock, the transport, the audio and every pass; on a repeat only the button
edges are read (so a press and release between two real frames is not lost) and
the last dish is recomposited. The chemistry was already stepped by elapsed time,
so it was the per-draw side effects (Clock Sync, the follower, the readbacks)
that broke. `--repeats`' stopped-clock case holds the `kMaxRepeats` hand-back: 20
draws at one time are 8 repeats, then calls count again (0 on the old code).

**A per-frame `glGetTexImage` shows up as the host's wait, not as GPU time.**
`readMean()` read the dish back every frame (and every repeat draw), so
Resolume's thread waited for the GPU to finish everything queued before it, its
own work included: `--bench`'s new "returns in" column read 0.66 ms of 0.99
(BZ 256, 720p) and, at `--repeat 2` with BZ 1024, 13.33 of 16.46 ms. It now reads
only while Clock Sync acts on the reaction: 0.11 of 0.60 ms, and 0.26 of 2.09 at
`--repeat 2`. The glFinish-bracketed median counts the wait as frame time and
cannot tell it from GPU work; "returns in" can.

**InitGL and DeInitGL were not guarded, and the frame put 0 back, not the
host's.** InitGL's quad and table uploads left the host's vertex array, array
buffer and the texture on its active unit at 0 (filament's, wetplate's, toner's
and fax's leak); every frame left no program and units 0-3 empty. `--state` now
plays a host with its own VAO, array buffer, program, textures on six units (the
sixth active), framebuffer and pack/unpack alignments through InitGL, three
frames and DeInitGL, and compares by name.

**A host at unpack alignment 8 shears the Over's spectral tables.** Their rows
are 164 bytes (41 samples × 4 bytes), not a multiple of 8, so an upload at the
host's alignment of 8 skewed every row and the Over's colours moved by 4.3e-3.
The passes now set alignment 4 (and unbind any pixel buffer, which would
otherwise turn a `glTexImage2D` from a null pointer into a read of the host's
buffer) and put the host's back. `--state` renders at 4 and at 8: 0 apart.

**The Over's clip is premultiplied, and was multiplied by alpha again.** The
seed (Seed From Clip), step B's light (Light Coupling) and the Brightest
thumbnail took `luma × alpha`, so a half-covered edge gave a quarter of its
light. `--alpha` holds an opaque 0.6 grey and a white at 60% coverage to the same
floats (the seed, a Ru(bpy)₃ dish's bromide) and puts a Brightest drop on a 70%
white over an opaque 0.5 grey (column 38 of 64; column 0 before). Opaque clips
are unchanged.

**`std::system( "mkdir -p '…'" )` broke on a quote** and forked a shell from
inside the host. `createDirectories` now calls mkdir(2) per component. The log
folder was never made by the constructor (InitGL calls `diag::init`), but inside
Resolume the first constructor also runs the preset installer, whose logger
(`presetLog`) calls `diag::init` itself so its line is not lost: do not write
that the constructor touches no disk. Outside Resolume the installer does
nothing, and `--diag` times the first constructors at 7-27 µs with no folder
made.

**`--repeats` is GPU-only.** On Apple's software renderer its two Over
scenarios fail: the once-drawn and thrice-drawn rigs are two contexts, which
that renderer gives different floats (the trap above), while every counter
(doses, onsets, drops, chemical time, substeps, repeats, readbacks) matches.
verify.sh runs it on the GPU and `--alpha` on both.

## Would this hold on another rasteriser, at another raster?

Every check runs at 1280x720 and at 320x180 on this Mac's GPU, and the cheap
state-reading set at 320x180 on Apple's software renderer (`verify.sh`). CI
runs only `--offline` and glslc: a macOS runner has no accelerated GL. From
0.1.2 `--offline` takes in `--follower` and its negative control (the set is
hdtest's), but none of the other new checks: `--repeats`, `--alpha`, `--diag`,
the new `--state`, verify.sh's "Repeat draws" step and its "Arena presets" step
run only in verify.sh. The
grid follows Detail and the aspect, never the raster, so a raster change
changes only the composite's sampling; every chemical number below is the
same at both rasters to the digit printed.

| check | bound | why that number | raster / rasteriser |
| --- | --- | --- | --- |
| `--spectra`, `--transport`, `--timebase-law`, `--names` | exact / 2% of a peak / 2e-3 of white | CPU, double; the 2% is the Gaussian sum's local-max tolerance within ±8 nm | CPU |
| `--beer` | 1e-6 of a pixel against the double integral; the empty dish within one 8-bit level (source) or float ULP (Over) | 41 samples in float against 41 in double: 1e-7 measured; `exp` and `dot` are the only operations | both rasters, both rasterisers |
| `--over-check` | Mix 0 bit for bit; Light Coupling 0: 0 state floats differ, with a same-clip control at 0 | `texelFetch` and `a + 0 · ( b − a ) = a`; the chemistry pass never reads the clip when the coupling is 0 | Mix 0 on both rasterisers; the cross-context comparison on the GPU only (a skip, with the numbers, on the software renderer: the traps) |
| `--oregonator` | a frame + 2 × the plugin's half-substep difference + 2 × the reference's (1.39 s on 101 s) | Richardson on both sides; measured 0.22 s off | raster-free (stirred) |
| `--fieldnoyes` | one cell over the run + the Richardson terms | the front's position is read to a cell | both rasters (the grid is the same) |
| `--spiral` | exactly one +1 and one −1 winding number in ≥ 95% of samples; 8 of 8 probes swept with a spread under 5% | integer winding numbers | both rasters |
| `--photo` | stopped / crossed, boolean, at full light and below the model's own 1-D threshold | the threshold (φ 0.0014–0.0019) comes from the 1-D double line | both rasters |
| `--clock` | a frame + the Richardson term (0.25–0.30 s) | the titration step is exact; only the frame and the H₂O₂ step remain | both rasters, both rasterisers |
| `--sync` | a frame + the hold's rounding (0.037 s; 0.050 for the fades) | the dose lands on a frame boundary | both rasters |
| `--briggs` | 1% of the period + a frame | the CPU engine in double at rtol 1e-4 against the same model at 1e-8 | raster-free (CPU) |
| `--traffic`, `--bluebottle` | a frame + Richardson + 1% of the time; hues to the class | the classifier's slack, above | both rasters |
| `--chameleon` | a frame + Richardson; ring order exact; Batch darkening monotone | exact exponentials | both rasters |
| `--turing` | one FFT bin of the fastest mode's wavenumber; contrast > 0.1; the time-average < 0.05 | a 10 mm dish gives 83 bins at 0.12 mm | both rasters |
| `--stir` | variance decays faster with Stir; in-phase within a frame | ordering, not a value | both rasters |
| `--units` | 0.00078 mm/s within an equal-cell group; the 0.2/0.1 mm ratio within 0.05 of the 1-D line's | the cell is the only length; a cell of front-finding over the interval | two rasters, two Dish Widths, three Details |
| `--excitable` | both cores of the pair followed through ≥ 95% of 160 samples (a core found within 10 cells of where it last was), no sample without a singularity, ≥ 6 of 8 probes swept with a spread ≤ 2 s + 10%; at the default a pair in < 50% of samples | integer winding numbers; cores meander a few cells in 2 s (3.2 measured) | the plugin's own grid (256x144 at both rasters) |
| `--freshstir` | two rises of the dish-mean catalyst through half the model's peak in 300 s, the first within 60 s | the ODE from the same kick peaks at 15 s; the period is 101 s | the user's clock, 0.5 chemical s a frame, both rasters |
| `--timebase` | dt within 1e-9 s at 499,000,000 ms; the cap counted exactly; from 0.1.2 the wall-to-host hand-over passes 0 to a frame of host time | double time; integer substep counts; a step across the two clocks would be the host's whole origin | raster-free |
| `--resize`, `--prime` | exact | the state copies, the counts | `--resize` crosses 1280x720 ↔ 320x180 ↔ 960x720 |
| `--state` | exact, by name, after InitGL, after each of three frames and after DeInitGL: a host's program, VAO, array buffer, textures on six units (the sixth active), framebuffer, viewport, draw buffer, blend, scissor, clear colour, colour mask, pack 2 / unpack 8 alignments; the picture at unpack alignment 8 within 1e-5 of 4's | state restoration is API, not arithmetic; the alignment changes only how the tables upload | 320x180, both rasterisers |
| `--follower` (0.1.2) | ten seconds of `--music` analysed once and three times an instant: equal onsets (18 to 30, 25 measured), kick and level differing by exactly 0 | a dt of 0 must move nothing | CPU |
| `--repeats` (0.1.2) | four scenarios drawn once and three times an instant: pictures and both state textures identical, doses, onsets, drops, chemical time and substeps equal, the doses or drops happened (≥ 2), repeats counted exactly, readbacks one a frame where the sync reads and 0 elsewhere; a stopped clock: 8 of 20 draws repeats, 0 chemical s, the next dt 1/60 within 1e-12 | the guard is on host time, not pixels | both rasters, the GPU only (the traps) |
| `--alpha` (0.1.2) | the seed's oxygen and a Ru(bpy)₃ dish's HBrO₂ and bromide equal float for float under an opaque 0.6 grey and a 60% white; the band transparent; a Brightest drop in the right half | mirror cells see equal light; at most 10 substeps so neither the band nor the wall reaches them | both rasters, both rasterisers |
| `--diag` (0.1.2) | the first constructor of each plugin under 1000 µs, no folder made; InitGL makes it through a path with a quote and a space, and the first lines land in it | a shell's fork and exec is milliseconds; the parameter table is µs | no raster; run alone (the log is process-wide) |
| Repeat draws (verify.sh, 0.1.2) | three renders at 320x180, once and at `--repeat 3`: byte for byte; `--sync`, `--prime`, `--timebase` pass at `--repeat 3` | each check's own tolerance, unchanged | 320x180 for the renders; each check's own rasters |

**What would move on another GPU**: ROS2's `inverse( mat3 )` in float. The
Oregonator's Jacobian is well conditioned at these parameters (the bound is
met with 1.2 s to spare on 101 s), but a GPU with a different `exp` or a
fused-multiply-add policy will land the period a frame or two elsewhere
inside the same bound. The software renderer runs the clock (exact
exponentials) bit for bit against the GPU; it does not run the Oregonator in
verify (minutes), so that is assumed, not measured, there.

## A check that cannot fail is not a check

`hdtest --negative` sets one wrong MODEL at a time — a test hook in the
plugin where the model is the plugin's, so the shipped shader computes the
wrong thing — and requires the check to fail. Every physics check also
requires the measured thing to have happened (a wave reached the far third,
the snap occurred, the fade occurred, the rings formed), so a check cannot
pass on a dead dish. All 25 are detected at 320x180 (23 before 0.1.2; `--follower`'s
is offline, so CI's `--offline` runs it too):

| check | the wrong model |
| --- | --- |
| `--spectra` | the reference observer shifted 40 nm |
| `--transport` | a beat counted as a bar |
| `--beer` | the plugin squares the half-depth colour per channel instead of integrating |
| `--over-check` | Light Coupling 0 still couples the clip |
| `--prime` | the analyser unprimed |
| `--resize` | the state cleared on a resize |
| `--timebase` | elapsed time from the host clock in float |
| `--oregonator` | the plugin's ε doubled against the reference |
| `--fieldnoyes` | diffusion switched off (no wave) |
| `--spiral` | no break: a target, not a spiral pair |
| `--photo` | the φ term dropped: light does nothing |
| `--clock` | the acid term dropped from the plugin's rate |
| `--sync` | the dose sized from the wrong closed form |
| `--briggs` | the plugin's malonic acid step at half its constant |
| `--traffic` | oxygen never re-oxidises the dye (k_ox = 0) |
| `--bluebottle` | the plugin's reduction constant doubled |
| `--chameleon` | the plugin's two constants swapped |
| `--stir` | Stir ignored |
| `--units` | the cell 0.1 mm whatever Dish Width says |
| `--turing` | the inhibitor diffusing as slowly as the activator |
| `--excitable` | the Break Wave never pressed (a ring, not a pair); the default Excitability behaving as the excitable setting |
| `--freshstir` | the fresh dish seeded exactly on the rest state, as 0.1.0 did |
| `--follower` (0.1.2) | a dt of 0 snaps every envelope, as the analyser did before the fix |
| `--repeats` (0.1.2) | no repeat guard: every draw of an instant runs the frame again |

**A cue held from frame 0 pressed the button at frame 0.** The fleet's
`valueAt` holds a track's first key before its frame, which is right for a
slider's initial value and wrong for an event: `2 Drop 1` dropped at frame
0 and the verify step's "frames 0–1 identical" caught it. `runPipe` leaves a
parameter untouched until its first key (its default stands), so a press
lands where it is cued and a `0` key is needed to press again. A cue's name
is the longest run of words that is a parameter (`Drop`, `Drop Size`, `Drop
Position` all exist) and the rest is the value, so `0 Reaction Chemical
Chameleon` reads; a value that is not a number or one of the option's names
is refused (`strtof( "Fixed" )` is silently 0: polyhedral).

**A sweep that ends after the ring has left reads "identical".** The first
0.1.1 sweep gave the drop controls an excitable context (Excitability 0.7)
with LATER and a 28 mm dish: by 256 s the drop's ring had left the dish and
the excitable layer was back at rest, so Drop 0 and Drop 1 rendered the same
picture and three controls read DEAD. The drop contexts now end 15 s after a
20 mm drop in a 28 mm dish. And the fresh kick made the bare-context Dish
Width sweep DEAD: 0.1.0's 0.09 of a level there had been the seed noise's
spatial structure, and a coherent first firing has none; Dish Width is swept
with a drop, whose disc is in millimetres.

**A fixed point pinned by float is a coin flip.** The fresh-at-rest dish
(the `--freshstir` negative) stayed put on the user's clock (0.5 chemical s a
frame, no Reset, as the 0.1.0 binary reproduces: a constant 255,100,76 for
1500 s) and under three other harness clocks — but with a Reset pressed and
one chemical second a frame it started at 26 s, which made the first negative
"undetected". The rounding sequence decides whether the dish's mean escapes,
and the check now runs the clock a user runs. **Fleet-wide**: a check of
"never starts" must run the exact clock it claims, and a fix for a
rounding-pinned state must not rely on rounding (the kick is 1%, not an ulp).

**The textbook Hopf point is not this model's.** The guide, the README and the
demo first said "past 1 + √2 ≈ 2.41, slider 0.64"; the three-variable model
at the 1× recipe stops oscillating at 1.78 (slider 0.42), and the boundary
moves with the acid. `chem::BZHopfF` measures it; the demo asks the plugin;
the harness prints it. A number from a different model's reduction is a
stand-in until measured on the model shipped.

**A mutant can hang.** The first transport mutant inverted the lead loop's
test (`while( wait < lead )` → `>`), which never returns, and `mutate.sh`
sat on it for ten minutes with nothing to say. The script now runs each
check under a limit (`MUTANT_LIMIT`, 600 s), reports a hang as a hang (a
failure to pass, so counted as caught, but not what is wanted), and the
transport mutant is now a wrong answer that returns (the wait counted from
the wrong end of the bar). **Fleet-wide**: any mutate.sh without a limit.

### The recorded mutation

`tools/mutate.sh` (run by verify.sh) changes one character of shipped code in
a copy of the tree and requires a named check to fail. **The GLSL mutation of
record**: in the Oregonator's rate, `s.x * ( 1.0 - s.x )` became
`s.x * ( 1.0 + s.x )` — the autocatalysis unbounded — and **`--oregonator`
caught it** (the stirred dish never oscillates). Two more GLSL mutants
(Beer–Lambert's depth added instead of multiplied, caught by `--beer`; the
thiosulfate making iodine instead of taking it, caught by `--clock`) and two
C++ (the transport's wait counted from the wrong end of the bar, caught by
`--transport`; the clock's closed form itself with `2 H0` → `2 + H0`, caught
by `--clock` — a wrong reference is caught too) are caught. This proves the
harness drives the shaders the plugin ships, not a copy of them: it has none.

### The sweep's context table

`tools/sweep.py` sweeps each of the 31 controls where it can act: Catalyst
and Excitability in BZ (the default); the drop controls and Dish Width in an
excitable dish (Excitability 0.7), where a 20 mm drop's disc is the only
thing in the picture, 15 chemical seconds on (the traps say why); the wave controls (Reset, Seed, Stir, Detail, Drop, Drop
Size, Drop Position, Break Wave, Light Coupling) at Time-lapse 0.8 (256
chemical seconds, so a drop's wave or a soup's targets exist), a Break Wave
pressed at frame 100 once the drop's wave is there (`--set "Name=V@F"`);
Reactor and Clock Sync on the iodine clock; Shake and Audio Shakes on the
blue bottle, where a shake turns the layer blue; the audio controls with a
beat fed in. The first sweep, with the bare BZ context, found one DEAD
control (the Over's Lightbox, withdrawn) and 17 "barely alive" (under 0.05
of an 8-bit level mean difference): a 4 mm drop in a 60 mm dish, a Seed
whose pacemakers had not yet fired, a Break Wave with no wave to break, a
Shake in a reaction that does not care. Each got the context above; none
got a lower floor. Run once with `--no-context` (the table emptied),
2026-10-04: **8 dead** — the source's Drop Size, Drop Position and Clock
Sync; the Over's Drop, Drop Size, Drop Position, Clock Sync and Light
Coupling — and **12 barely alive** (Reactor, Reset, Seed, Audio Shakes in
both; the source's Drop; the Over's Stir, Detail and Shake). Each is a
control whose context the table names (a drop needs a position, a sync
needs a clock, a coupling needs a photosensitive catalyst and a wave on the
clip), which is what the table is for.

## The browser demo (2026-10-04)

`demo/` is <https://honeydew-demo.stoatworks-labs.com>, built to the fleet's
`resolume-demo` kit rules by a sub-agent of the release session. Like
polyhedral's, and unlike the ported demos, it **runs the plugin rather than a
port of it**:

- **`honeydew-core.wasm` is the plugin's C++, unmodified**: Honeydew.cpp (the
  plugin class: constructor, clock and its unit vote, transport, audio
  analyser, buttons, grid and re-grid, seed, substep plan, every pass and every
  uniform, Clock Sync, the drops) and everything it calls -- Chemistry, Spectra,
  Controls, BrEngine, Audio, PassBuffer, Shaders, Diag -- plus the FFGL SDK's
  CFFGLPluginManager/CFFGLPlugin, FFGLLog, FFGLShader, FFGLScreenQuad and scoped
  bindings. Left out: SourcePlugin.cpp and EffectPlugin.cpp. GL is emscripten's
  WebGL2 library on the page's context, and the GLSL is the shipped text,
  compiled by WebGL2 after the kit's `port()` (the version line and the ES
  precision defaults), so **both engines run as shipped**: the GPU reactions in
  the plugin's shaders, Briggs-Rauscher in the plugin's CPU engine in double --
  single-threaded, because a non-pthread emscripten build reports one core and
  BrEngine's own `workers == 1` path runs the cells on the page's thread (8 ms a
  frame on this Mac). `-D__linux__` on the SDK-including files only.
- **The page's parts**: `demo/wasm/glue.cpp` is the host (constructs the plugin,
  reads its declarations through the SDK's host getters -- the panel is built
  from them -- forwards SetFloatParameter, SetTime, SetBeatInfo, ProcessOpenGL,
  and exposes the harness's accessors for the status line, Controls.cpp's
  conversions for the read-outs and its inverses for the presets).
  `demo/wasm/gl_shim.cpp` replaces glShaderSource (the page REQUIRES the text
  to be one of the programs its checked copy assembles, by the ASSEMBLY table
  that mirrors InitGL, then applies `port()`), glEnable/glDisable/glIsEnabled
  (GL_PROGRAM_POINT_SIZE is not in WebGL2) and glTexImage2D/glGetTexImage
  (WebGL2 has no glGetTexImage: the sizes are recorded at allocation and
  readMean's two 1x1 totals and brightestCell's 32x18 thumb are read through a
  READ framebuffer, leaving the plugin's draw binding alone). From 0.1.2 the
  plugin calls readMean itself only while Clock Sync is on for a reaction it acts
  on; the page's status line (every 250 ms) asks `MeanState()`, which reads the
  means back on demand. `demo/plugin.js` is the panel, the units, the presets and
  the status line.
- **Checked by `demo/tools/check_shaders.py`**: shaders.js (13 pieces, kVersion
  and the ASSEMBLY table) character for character against Shaders.cpp, every
  `R"(` literal listed and every piece assembled into some program, and the
  .wasm's inputs (`demo/wasm/inputs.sha256`: every source/*.cpp and *.h, the
  SDK files and its pin, glue, shim, the build script, both outputs) unchanged
  since `demo/tools/build-wasm.sh` ran. Negative-controlled once: `- s.x *
  s.y` -> `+ s.x * s.y` in the copy fails it; a line appended to glue.cpp fails
  it. `deploy.yml` runs it before every deploy, so a push that changes source/
  without rebuilding goes red instead of shipping a page that claims to run code
  it does not. tools/verify.sh runs it too, in its "Demo" step (added
  2026-10-04, 7cc362a, after this section first said it did not). **After any
  change under source/, run `demo/tools/build-wasm.sh`** (emscripten) and commit
  the outputs.
- **The preset installer is not in the wasm** (0.1.2): build-wasm.sh compiles
  `demo/wasm/arena_presets_stub.cpp` in its place, and check_shaders.py does not
  ask for `source/ArenaPresets.cpp` as an input. The page keeps its own presets
  (Resolume's menu is not a control). Playing, it draws each frame once at a new
  time. Paused, it redraws at the same time when a control moves, and by the code
  those draws are repeats: nothing steps, and a press waits for the next real
  frame (Play or Step) unless more than `kMaxRepeats` redraws come first. Not
  tried on the page.
- **Compared with the plugin, once, on this Mac** (Chrome, ANGLE on Metal,
  against hdtest on the GPU and the references in double): the Oregonator's
  mean-z period in an eddy-stirred dish (Stir 0.5) over 11 cycles 100.61 s
  (`--oregonator`: 101.19 s at Stir 1 from a perturbed homogeneous state,
  100.97 in double; the page's frame at 100x is 0.8 s); the iodine clock's snap
  (Batch, 1x) at 25.08 s (the closed form 25.01, the plugin 25.25); the
  Briggs-Rauscher iodine peaks (Stir 1, Batch) at 116.7, 272.5, 402.5, 538.3,
  674.3, 831.0, 1010.2, 1223.4, 1495.1, 1871.0 s against the double reference's
  115.4, 271.8, 402.0, 533.0, 673.0, 828.8, 1007.9, 1222.4, 1493.1, 1867.3 (the
  README's 248.00 s is the mean of those growing gaps; the shipped plugin
  through `--pipe` snaps at 136, 275, 403, 534, 674, 830, 1009, 1223, 1494,
  1868, 2505 at 0.5, 1 and 2.5 chemical seconds a frame); and the Over returns
  the clip bit for bit at Mix 0 and through an empty dish (0 of 1,555,200
  channels differ). Nothing repeats those; what runs is the check above and
  the page's own refusal of unknown shader text.
- **A plugin fact found on the way, FIXED in 0.1.1** (`kFreshKick`, and
  `--freshstir` checks it): a fresh BZ dish at Stir 1
  never starts. The whole-vessel relaxation holds the uniform dish at the
  Oregonator's unstable rest state (hdtest from a fresh seed at Stir 1 is a
  constant [255, 100, 76] for 1500 chemical s; `--oregonator` starts from
  `bzHomogeneous`'s perturbed state, so verify never meets it). A Drop starts it
  (the page: z to 0.235 after the drop), and Stir 0.5 or 0.7 oscillates.
- **Differences, all said on the page**: no transport (a Host BPM field under
  the picture feeds SetBeatInfo with no bar phase; the plugin runs its own
  phase); no audio (Audio, Audio Drops, Audio Shakes absent, as conway's demo
  has it); Reset, Drop, Break Wave and Shake are held through one frame and
  released on the next (the plugin reads the rising edge in ProcessOpenGL, so a
  press released before the frame is lost); Seed is a number field; Restart
  also presses Reset; the Plugin switch is a new instance at that constructor's
  defaults; Drop Position is two rows (the Over's list has Brightest); no About
  block; the presets are the page's, converted by Controls.cpp's ParamFrom*.
- **Traps**: `hdtest --set` takes the HOST's 0..1, so `Time-lapse=60` is 300x
  (use ParamFromTimelapse); the harness reads BR's period from `BR().MeanOf`,
  never MeanState (not written on the BR path); at Stir 0 the BR cells drift
  apart (the seed varies each cell's iodide 0.5-1.5x) and the dish MEAN's
  oscillation dies within three peaks while every cell oscillates -- measure it
  stirred, as `--briggs` does; a Stir-1 BZ dish is the rest state above;
  headless SwiftShader crawls, so cdpshot runs Chrome through a wrapper adding
  `--use-gl=angle --use-angle=metal`.

## What filming the release video found (2026-10-04)

The take is YouTube `EbBfD06QFAs`, from `stoatworks-backend/video/projects/honeydew/` (`hdtest --pipe` and
`--over --pipe` through cue sheets, Resolume's demo clips under the Over). It
found these, recorded here rather than worked around:

1. **FIXED in 0.1.1** (the Excitability control; `--excitable` winds a pair from
   the controls and shows the default does not): **Break Wave makes no spirals at
   any setting a control reaches.** The shipped
   Oregonator runs at f = 1.4 (`Chemistry.h`, bulk-oscillatory): the pipette leaves
   a flat band whose ends hook and are overrun by the next bulk firing (tried 30×,
   45× and 60× for ten seconds each). `--spiral`, `--fieldnoyes` and `--photo` set
   f = 2.6 through the harness hook, so their numbers are the excitable model's,
   not the shipped dish's. README, guide and site no longer promise spirals.
   The 0.1.1 fix: the Excitability control for f, `--spiral` / `--fieldnoyes` /
   `--photo` through it, and `--excitable` from the defaults.
2. **The substep cap bites far below 300× when stirred**: BZ at Stir 1, Detail 256,
   above about 32× (at 45× a frame covers 0.53 of 0.75 chemical s; at 60× the
   stirred period reads 192 s); CDIMA on a 10 mm dish above ~198× at Detail 512 and
   ~146× at 1024. Counted and logged, never banked; the docs now say where.
3. **Auto Drop always drops** (`autoRate → pendingDrops`), in the dye family too;
   it never shakes. The guide said otherwise and is corrected.
4. **Light Coupling shows nothing on dark clips with bright shapes** (Trinity,
   NeonRoom, Galactucity, Enter5, the fog clip): the dish is a filter, so waves in
   the dark parts are invisible and the lit parts are inhibited. It reads on a
   bright clip, faded from 0 up. The guide's tip is corrected.
5. **A 1× iodine-clock Drop after the snap did not visibly clear a 3 mm Batch
   layer** (20 mm drops 0.5–8 s after it): iodine keeps forming. Not proven a
   defect (a drop at the instant of the snap was not tried); Clock Sync's own
   doses clear it every time.
6. **In Flow the blue bottle and the valentine never go colourless**; their
   demonstrations need Batch, and the valentine's one-way blue takes ~20 s even
   there, so it is not in the film.
7. **Briggs–Rauscher in a Petri Dish** shows the 32-column CPU grid as a staircase
   at the rim (cosmetic).

`runPipe` never calls `SetBeatInfo`, so Clock Sync in a `--pipe` take runs on the
plugin's own fallback transport (120 BPM from the take's first frame); the
video's caption says so.

## Arena-native presets (v0.1.2)

Twelve presets in Resolume's own preset menu, written by the fleet kit
(`~/Projects/infrastructure/stoatworks-backend/resolume-presets/`). SW Honeydew
(Sources): Petri Dish Waves, Spiral Waves, Stirred Beaker, Iodine Clock on the
Beat, Blue Bottle on the Bar, Turing Spots. SW Honeydew Over (Video Effects):
Waves over the Clip, Spirals over the Clip, Light-Bent Waves, Turing Filter,
Iodine Flash on the Beat, Blue Bottle Tint on the Bar. Every one sets every
control not in `keep` from a common base, the defaults (Ferroin, Flow, the four
recipe sliders at 1×, Excitability 0.243 = f 1.4, Full Frame, 60 mm, 1.5 mm, no
stir, 30×, 4 mm drops at Random, no Auto Drop, Clock Sync Off, Exposure 0.5 =
0 stops; the source's Daylight D65; the Over's Light Coupling 0.5 and Seed From
Clip on), and changes a few: Petri Dish Waves a Petri dish; Spiral Waves
Excitability 0.7 (f 2.64), Auto Drop 0.02 (about 1.1 a chemical minute), 6 mm
drops, 60×; Stirred Beaker a stirred (Stir 1) 3 mm Petri dish; Iodine Clock on
the Beat Batch, 3 mm, Clock Sync Beat; Blue Bottle on the Bar Batch, 7 mm, 100×,
Clock Sync Bar; Turing Spots CDIMA in a 10 mm dish at 100×. The Over's: Waves
over the Clip the base; Spirals over the Clip as Spiral Waves (Random, not
Brightest: Brightest only suits footage with a moving highlight); Light-Bent
Waves Ru(bpy)₃ with Light Coupling 0.010 (0.05 or more freezes the dish on a
mid-grey clip); Turing Filter CDIMA as Turing Spots; Iodine Flash and Blue Bottle
Tint as their source versions. Expected looks, from the fix session's harness
renders:
Petri Dish Waves targets from about 30 s, Spiral Waves spirals within 30 s, the
stirred beaker flashing every 3.4 s; Turing Spots forms finer spots at Detail
512, which the presets leave to the user.

- **There is no Preset control, so every preset is Arena-only and
  `presets/arena.json` is written by hand.** Edit it, then run
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`,
  which writes `presets/arena/**.xml`. `cmake/ArenaPresets.cmake`
  (`arena_presets_embed(honeydew_core … HD01)`) compiles that in, so commit both:
  the build needs nothing but CMake. verify.sh's "Arena presets" step runs the
  kit's `build . --check` and fails if the XML is stale; it is skipped loudly
  when the kit is missing (`ARENA_PRESETS_KIT` overrides the path).
- **One ledger for two plugins.** The XML is embedded into `honeydew_core`, the
  OBJECT library both bundles link, so each bundle carries all twelve; the
  ledger is keyed `HD01`, so whichever plugin Arena constructs first writes them
  and the other finds the ledger current.
- **Choices are written by option NAME** ("Belousov-Zhabotinsky", "Ru(bpy)3",
  "Petri Dish", "Beat"), looked up in `presets/arena-schema.json`'s stored
  values, never by position. Sliders are the host's 0..1 (Controls.cpp's
  `ParamFrom*` turn units into them).
- **`keep` (no preset touches them):** Seed (the dish's identity), Audio, Audio
  Drops, Audio Shakes, Detail (the GPU cost); the Over also Mix and Arena's
  Opacity. Reset, Drop, Break Wave and Shake are events and never carried, nor is
  the About block.
- **Against a running Arena:** `arena_presets.py harvest <worktree>` re-reads the
  control list into `presets/arena-schema.json` (redo it when a control
  changes); `check` and `shots` need Arena restarted on the new build, because
  it reads the preset folder once, at startup.
- **The install:** the constructor calls `installBundled` once per process, only
  inside Arena or Avenue. It replaces only a preset it wrote and the user hasn't
  edited, and never deletes one, so a renamed or dropped preset stays on users'
  disks: keep the names stable. `STOATWORKS_ARENA_PRESETS=off` stops it.
  `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by
  the kit's `sync.sh`: fix the master, never here.
- In Arena 7.29 on macOS all twelve were listed, recalled exactly and drawn as
  stills, never watched moving.

## Shape of the code

- `source/Controls.*` — the parameter ids, names, host order (About last; the
  Over's three extras; no Convection), the enums, the geometric mappings and
  the grid.
- `source/Chemistry.*` — the recipes, the models (`MakeBZ`, `MakeLE`, the
  clock's closed forms, the dye family's well-mixed model, the chameleon's
  peak time, the BR kinetics), `FreshState`, `WellMixedRhs` and the stiff
  integrator the references use.
- `source/Spectra.*`, `source/CieTables.h` — the 20 species' Gaussian tables
  with their sources, the named solutions and their hue bands, the lightboxes,
  the primaries, and the CPU `LayerColour` / `LayerMatrix` references.
- `source/Shaders.cpp` — `kCommon` (the #defines `--names` checks), the seed,
  step A, step B, advect, relax, the reductions, the colour pass, the
  composite and the thumbnail.
- `source/Honeydew.*` — the plugin: time, transport, audio, the sync, the
  substep plan, the passes, the test hooks (`Perturb`, `DoseForTest`,
  `SetSubstepScaleForTest`, `State`/`Load`).
- `source/BrEngine.*` — Briggs–Rauscher on the CPU.
- `source/GLState.h` — `ScopedGLState`: the host's GL state saved on entry to
  InitGL, ProcessOpenGL and DeInitGL and put back on every return (0.1.2 added the
  program, units 0-3, the read and draw framebuffers, the pixel buffers and
  alignments, and the InitGL / DeInitGL guards).
- `source/Diag.*` — the log file; the folder by mkdir(2), made from InitGL (or
  from the preset installer's logger inside Resolume).
- `source/ArenaPresets.*`, `cmake/ArenaPresets.cmake` — the fleet kit's preset
  installer, vendored; `presets/arena.json` (hand-written), `presets/arena/**.xml`
  (built from it, committed, compiled in), `presets/arena-schema.json` (harvested
  from Arena).
- `source/SourcePlugin.cpp`, `EffectPlugin.cpp` — the two registrations.
- `tools/hdtest/main.cpp` — the harness: the rig, the colour classifier, the
  references, every check, the negative controls, the bench, and the fleet's
  `--pipe` / `--film` / `--script` filming modes (raw RGBA, cue sheets).
- `tools/sweep.py`, `tools/mutate.sh`, `tools/verify.sh`, `tools/glslc.sh`,
  `tools/bake_cie.py`.

## What is genuinely verified, and what is assumed

Verified on this machine (Apple Silicon), see the README's Status table for
the numbers: every check above on the GPU at 1280x720 and 320x180, the cheap
set on the software renderer at 320x180; both bundles universal; oxbow probe
reads `SW Honeydew` / `HD01` / source and `SW Honeydew Over` / `HD02` /
effect; oxbow selftest renders 120 frames through each; the 31 controls over
both plugins (56 parameters) all move the picture; 23 negative controls
detected (25 from 0.1.2, below); 5 mutants caught. 0.1.1 (the Excitability control, the fresh kick)
was verified the same way, with `--excitable` and `--freshstir` added, and the
demo rebuilt.

### Added for v0.1.2 (2026-11-29, same machine)

`tools/verify.sh` all green against a fresh universal build, its oxbow step and
its "Arena presets" step included.

- **Repeats.** Four scenarios drawn three times an instant give the pictures,
  state, doses (14, 3), onsets and drops (17) of drawing once, both rasters;
  readbacks 480 and 960 where the sync reads, 0 elsewhere; a stopped clock
  counts again after 8. The "Repeat draws" step's three renders agree byte for
  byte (0.1.1: the clock's 57,600 pixels all differed, music 18,921), and
  `--sync`, `--prime`, `--timebase` pass at `--repeat 3` (0.1.1: `--sync` failed
  12 of 16).
- **Follower.** 25 onsets once and three times an instant (0.1.1: 115).
- **Alpha.** Seed, light and Brightest see coverage as light; on the software
  renderer too.
- **GL state.** InitGL, three frames and DeInitGL hand back every item; unpack
  alignment 8 moves no pixel (0.1.1: 4.3e-3 on the Over).
- **Diag.** Constructors 7-27 µs, no folder; the quoted folder is made.
- **Bench** (medians, ms, 720p / 1080p / 4K): SW Honeydew BZ 256 0.60 / 0.59 /
  0.99; Over BZ 256 0.58 / 0.76 / 1.39; Briggs-Rauscher 0.89 / 1.20 / 1.75; Blue
  Bottle 0.41 / 0.42 / 0.79; BZ 1024 1.44 / 1.50 / 1.97. "Returns in" about
  0.1 ms (0.1.1: 0.6-1.3), Briggs-Rauscher about 0.7.
- **Negative controls.** All 25 detected. **Mutants** 5 of 5. **Sweep** 56
  parameters, 0 dead, 0 barely alive.
- **In Arena 7.29 on macOS**, through its REST API, the first time either plugin
  was in Resolume on macOS: both harvested into `presets/arena-schema.json`
  (`arena_presets.py harvest`), all twelve presets listed and each recalled exactly
  (`arena_presets.py check`), and each drawn there as a still, the Over's on a
  test picture (`arena_presets.py shots`). Never watched moving, never in Arena's
  own window, never in a show.

Assumed, or not done:

- **In Resolume on macOS, only driven through REST** (0.1.2, above). The repeat
  guard, Clock Sync's dose, the follower, `ScopedGLState` and the alpha fix are
  proven by the harness against what Arena does (draws at one time, a host's own
  GL state), not watched in Arena. Unknown there: the clock unit,
  `SetBeatInfo`'s bar phase, the FFT bins, whether events arrive as 1 then 0.
- **Windows, in Resolume Arena 7.27.1** (win-lab, Mesa llvmpipe, no GPU, no sound
  device, 2026-10-04): MSVC compiled it first time (ci.yml on the first push,
  then release.yml), and the DLLs release.yml built from the registered tree
  (85a7cd3, the commit v0.1.0 tags) load from Extra Effects, register as `SW
  Honeydew` / `HD01` / source and `SW Honeydew Over` / `HD02` / effect, all 32 +
  35 host controls match the declaration (`plugin-bench/arena/expect/honeydew.json`,
  seeded by `seed_expect.py` and annotated: Seed probed at 3 and 7, Detail probed
  at 128 only so llvmpipe never runs the 1024-cell solver, `requires: audio` on the
  three audio rows, Clock Sync under Reaction = Iodine Clock, Light Coupling under
  Catalyst = Ru(bpy)3, the drop controls under Auto Drop = 1, Seed From Clip
  inert), both render, Arena's log stays clean and Arena survives: 15 of 15 checks,
  audio skipped, ONE run. Live on the source: 12; INCONCLUSIVE 8 (Acid or Base,
  Reactor, Seed, Dish Width, Stir, Detail, Auto Drop, Drop Position), none dead --
  the waves move every frame, so the single-grab noise floor is 9.6 levels. Live on
  the Over: 21; Drop Position inconclusive.
- **Windows again for 0.1.1** (2026-10-05): the DLLs release.yml built from
  d178977 (the commit v0.1.1 tags), the expectation re-seeded with the 0.1.0
  annotations carried over and Excitability the one new row on each plugin
  (plugin-bench 0b23861): 15 of 15, 33 + 36 host controls, Arena clean and
  alive. Source: 10 live, 11 inconclusive (Excitability, Oxidant and Time-lapse
  among them), none dead; the single-grab noise floor rose from 9.6 to 48 levels,
  because the fresh dish now starts coherently and the whole field changes. Over:
  15 live, 8 inconclusive, none dead.
- **Windows for 0.1.2**: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins with every control as declared and listed and recalled all 12 presets exactly; the gate passed 15 checks and failed none (3 skipped).
- **Known, not fixed (0.1.2)**: `BrEngine` starts its worker threads every frame
  (Briggs-Rauscher only; the host's thread waits 0.70 ms); the Over's Exposure
  above 0 can push colour above alpha on half-transparent edges; the Over's clip
  coordinates are not scaled when
  the host texture is padded (`HardwareWidth != Width`).
- **The chemistry is the cited models at the cited constants**, and eleven of
  the twenty spectral peaks and a number of rate and diffusion constants are
  STAND-INS, each marked in CHEMISTRY.md. The plugin is verified against
  those models; the models are not verified against a dish.
- **The closures** (pacemakers, stirring, aeration, Flow's residence, the
  drop's mixing) are models with a stated form; nothing checks them against a
  measurement.
- **Convection** is not built.
- **The hues** the classifier names are bands chosen so the cited solutions
  land in them; a different observer or display gamut would move a boundary.
- **The bench** was taken while other builds may have shared the machine;
  the figures are the idle medians.

## Open design questions

- **Should Flow be the default?** It keeps BZ alive on stage but hides the
  run-down that is half the demonstration (the clock's last snap, the
  valentine's last pink).
- **A Drop that is a reagent choice** (thiosulfate, air, permanganate, a dab
  of catalyst) rather than the reaction's natural dose would let one reaction
  be played several ways.
- **The sync's hold** (a quarter period) is a guess at how long a transition
  must be visible before the next is sized; a musician may want it shorter.
- **Should the Over's Brightest drop position follow the clip's motion**
  (the brightest point moves) or hold the point it chose?
- **Hypomanganate**: if its spectrum and the Mn(VI)→Mn(V) step can be cited,
  the blue is one more species in the chain and the spectra pipeline already
  carries it.
- **The chemoconvection solver** (IDEAS.md) and whether a depth-resolved
  layer belongs in an FFGL plugin at all, against a 2-D closure that reads
  the same.
