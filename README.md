# chladni // modal

A Chladni plate simulator in a single dependency-free HTML file. A thin plate is
driven at a frequency, its vibration is built from a superposition of the
plate's modes, and grains of sand are bounced off the moving regions until they
settle on the nodal lines.

Open `index.html` in a browser. There is no build step.

## Views

A switch at the top of the panel picks one of two simulations:

- **Chladni plate** — the modal plate described below.
- **Interference** — an open sheet with up to five point drivers. Each driver
  sends out circular waves at its own frequency (in hertz), phase, amplitude,
  falloff and taper; there are no modes and no reflections, the waves only add
  where they meet. The sheet shows the moving waves or the time-averaged pattern,
  square or round, flat or in 3d relief (with an adjustable slab thickness),
  in the shared palette or a custom gradient with its own editor (Sand → Rendering → sheet colours),
  optionally with contour lines (with or without the colours under them), and the sand
  (off at first in this view) settles where the waves cancel. Wave speed and sheet size set the ripple length (λ = speed / f).
  Drivers at the same frequency make a still pattern; at different frequencies
  the pattern drifts at the beat, and pairs that beat much faster than the
  averaging time stop patterning together. Output plays each driver as a sine,
  and MIDI notes can play the drivers, one note per driver, with the oldest note
  stolen when every voice is busy.

The interference view has its own tabs, **Drivers** (audio, the five drivers,
LFOs) and **Field** (what is shown, sheet shape, wave speed, sheet size, ripple
motion, averaging time, taper curve), in place of Plate and Drive. Sand and
Setup are shared; controls that only apply to the plate are hidden there.

## Panel

In the Chladni plate view the controls are split into four tabs.

- **Plate** — shape, edge condition (free, simply supported, clamped, mixed),
  aspect ratio and size; real units (material, size, thickness) for physical
  frequencies; the excitation point; and the list of modes, with a spectrum
  strip that shows the drive partials against the plate's modes.
- **Drive** — presets, waveform, audio output, an EQ with an equal-loudness
  curve, and LFOs that can modulate any mappable parameter.
- **Sand** — grain style, count and behaviour, rendering, and the 2d / 3d view.
  In 3d, smooth styles ride on a surface that moves with the plate's
  displacement (the plate itself can be hidden, leaving only the lines), and
  grains hop above a flat plate as high as it shakes under them. Drag to
  orbit, ctrl-scroll to zoom, or set an auto orbit.
- **Setup** — MIDI (notes and CC mapping), PNG, SVG and video export at a fixed
  frame aspect and resolution, key reference,
  and an **About** section that explains the physics.

## Keys

| Key | Action |
|-----|--------|
| `/` or `ctrl-k` | find any parameter |
| `←` `→` | frequency |
| `↑` `↓` | previous / next mode |
| `1`–`9` | the first nine modes (held: momentary) |
| `space` | pause |
| `r` / `g` | scatter grains / randomize |
| `m` | momentary mode |
| `d` / `f` / `y` | grains / field mode / style |
| `t` | 2d / 3d view |
| `s` / `v` | save PNG / record video |
| `h` | show or hide the panel |

In the interference view, `←` `→` move the selected driver a semitone (an
octave with shift), `↑` `↓` select a driver, `1`–`5` switch drivers on and
off, `f` cycles wave / pattern / off and `g` randomizes the drivers. Drag a
driver's dot to move it; scroll sweeps the selected driver.

On the plate: drag to move the driver, shift-click to pin a damping finger,
scroll to sweep the frequency. In 3d, drag orbits the camera, alt-drag moves
the driver, ctrl-scroll zooms and double-click resets the camera. Double-click a slider to reset it, double-click
a readout to type a value, and use ☆ to pin a parameter under the plate.

Typing `intro` in the search starts a guided introduction that unlocks the
controls one level at a time; progress is kept per browser.

## Storage

Folded sections, pins, LFOs, MIDI mappings and intro progress are kept in
`localStorage`. Nothing leaves the browser.
