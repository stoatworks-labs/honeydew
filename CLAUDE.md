# honeydew

Oscillating and clock reactions in a dish on a lightbox, for Resolume
Arena/Avenue, as two FFGL plugins from one core: `SW Honeydew` (`HD01`, source:
the dish on its lightbox) and `SW Honeydew Over` (`HD02`, effect: the clip is
the lightbox, and its light acts on the photosensitive chemistries). C++/GLSL,
CMake MODULE → two universal `.bundle`s (macOS) + Windows `.dll`s. MIT. Bundle
ids `com.stoatworks.ffgl.honeydew` and `com.stoatworks.ffgl.honeydew.over`.

Read `AGENTS.md` before touching a mechanism, a spectrum, the parameter
tables or the sync logic; `docs/CHEMISTRY.md` is where every number comes from.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Build: `cmake --build build`
- Install to Resolume: `cmake --install build` (never from `~/Projects`)
- Render the source: `./build/hdtest --out /tmp/dish.png --frames 600`
- Render the Over effect on the harness's card: `./build/hdtest --over --out /tmp/o.png`
- List parameters: `./build/hdtest --list` (`--over` for the effect's)
- Set anything by name: `./build/hdtest --set "Reaction=5" --set "Depth=0.7"` (options by element index); `--set "Break Wave=1@100"` presses it at frame 100
- A beat into the Audio buffer: `--beat` (`--music`: the beat with a hi-hat wash on top, flux
  on every frame); a raster: `--size WxH`; the clock's rate: `--fps`
- Draw every frame N times at one host time, as Resolume does: `--repeat N` (any mode)
- Film: `./build/hdtest --pipe --frames 1800 --script cues.txt | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 60 -i - take.mp4`
  (the source); `--over --pipe` takes raw RGBA frames in on stdin; `--film N` is N frames of the
  Over on its card. `--script` is the fleet's cue sheet: `frame Name value` lines, options by
  name, events pressed by a `1` (then a `0` to press again); a wrong name or value is refused.

## Verify
- Everything: `tools/verify.sh` (`VERSION_SYNC_PENDING=1` while a version bump waits
  for sync-about to regenerate `StoatworksAbout.h`; ~15 min: reserved words, glslc, the demo's
  check_shaders.py, the pin, a fresh
  universal build, both bundles through lipo/plist/codesign/oxbow probe+selftest,
  every check at 1280x720 and 320x180, the "Repeat draws" step, the cheap checks on
  Apple's software renderer at 320x180, the offline set, the negative controls, the
  mutants, the sweep, the pipe contract, the "Arena presets" step, the bench)
- **The light**: `--spectra` (no GL), `--beer`, `--over-check`.
- **BZ**: `--oregonator` (period and duty against the three-variable Oregonator
  in double), `--fieldnoyes` (plane-wave speed against the 1-D double solution
  at three acids; Field & Noyes reported), `--spiral` (one +1/−1 pair), `--photo`;
  all three at f = 2.6 through the Excitability control. `--excitable` (from the
  defaults plus Excitability 0.7, a Drop and the Break Wave button: a persistent
  pair; none at the default), `--freshstir` (a fresh dish at Stir 1 from Reset
  starts on the user's clock).
- **The clocks**: `--clock` (the snap against the Harcourt–Esson closed form, Batch
  and Flow), `--sync` (Bar sync at 120 and 97 BPM: the clock, the blue bottle,
  the chameleon).
- **The rest**: `--briggs`, `--traffic`, `--bluebottle` (and the valentine),
  `--chameleon`, `--turing`, `--stir`, `--units`.
- **The machinery**: `--timebase` (Resolume's 499 million ms, the wall-to-host
  hand-over, the substep cap), `--resize`, `--prime`, `--state` (a host with its own
  VAO, array buffer, program, six textures, framebuffer and pack/unpack alignments
  through InitGL, three frames and DeInitGL; the picture at unpack alignment 8);
  no GL: `--names`, `--transport`, `--timebase-law`, `--follower` (music analysed
  once and three times an instant: same onsets, kick, level).
- **The host's habits (0.1.2)**: `--repeats` (four scenarios drawn three times an
  instant = drawn once: pictures, state, doses, onsets, drops, readbacks; a stopped
  clock counts again after 8), `--alpha` (the Over's premultiplied clip: seed, light,
  Brightest), `--diag` (the first constructors in µs, no log folder; InitGL makes it
  through a quoted path: run it alone, the log is process-wide). verify.sh's "Repeat
  draws" step renders three takes once and at `--repeat 3` (byte for byte) and runs
  `--sync`, `--prime`, `--timebase` at `--repeat 3`.
- One raster only: add `--size WxH`. The software renderer:
  `HDTEST_RENDERER=software ./build/hdtest --beer --size 320x180` (verify runs beer,
  over-check, clock, stir, state, resize, prime and alpha there; `--repeats` is
  GPU-only, AGENTS.md).
- **The checks can fail**: `--negative` (25 wrong models; `--only NAME` for
  one), `tools/mutate.sh` (one character of GLSL and C++).
- What CI runs: `--offline` (the no-GL set, `--follower` included, and their
  negative controls) and `tools/glslc.sh`. Not `--repeats`, `--alpha`, `--diag`,
  `--state`, the "Repeat draws" step or the "Arena presets" step: those are verify.sh's.
- No dead controls: `python3 tools/sweep.py` (`--no-context` empties the context table).
- Cost: `--bench` (720p/1080p/4K, both plugins, BZ at Detail 256 and 1024, BR, the blue
  bottle; "returns in" is how long the host's thread waited for ProcessOpenGL, which a
  readback stretches; `--repeat 2` benches the double draw).
- The Arena presets are current: verify.sh's "Arena presets" step runs the kit's
  `arena_presets.py build . --check` (`ARENA_PRESETS_KIT` overrides the path; skipped
  loudly without the backend checkout).

## Notes
- **The state is two RGBA32F textures per cell** (A and B, eight channels), whose
  meaning is the reaction's (`Chemistry.h`, `FreshState`); every chemistry pass
  reads them with `texelFetch`; only the stir pass reads between texels.
- **The grid follows Detail and the raster's ASPECT, not its size**; a resize
  of the same shape keeps the state to the bit, a new shape resamples it.
- **The per-texel step is ROS2** (the harness's own scheme, L-stable, second
  order) for BZ and CDIMA; the clock, the dye family and the chameleon use exact
  sub-steps (titration, exponentials, the first-order chain). The substep is
  planned from the stability bounds and capped at 96 a frame; past the cap the
  chemistry runs slow and `Diag` logs it (`--timebase` counts it).
- **Briggs–Rauscher runs on the CPU in double** (`BrEngine`), ten species on a
  32-column grid, on worker threads: it is stirred-only in 0.1.0. It starts those
  threads every frame (known, not fixed: the host's thread waits ~0.7 ms on it).
- **Repeat draws (0.1.2)**: Resolume draws each instant 2+ times at one SetTime.
  `isRepeat()` is the fleet's guard (`kRepeatSeconds` 0.0005 on the host's time, in
  its unit once voted; `kMaxRepeats` 8, then a stopped clock counts every call
  again). On a repeat nothing steps (clock, transport, audio, Clock Sync, drops,
  chemistry): the presses are noted and the last dish is recomposited. Anything new
  that steps per frame goes after the repeat return.
- **Clock Sync never treats a dt of 0 as "off"**: only Clock Sync = Off clears the
  held dose (and the chameleon's timed one). Every repeat draw is a dt of 0.
- **The means are read back only for Clock Sync** (`readMean` while it is on for the
  clock, the dye family or the chameleon); `MeanState()` reads on demand for the
  harness and the demo. A per-frame `glGetTexImage` makes the host's thread wait for
  the GPU: `--bench`'s "returns in" column shows it.
- **Audio**: a dt of 0 moves no envelope (only the first frame may snap); compander's
  bug was a whole release per repeat draw.
- **The Over's clip is premultiplied**: the seed, step B's light and the Brightest
  thumbnail use its rgb as the light, never × alpha again.
- **`ScopedGLState` (`GLState.h`) guards InitGL, ProcessOpenGL and DeInitGL**: the
  host's viewport, clear colour, blend, depth/cull/scissor, program point size, VAO,
  array buffer, active unit, colour mask, program, units 0-3, draw and read
  framebuffers, pixel pack/unpack buffers and alignments are saved and put back
  (the host's, not 0); the passes run on unit 0, no pixel buffer, alignment 4 (the
  spectra table's rows are 164 bytes).
- **Colour is Beer–Lambert** through 41 wavelength samples of each species'
  fitted spectrum (`Spectra.cpp`) against the CIE 1931 2° observer
  (`CieTables.h`, baked by `tools/bake_cie.py`); the Over's filter matrix is
  `I + Σ W_k (T_k − 1)`, exactly the identity for an empty dish.
- **Clock Sync** holds a quarter period, then sizes the clock's thiosulfate
  from the closed form (Batch or Flow), sizes a dye shake by bisection over the
  well-mixed model, and times the chameleon's dose for its manganate peak.
- Every host parameter is 0..1 except Seed (a real integer). An option reads
  back 0..1 whatever its count: map by element index. Names are unique after
  lower-casing and removing spaces (Arena's OSC address), and none has a `/`.
- No `sin`/`cos`/`atan` in the chemistry GLSL (the advect pass's rotation is
  the one exception, bounded); randomness is PCG integer hashing.
- GLSL reserved words must not be identifiers (`verify.sh` greps the 4.10
  list and the `noise1..4` built-ins). No `M_PI`, no `far`/`near`.
- `honeydew_core` is an OBJECT library: the registrations are file-scope
  constructors nothing references.
- `StoatworksAbout.h` and `ATTRIBUTIONS.md` are generated (sync-about.py and
  sync-attributions.py in stoatworks-backend); registering added the User
  guide button, one parameter more at the end (the About block is last, so no
  control moved).

## Browser demo
- `demo/` is https://honeydew-demo.stoatworks-labs.com (Worker
  `honeydew-demo`, a ROUTE on a proxied AAAA 100:: record -- the zone's custom
  domains are full; deleting the record takes the page dark with a green
  deploy). `deploy.yml` redeploys it on a push to main; by hand:
  `cf-run npx wrangler deploy`.
- It runs the plugin's C++ (Honeydew.cpp and everything it calls, plus the FFGL
  SDK's plugin/param/shader classes) as `demo/honeydew-core.wasm`, COMMITTED,
  with the shipped GLSL under WebGL2 and the Briggs-Rauscher engine in double
  on one thread. **After changing anything under `source/`, run
  `demo/tools/build-wasm.sh`** (emscripten); `demo/tools/check_shaders.py`
  fails until you do (`demo/wasm/inputs.sha256`), and deploy.yml runs it before
  every deploy and verify.sh's "Demo" step on every run.
- `source/ArenaPresets.cpp` is not in the wasm: `demo/wasm/arena_presets_stub.cpp`
  stands in for the installer (build-wasm.sh compiles it; check_shaders.py does not
  ask for ArenaPresets.cpp as an input). The page keeps its own presets.
- `demo/shaders.js` is GENERATED: `python3 demo/tools/check_shaders.py --write`.
- The page's own parts: `demo/wasm/glue.cpp` (the host), `demo/wasm/gl_shim.cpp`
  (glShaderSource, PROGRAM_POINT_SIZE, glGetTexImage through a framebuffer),
  `demo/plugin.js` (panel, units, presets, status line).
- `demo/vendor/` is the shared kit: never edit it, re-vendor with
  `stoatworks-backend/resolume-demo/sync.sh honeydew`.

## Excitability (0.1.1)
- The Oregonator's f, 1–4 geometric, default 1.4 (the 0.1.0 dish); BZ only; appended
  after Mix (host index 27 source, 29 Over), the About block last, Reaction group.
  Past the model's own boundary (f 1.78 at the 1× recipe, slider 0.42; `chem::BZHopfF`)
  the layer is excitable and Break Wave winds spirals. A fresh BZ dish starts a touch
  above its rest state (`chem::kFreshKick`), so a stirred fresh dish starts.
- After any `source/` change: `demo/tools/build-wasm.sh`, then commit `demo/`.

## Arena presets (0.1.2)
- Twelve, all Arena-only (there is no Preset control): SW Honeydew
  (`presets/arena/Sources/SW Honeydew/`): Petri Dish Waves, Spiral Waves, Stirred
  Beaker, Iodine Clock on the Beat, Blue Bottle on the Bar, Turing Spots; SW Honeydew
  Over (`presets/arena/Video Effects/SW Honeydew Over/`): Waves over the Clip,
  Spirals over the Clip, Light-Bent Waves, Turing Filter, Iodine Flash on the Beat,
  Blue Bottle Tint on the Bar. One ledger, `HD01`
  (`arena_presets_embed(honeydew_core … HD01)`): the core is shared, so both bundles
  carry all twelve.
- **`presets/arena.json` is hand-written.** Edit it, then
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  for `presets/arena/**.xml`, compiled in by `cmake/ArenaPresets.cmake`. Commit both:
  the build only embeds the XML. Choices are by option NAME, looked up in
  `presets/arena-schema.json`.
- `keep`: Seed, Audio, Audio Drops, Audio Shakes, Detail; the Over also Mix and
  Opacity (Arena's). Reset, Drop, Break Wave and Shake are events, never carried; nor
  is the About block.
- `presets/arena-schema.json` is `arena_presets.py harvest <worktree>` against a
  running Arena; redo it when a control changes. `check` and `shots` need Arena
  restarted on the new build (it reads the preset folder once, at startup).
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the
  kit's `sync.sh`; edit the master. The constructor calls `installBundled`, which
  writes only inside Arena/Avenue, once per process, and never deletes: keep preset
  names stable once shipped. Its logger (`presetLog`) calls `diag::init` itself, so
  inside Resolume the first constructor may open the log; outside it, the
  constructor touches no disk.

## Not done yet
- Public at `github.com/stoatworks-labs/honeydew`, registered on the website
  (2026-10-04); `StoatworksAbout.h` and `ATTRIBUTIONS.md` are now generated by
  the backend's sync scripts, so edit the website's projects.json and the
  backend's attributions, not these files.
- Released v0.1.0 on 2026-10-04 (tag on 85a7cd3) and v0.1.1 on 2026-10-05 (tag on
  d178977, Excitability + the stirred start); macOS notarised, Arena gate 15/15 both. Video:
  youtube.com/watch?v=EbBfD06QFAs; browser demo honeydew-demo.stoatworks-labs.com.
  v0.1.2 next (the repeat guard, Clock Sync that doses, readback only for the sync,
  alpha, GL state, the log folder, twelve Arena presets).
- **In Resolume on macOS, only driven through REST**: v0.1.2 loaded in Arena 7.29,
  both plugins harvested, all twelve presets listed and recalled exactly
  (`arena_presets.py check`) and drawn as stills (`shots`); never watched in Arena's
  window or in a show. Plus oxbow probe and selftest. On Windows: the fleet's Arena
  gate, 15 of 15, for 0.1.0 and 0.1.1 (see AGENTS.md); v0.1.2 on Windows:
  Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins with every control as declared and listed and recalled all 12 presets exactly; the gate passed 15 checks and failed none (3 skipped). No OpenFX port. The user guide is `docs/USER-GUIDE.md`; the site
  page and `docs/USER-GUIDE.pdf` are built from it by the website's
  `scripts/build_guides.py honeydew`.
- **Convection is not built**: the control is declared by neither plugin
  (AGENTS.md). Chemoconvection's `--rayleigh` and `--chemoconvection` do not exist.

## Diagnostics

`source/Diag.{h,cpp}` is a log file only, with no crash handler (this runs
inside Resolume). It records which shader failed to compile, the GL
vendor/renderer, and when the substep cap bites. InitGL calls `diag::init`; the
folder is made with mkdir(2) per component, never a shell (0.1.2: `mkdir -p`
through `std::system` broke on a quote in the path). `HONEYDEW_LOG_DIR` moves it
(`--diag` uses that).

    ~/Library/Logs/honeydew/honeydew.YYYY-MM-DD.log
