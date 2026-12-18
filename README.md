# RZUI Examples

Explore **60 standalone RZUI 2 scripts** for [Rinzu Terminal](https://github.com/remi0753/rinzu-terminal). Start with a five-line greeting, sketch with the mouse, or watch eight planets spin as they orbit the Sun. Each file in [src](src) runs on its own.

## Quick start

Open a foreground pane in Rinzu Terminal on macOS with RZUI 2 support.

```sh
git clone https://github.com/remi0753/rzui-examples.git
cd rzui-examples
rzui check src/21-meteors.rzui
rzui run src/21-meteors.rzui
```

Click the panel to give it keyboard focus. Press **Space** to pause or resume any example from **18 through 60**. Press **Esc** to close the panel before running another script.

```sh
rzui run src/01-hello.rzui
rzui run src/14-sketch.rzui
rzui run src/24-japan-quake.rzui
```

If the panel does not open, run `rzui capabilities --json` and check that `script.run` is `true`. If the shell cannot find `rzui`, follow the [Rinzu Terminal setup instructions](https://github.com/remi0753/rinzu-terminal#readme).

## Featured animations

Click a preview or title to open its source. The [GIFs](preview) show frames recorded from the RZUI VM. You only need the script to run each example.

| Preview                                                                                                                      | What to try                                                                                                                                                                                                                                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [![Meteors streaking over a mountain ridge](preview/21-meteors.gif)](src/21-meteors.rzui)                                    | [**21 Meteor shower**](src/21-meteors.rzui)<br>Click to restart the shower. The `flash` timer tracks seconds since the shower began. Each trail connects earlier positions of a meteor.                                                                                                                                                |
| [![Waves washing onto a beach at sunset](preview/22-shore.gif)](src/22-shore.rzui)                                           | [**22 Sunset beach**](src/22-shore.rzui)<br>Watch the seabirds, reflections and surf move at different speeds. Change `1.65` in `sin(t * 1.65 + 0.025 * x)` to adjust how fast the water laps the shore.                                                                                                                               |
| [![Wi-Fi wavefronts passing through a furnished living room](preview/23-living-room-wifi.gif)](src/23-living-room-wifi.rzui) | [**23 Living room Wi-Fi**](src/23-living-room-wifi.rzui)<br>Waves spread from the white access point at the upper left. The bookcase cuts the modeled intensity to a quarter and the sofa to half. Click to switch between furniture attenuation (green light) and distance alone (amber). The model omits reflection and diffraction. |
| [![Two seismic wavefronts moving across Japan](preview/24-japan-quake.gif)](src/24-japan-quake.rzui)                         | [**24 Seismic waves across Japan**](src/24-japan-quake.rzui)<br>Click to move the epicenter. Each white station turns cyan when the P wave arrives and orange when the S wave arrives. The waves travel at 48 and 28 pixels per second, respectively, across a uniform plane on a hand-drawn map.                                      |
| [![Eight planets in orbit with close-ups of their rotation](preview/25-solar-system.gif)](src/25-solar-system.rzui)          | [**25 Planetary orbits and rotation**](src/25-solar-system.rzui)<br>Follow the light and dark dots in the bottom row. From left to right, the planets are Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus and Neptune. Click to toggle the close-ups. Sizes, distances and periods are scaled for visibility.                     |

These simplified models illustrate how the effects work. Do not use them to predict Wi-Fi coverage or earthquake arrival times.

## Example index

For a first edit, change the greeting in [01](src/01-hello.rzui), move the dumplings in [03](src/03-dango.rzui), then adjust the bounce in [18](src/18-bounce.rzui). Examples [21–25](#featured-animations) appear in the gallery above.

### 01–10 Text and graphics

| Script                                     | What it demonstrates                                                | Controls                           |
| ------------------------------------------ | ------------------------------------------------------------------- | ---------------------------------- |
| [01 Hello, RZUI!](src/01-hello.rzui)       | Place colored text at a cell coordinate.                            | —                                  |
| [02 Centered text](src/02-center.rzui)     | Recalculate the label position when the pane changes size.          | Resize the pane.                   |
| [03 Three-color dango](src/03-dango.rzui)  | Layer circles over a skewer to draw three rice dumplings.           | —                                  |
| [04 Sine curve](src/04-sine.rzui)          | Convert pixel coordinates to angles and back.                       | —                                  |
| [05 Woven pattern](src/05-weave.rzui)      | Alternate the top thread using odd and even rows and columns.       | —                                  |
| [06 Rosette](src/06-rosette.rzui)          | Use a single-argument function to plot a polar curve.               | —                                  |
| [07 Star chart](src/07-constellation.rzui) | Reset the random seed to reproduce the same sky.                    | —                                  |
| [08 Twilight hills](src/08-twilight.rzui)  | Build a gradient from a row palette and reuse the background.       | —                                  |
| [09 Pixel cat](src/09-pixel-cat.rzui)      | Read each row as a bit mask and stamp the pixels at a larger scale. | —                                  |
| [10 Battery gauge](src/10-charge.rzui)     | Read a number in `on data()` and convert it to bars.                | Edit the default charge of `0.65`. |

### 11–20 Input and timing

| Script                                        | What it demonstrates                                                    | Controls                                                               |
| --------------------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| [11 Paper lantern](src/11-lantern.rzui)       | Use one Boolean to change the light and the background.                 | Space toggles the light.                                               |
| [12 Volume meter](src/12-level.rzui)          | Keep keyboard input within the meter’s range.                           | ← and → adjust the level.                                              |
| [13 Map pin](src/13-pin.rzui)                 | Place the tip of a pin at the pointer coordinates.                      | Click to move the pin.                                                 |
| [14 Sketchpad](src/14-sketch.rzui)            | Store brush strokes in a grid and color them with a palette.            | Drag to draw. Press → to change color or Space to clear.               |
| [15 RGB mixer](src/15-rgb.rzui)               | Combine three color channels using sliders over an image.               | Drag the sliders. From top to bottom they control red, green and blue. |
| [16 One-minute timer](src/16-minute.rzui)     | Count down with 60 dots around a dial.                                  | Space pauses, resumes or restarts. Press ← to reset.                   |
| [17 Metronome](src/17-metronome.rzui)         | Change the tempo without making the pendulum jump.                      | ← and → set the tempo from 40 to 180 BPM.                              |
| [18 Bouncing ball](src/18-bounce.rzui)        | Repeat a parabolic arc and darken the shadow near the floor.            | Space                                                                  |
| [19 Lissajous figure](src/19-lissajous.rzui)  | Trace a fading path with different horizontal and vertical frequencies. | Space                                                                  |
| [20 Rolling circle](src/20-rolling-ring.rzui) | Follow a point on a small circle rolling inside a larger one.           | Space                                                                  |

### 26–35 Everyday scenes

| Script                                      | What it demonstrates                                             |
| ------------------------------------------- | ---------------------------------------------------------------- |
| [26 Night train](src/26-night-train.rzui)   | Move lit train cars across a viaduct in front of a city skyline. |
| [27 Snowy cabin](src/27-snow-cabin.rzui)    | Give nearby snowflakes a larger size and a faster fall.          |
| [28 Rain on a pond](src/28-rain-pond.rzui)  | Start an elliptical ripple as each raindrop hits the water.      |
| [29 Fireflies](src/29-fireflies.rzui)       | Pair each flickering light with a rippling reflection.           |
| [30 Koi pond](src/30-koi.rzui)              | Orient each fish’s body, tail and spots along its path.          |
| [31 Ferris wheel](src/31-ferris-wheel.rzui) | Keep the gondolas upright as the wheel turns.                    |
| [32 Hot air balloons](src/32-balloons.rzui) | Vary drift speed with distance to give the scene depth.          |
| [33 Wind farm](src/33-wind-farm.rzui)       | Taper each turbine blade from the hub to the tip.                |
| [34 Fireworks](src/34-fireworks.rzui)       | Time the launch, burst and fall of the sparks.                   |
| [35 Coffee steam](src/35-coffee.rzui)       | Make the steam thinner and fainter as it rises.                  |

### 36–45 Waves, motion and diffusion

| Script                                        | What it demonstrates                                                           | Controls                                     |
| --------------------------------------------- | ------------------------------------------------------------------------------ | -------------------------------------------- |
| [36 Moon phases](src/36-moon.rzui)            | Calculate the width of the sunlit region at each latitude.                     | Space                                        |
| [37 Doppler effect](src/37-doppler.rzui)      | Expand each wavefront from the source’s position when it emitted the wave.     | Space                                        |
| [38 Beats](src/38-beats.rzui)                 | Add two waves of nearby frequencies and watch the amplitude of their sum.      | Space                                        |
| [39 Standing wave](src/39-standing-wave.rzui) | Find the stationary nodes of a string with fixed ends.                         | Click to cycle through modes 1–6.            |
| [40 Damped spring](src/40-damped-spring.rzui) | Integrate the restoring force and velocity-dependent drag in small time steps. | Click to release the mass from a new height. |
| [41 Random walk](src/41-random-walk.rzui)     | Let each particle choose a direction at every step inside a bounded area.      | Click to gather all particles.               |
| [42 Heat diffusion](src/42-heat.rzui)         | Spread heat by averaging each cell with its four neighbors.                    | Drag to add heat.                            |
| [43 Ink vortex](src/43-vortex.rzui)           | Carry fading dye through a rotating velocity field.                            | Drag to add ink.                             |
| [44 Bar magnet](src/44-magnet.rzui)           | Trace stylized field lines between the poles.                                  | Space                                        |
| [45 Double helix](src/45-double-helix.rzui)   | Draw the far strand first and enlarge the nearer beads.                        | Space                                        |

### 46–55 Patterns and algorithms

| Script                                           | What it demonstrates                                                        | Controls                                                          |
| ------------------------------------------------ | --------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| [46 Conway’s Game of Life](src/46-life.rzui)     | Count eight neighbors and write each new generation to a separate grid.     | Click to toggle a cell.                                           |
| [47 Falling sand](src/47-falling-sand.rzui)      | Scan from the bottom up so a grain can fall only one row per step.          | Click to move the inlet. Click near the bottom to clear the sand. |
| [48 Bubble sort](src/48-bubble-sort.rzui)        | Compare adjacent bars and move the tallest remaining bar to the right.      | Click to generate a new array.                                    |
| [49 Sierpiński triangle](src/49-chaos-game.rzui) | Choose a random vertex and plot the midpoint between it and the last point. | Click to start from a new point.                                  |
| [50 Sunflower seeds](src/50-phyllotaxis.rzui)    | Turn by the golden angle as each new seed pushes the others outward.        | Space                                                             |
| [51 Prime spiral](src/51-prime-spiral.rzui)      | Arrange integers in a spiral and highlight the primes.                      | Click to restart.                                                 |
| [52 Fourier series](src/52-fourier.rzui)         | Combine odd harmonics to approximate a square wave.                         | Click to change the number of terms.                              |
| [53 Maze generator](src/53-maze.rzui)            | Carve paths into unvisited rooms and use a stack to backtrack.              | Click to generate a new maze.                                     |
| [54 Cellular automaton](src/54-cellular.rzui)    | Compute each row from groups of three cells in the row above.               | Click to switch between rules 90 and 30.                          |
| [55 Barnsley fern](src/55-fern.rzui)             | Choose among four affine transformations to grow a fern.                    | Click to redraw.                                                  |

### 56–60 Combining motion and light

| Script                                        | What it demonstrates                                                         |
| --------------------------------------------- | ---------------------------------------------------------------------------- |
| [56 Total solar eclipse](src/56-eclipse.rzui) | Dim the sky to reveal the stars and corona as the Moon covers the Sun.       |
| [57 Aurora](src/57-aurora.rzui)               | Combine two traveling waves to shape a curtain of light.                     |
| [58 Jellyfish](src/58-jellyfish.rzui)         | Offset the motion of the tentacles from the pulse of the bell.               |
| [59 Crosswalk](src/59-crosswalk.rzui)         | Use one clock to coordinate the car, traffic light and pedestrian.           |
| [60 Pendulum wave](src/60-pendulum-wave.rzui) | Watch pendulums with different periods fall back into step every 20 seconds. |

## How a script works

The smallest example needs only `on draw()`. Both text and images use the top-left corner as the origin. Moving right increases x, and moving down increases y.

```rzui
rzui 2;

on draw() {
    text(1, 1, "Hello, RZUI!", #79e3c5);
}
```

- Use `state` to keep values between frames and `let` for local calculations.
- Set the canvas size and frame rate in `on setup()`. Use `image` for pixels or `layers` to overlay text and controls on an image.
- Advance the animation in `on update(dt)`. The argument `dt` gives the elapsed time in seconds. It is zero on the first frame and after a resize.
- Draw the current state in `on draw()`. Use `text` for terminal cells and `pixel` or `circle` for images.
- Handle pointer and keyboard input in `on pointer` and `on key`. See the [RZUI 2 language reference](https://github.com/remi0753/rinzu-terminal/blob/main/packages/rzui-vm/README.md) for hook signatures and built-in functions.

## Check all scripts

```sh
for script in src/*.rzui; do
    rzui check "$script" || break
done
```

`rzui check` performs static checks. Use `rzui run` to see the drawing and try the controls.
