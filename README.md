# animator
# Animator: a programmable physics sandbox

Animator is a browser app for **program-generated animated drawings**. You write a
small Gleam-like program in the built-in editor, and the app parses and runs it
with its own interpreter and animates the result on a canvas, line by line.

This version adds a **physics sandbox**. Balls fall under gravity and bounce,
roll and collide with each other. They react to lines drawn by your code and to
ramps you **draw by hand with the mouse**.

Built for UC Berkeley CS 61A (Animator project), with an original Phase 3 extension.

---

## Features

### Write code, get an animation
- A code editor on the left and a live canvas on the right. The drawing updates
  on every keystroke.
- Programs define a `draw(shape_slider: Int) -> List(Path)` function. Each `Path`
  is a shape plus a **start time**, an **end time** (in tenths of a second) and a
  **thickness**. The canvas reveals each path between its start and end time.
- Errors in parsing or running the code are shown under the canvas instead of
  crashing the app.

### A small language with its own interpreter
The app runs its own evaluator, written in Gleam, which supports:
- integers, booleans, lists (including `[a, b, ..rest]`) and records (`Point`,
  `Line`, `Path`, `Ball`)
- `let` bindings, `case` expressions with pattern matching (including list
  patterns), and field access (`p.x`)
- user-defined functions, **recursion**, and **anonymous functions** (closures with
  lexical scoping)
- built-in functions, plus a step limit so runaway programs can't freeze the page

### Animation controls
- **Shape slider:** passed into `draw`, so one program can produce a whole family
  of drawings.
- **Speed slider:** from -3x to 3x. Negative speeds play the animation backward.
- **Restart:** replays the drawing from the beginning.

### Drawing library
- A drop-down menu of saved drawings. It starts with built-in examples, and you can
  create new ones with **+ New drawing…**.
- Every edit is saved automatically to the browser's `localStorage`, including code
  that doesn't parse yet. After a reload, every drawing comes back exactly as it
  was, and the same drawing is open.

---

## The physics sandbox (Phase 3 extension)

### Balls in code
Add a ball to a drawing with the `Ball` shape, giving its starting position and
starting velocity:

```gleam
fn draw(shape_slider: Int) -> List(Path) {
  [
    // A ramp from the upper left down toward the middle
    Path(Line(Point(-400, -300), Point(0, 0)), 0, 10, 4),
    // A ball launched to the right, starting just above the ramp
    Path(Ball(Point(-380, -400), Point(shape_slider, 0)), 0, 200, 12),
  ]
}
```

Every `Line` in the drawing is a solid wall. Because the shape slider can control
launch speed, angle or the number of balls, one program becomes an adjustable
marble run.

### Draw ramps with the mouse
A toolbar above the canvas has these tools:

| Tool | What it does |
| --- | --- |
| **Draw ramp** | Click and drag to draw a freehand stroke. When you release, it is smoothed into connected segments that balls collide with. |
| **Drop ball** | Click to drop a ball, or drag to launch it, with an arrow showing direction and speed. |
| **Erase** | Click a stroke to remove it. |
| **Undo** | Undo the last sketch change. |
| **Clear sketch** | Remove all hand-drawn strokes and balls from this drawing. |

Hand-drawn strokes appear in a different style from code-drawn lines. They are
**saved with each drawing**, survive code edits and page reloads, and still work
with old saves that have no sketch.

### Realistic physics
- **Gravity, bouncing and friction:** balls lose energy on impact, settle, and
  **roll** along slopes instead of jittering or sinking into them.
- **Ball radius:** collisions use the whole circle, not just its center. Balls roll
  smoothly over corners and the joints between stroke segments.
- **Continuous collision detection:** fast balls can't tunnel through thin ramps.
- **Ball-to-ball collisions** conserve momentum.
- **Fixed timestep with substeps:** the same scene always plays out exactly the
  same way.
- **Safety limits:** a cap on the number of balls and simulation steps, and balls
  that leave the screen are removed.

### Works with the clock
The whole simulation is **precomputed** whenever the scene changes: on a code
edit, or when you finish a stroke, erase or drop a ball. The canvas then shows
the state at the current animation time. As a result:
- the speed slider, **rewind** (negative speed) and Restart all work on physics
- drawing stays smooth, because the simulation reruns only when you release the
  mouse, not on every mouse movement

### Example drawings
New examples in the drawing menu show off the sandbox, such as a **marble run** of
ramps, a **plinko / Galton board** of pegs, and a **Newton's-cradle-style** row of
colliding balls. Each uses the shape slider to change the setup.

---

## Running it

Requires [Gleam](https://gleam.run) (1.14 or newer) and Node.js.

```sh
gleam deps download   # install dependencies
gleam test            # run the test suite
```

Start the app with the course's dev command (`gleam dev`) and open the address it
prints in your browser.

---

## Project structure

| File | Role |
| --- | --- |
| `src/app.gleam` | The Lustre app: model, update, view, sliders, drawing menu and sandbox toolbar |
| `src/parser.gleam` | Parses user programs into expressions |
| `src/evaluator.gleam` | The interpreter: environments, function calls, closures, pattern matching |
| `src/builtins.gleam` | Built-in functions available to user programs |
| `src/drawing.gleam` | Calls the user's `draw` and converts the result into `Path`s |
| `src/shape.gleam` | Drawing types: `Point`, `Shape` (`Line`, `Ball`) and `Path` |
| `src/render.gleam` / `src/canvas.mjs` | Converts paths for the canvas and runs the animation clock |
| `src/data.gleam` | The drawing library: saving and loading through `localStorage` |
| `src/examples.gleam` | The drawings a new browser starts with |
| `extension.txt` | Description of the Phase 3 extension |

The physics simulation and mouse-input code are spread across the app and canvas
modules. See `extension.txt` for the exact design.

---

## Design constraints

To stay compatible with the course autograder, the extension adds a **new `Shape`
variant** (`Ball`) instead of changing `Point`, `Line` or `Path`. It also keeps
every existing function signature and test ID (`animation-canvas`, `shape-slider`,
`speed-slider`, `drawing-select`), so all original tests (q1–q12) still pass.
