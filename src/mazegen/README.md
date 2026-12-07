# mazegen

> Reusable maze generation and solving library for Python 3.10+

**mazegen** is the standalone engine extracted from the *A-Maze-ing* project.
It generates random mazes with one of four algorithms, solves them with BFS,
and gives you direct access to the resulting grid. Generation and solving can
also be run step by step for animation, and the pipeline can be extended with
your own algorithms, solvers and hooks.

The package has no third-party dependencies.

---

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [Coordinates and walls](#coordinates-and-walls)
- [MazeConfig](#mazeconfig)
- [MazeGenerator](#mazegenerator)
- [MazeSolver](#mazesolver)
- [Maze and Cell](#maze-and-cell)
- [Algorithms](#algorithms)
- [Hooks](#hooks)
- [Errors](#errors)
- [Building from source](#building-from-source)

---

## Installation

Install the pre-built wheel from the repository root:

```bash
pip install mazegen-1.0.0-py3-none-any.whl
```

To build the wheel yourself, see [Building from source](#building-from-source).

---

## Quick Start

```python
from mazegen import MazeGenerator, MazeSolver
from mazegen.models.maze_config import MazeConfig

cfg = MazeConfig(
    width=20,
    height=15,
    algo="dfs",           # "dfs" | "prim" | "kruskal" | "wilson"
    entry_point=(0, 0),
    exit_point=(19, 14),
    seed=42,              # omit for a random seed
)

maze = MazeGenerator.create(cfg)
path = MazeSolver.solve(maze)   # list[Cell] from entry to exit, [] if unsolvable

print(f"Seed: {maze.seed}, algorithm: {maze.algo}")
print(f"Path: {len(path)} cells, {len(path) - 1} moves")
```

To turn the path into compass letters, see
[Path to directions](#path-to-directions).

---

## Coordinates and walls

- `x` is the column (0 = left), `y` is the row (0 = top).
- The grid is stored row by row: `maze.grid[y][x]`.
- `cell.walls` is a 4-bit mask of **closed** walls. A fresh cell is `0xF`
  (all walls closed), and a fully open cell is `0x0`.

The value of `cell.walls` follows the usual on-screen convention, where the
grid is printed row by row and `x` grows to the right:

| Bit | Value | Closed wall on screen | Neighbour     |
|-----|-------|-----------------------|---------------|
| 0   | `0x1` | top                   | `(x, y - 1)`  |
| 1   | `0x2` | right                 | `(x + 1, y)`  |
| 2   | `0x4` | bottom                | `(x, y + 1)`  |
| 3   | `0x8` | left                  | `(x - 1, y)`  |

So `f"{cell.walls:X}"` gives the hex digit for the output file directly.

> **Note: the names of the `Cell` wall constants.** Inside the library the
> constants are named in a frame where `x` points "south". Their values are
> correct for the table above, but the names do not match the on-screen
> sides:
>
> | Constant     | Value | Side on screen |
> |--------------|-------|----------------|
> | `Cell.WEST`  | `0x1` | top            |
> | `Cell.SOUTH` | `0x2` | right          |
> | `Cell.EAST`  | `0x4` | bottom         |
> | `Cell.NORTH` | `0x8` | left           |
>
> To get the wall between two cells, use `cell.has_wall(...)` with the
> constant from this table, or compare raw bits with the first table.

---

## MazeConfig

A plain `dataclass` that holds all generation parameters.

```python
from mazegen.models.maze_config import MazeConfig
```

| Field         | Type                             | Default | Description |
|---------------|----------------------------------|---------|-------------|
| `width`       | `int`                            | —       | Width in cells. Required. |
| `height`      | `int`                            | —       | Height in cells. Required. |
| `algo`        | `str \| type[MazeAlgorithm]`     | `"dfs"` | Algorithm name or class. See [Algorithms](#algorithms). |
| `entry_point` | `tuple[int, int]`                | `(0, 0)`| `(x, y)` of the entry cell. |
| `exit_point`  | `tuple[int, int] \| None`        | `None`  | `(x, y)` of the exit cell. `None` means the bottom-right corner, `(width - 1, height - 1)`. |
| `seed`        | `int \| None`                    | `None`  | Random seed. If `None`, a random seed is picked and **written back into the config**. The seed that was used is also stored in `maze.seed`. |
| `hooks`       | `list[MazeHook] \| None`         | `None`  | Pre- and post-generation hooks. See [Hooks](#hooks). |

Minimal config:

```python
cfg = MazeConfig(width=10, height=10)
# algo="dfs", entry (0, 0), exit (9, 9), random seed, no hooks
```

Fully specified:

```python
from mazegen.hooks import Add42Pattern, BreakPerfect

cfg = MazeConfig(
    width=30,
    height=20,
    algo="wilson",
    entry_point=(0, 0),
    exit_point=(29, 19),
    seed=1337,
    hooks=[Add42Pattern(), BreakPerfect(percent=0.08, seed=1337)],
)
```

Because a random seed is written back into `cfg.seed`, reusing the same
config object produces the same maze again. To get a new random maze, set
`cfg.seed = None` before each call.

---

## MazeGenerator

```python
from mazegen import MazeGenerator
```

### `MazeGenerator.create(config) -> Maze`

Builds and returns the finished maze. The steps are:

1. Create an empty grid (all walls closed).
2. Run the `"pre"` hooks.
3. Check that blocked cells do not split the maze into parts.
4. Run the algorithm with the seed.
5. Set `maze.seed` and `maze.algo`.
6. Run the `"post"` hooks.
7. Check entry and exit (not identical, not blocked).

```python
maze = MazeGenerator.create(cfg)
```

### `MazeGenerator.create_animated(config) -> Generator[Maze, None, None]`

Runs the same steps but yields the maze after every carving step. You get
**the same `Maze` object every time**, changed in place. Render it at each
step, and copy it if you want to keep snapshots.

```python
for maze in MazeGenerator.create_animated(cfg):
    render(maze)   # your own drawing function
```

Post-hooks, `maze.seed`/`maze.algo` and the entry/exit check run **after**
the last yield. They only happen if you run the generator to the end.

---

## MazeSolver

```python
from mazegen import MazeSolver
```

### `MazeSolver.solve(maze, algo="bfs") -> list[Cell]`

Returns the shortest path from `maze.entry` to `maze.exit` as a list of cells,
entry and exit included. Returns `[]` if there is no path.

`algo` is either a name from `MazeSolver.SOLVER_MAP` (only `"bfs"` is built
in) or a subclass of `BaseMazeSolver`.

```python
path = MazeSolver.solve(maze)
if path:
    print(f"{len(path) - 1} moves")
else:
    print("No path")
```

### `MazeSolver.solve_animated(maze, algo="bfs")`

Yields `(cells, is_final)` tuples in two phases:

| Phase        | `is_final` | `cells` |
|--------------|------------|---------|
| Search       | `False`    | All cells discovered so far, in the order BFS found them. |
| Path reveal  | `True`     | The first 1, 2, …, N cells of the final path. The last tuple holds the whole path. |

If the exit cannot be reached, the last tuple is `([], False)`.

```python
for cells, is_final in MazeSolver.solve_animated(maze):
    if is_final:
        draw_path(cells)
    else:
        draw_explored(cells)
```

### Path to directions

The output format of A-Maze-ing uses the on-screen directions:
`N` = up (`y - 1`), `E` = right (`x + 1`), `S` = down (`y + 1`), `W` = left (`x - 1`).

```python
from mazegen.models.cell import Cell

STEP_TO_LETTER = {(0, -1): "N", (1, 0): "E", (0, 1): "S", (-1, 0): "W"}


def path_to_directions(path: list[Cell]) -> str:
    """Convert a list of adjacent cells into a string like 'EESSW'."""
    return "".join(
        STEP_TO_LETTER[(b.x - a.x, b.y - a.y)]
        for a, b in zip(path, path[1:])
    )


print(path_to_directions(MazeSolver.solve(maze)))
```

### Custom solver

Subclass `BaseMazeSolver` and implement `solve()`. Override `solve_step()` if
you want animation; by default it yields the final path once.

```python
from mazegen.interfaces import BaseMazeSolver
from mazegen.models.cell import Cell


class MySolver(BaseMazeSolver):
    name = "my_solver"

    def solve(self) -> list[Cell]:
        # self.maze is the maze to solve
        ...


path = MazeSolver.solve(maze, algo=MySolver)
```

---

## Maze and Cell

### `Maze`

```python
from mazegen.models.maze import Maze
```

| Attribute | Type               | Description |
|-----------|--------------------|-------------|
| `width`   | `int`              | Width in cells |
| `height`  | `int`              | Height in cells |
| `grid`    | `list[list[Cell]]` | Rows of cells, `grid[y][x]` |
| `entry`   | `Cell`             | Entry cell |
| `exit`    | `Cell`             | Exit cell |
| `seed`    | `int \| None`      | Seed used for generation |
| `algo`    | `str \| None`      | Name of the algorithm used |

| Method | Description |
|--------|-------------|
| `get_cell(x, y) -> Cell \| None` | Cell at column `x`, row `y`, or `None` if out of bounds. |
| `get_unvisited() -> list[Cell]` | All cells that are neither visited nor blocked. |
| `add_blocked_cells(cells, offset=(0, 0))` | Mark the cells at `(x + ox, y + oy)` as blocked. Positions outside the grid are ignored. |
| `open_entry_exit()` | Remove the outer border wall of the entry and exit cells. Raises `ValueError` if one of them is not on the border. Not called by `create()`. |

### `Cell`

```python
from mazegen.models.cell import Cell
```

| Attribute | Type   | Description |
|-----------|--------|-------------|
| `x`       | `int`  | Column (0 = left) |
| `y`       | `int`  | Row (0 = top) |
| `walls`   | `int`  | 4-bit mask of closed walls, see [Coordinates and walls](#coordinates-and-walls) |
| `visited` | `bool` | Used by the algorithms during generation |
| `blocked` | `bool` | `True` for cells of the "42" pattern or a blocked area. Blocked cells keep all four walls. |

| Method | Description |
|--------|-------------|
| `has_wall(direction) -> bool` | `True` if the wall is closed. |
| `remove_wall(direction)` | Open one wall of this cell only. |
| `remove_walls_between(other, force=False)` | Open the wall between two adjacent cells, on both sides. Does nothing if one of them is blocked, unless `force=True`. Raises `MazeWallError` if the cells are not adjacent. |

Two cells are equal if they have the same `(x, y)`, and cells can be used as
dict keys or set members.

Print the maze as hex, one digit per cell:

```python
for row in maze.grid:
    print("".join(f"{cell.walls:X}" for cell in row))
```

---

## Algorithms

| Name        | Class                  | Result |
|-------------|------------------------|--------|
| `"dfs"`     | `DFSMazeGenerator`     | Long, winding corridors, few dead ends. Default. |
| `"prim"`    | `PrimMazeGenerator`    | Short branches and many dead ends. |
| `"kruskal"` | `KruskalMazeGenerator` | Evenly spread branches (Union-Find). |
| `"wilson"`  | `WilsonMazeGenerator`  | Uniform spanning tree, no bias. Slower on large grids. |

Without a `BreakPerfect` hook, all four produce a *perfect* maze: exactly one
path between any two free cells.

You can also pass the class:

```python
from mazegen.algo.prim import PrimMazeGenerator

maze = MazeGenerator.create(MazeConfig(width=15, height=15, algo=PrimMazeGenerator))
```

### Custom algorithm

Subclass `MazeAlgorithm`. The constructor receives the maze as `self.maze`.

```python
from typing import Generator
from mazegen.interfaces import MazeAlgorithm
from mazegen.models.maze import Maze


class MyAlgo(MazeAlgorithm):
    name = "my_algo"            # stored in maze.algo

    def generate(self, seed: int) -> None:
        # Open walls with cell.remove_walls_between(neighbour).
        # self._get_neighbors(cell, visited=False) returns free,
        # non-blocked neighbours; self._reset_visited() clears flags.
        ...

    # Optional: yield self.maze after each step for create_animated().
    # Without it, the whole maze is yielded once.
    def generate_step(self, seed: int) -> Generator[Maze, None, None]:
        ...


cfg = MazeConfig(width=10, height=10, algo=MyAlgo)
```

Blocked cells must not be opened: `remove_walls_between` already skips them.

---

## Hooks

A hook is any callable object with a `stage` attribute (`"pre"` or `"post"`)
that takes a `Maze` and returns a `Maze` (the `MazeHook` protocol):

- `"pre"` hooks run on the empty grid, before the algorithm. Use them to
  block cells.
- `"post"` hooks run on the finished maze. Use them to change walls.

Hooks of the same stage run in list order.

```python
from mazegen.hooks import Add42Pattern, AddBlockedArea, BreakPerfect
```

### `Add42Pattern()` — pre

Blocks cells that form a "42" (7 × 5 cells) in the centre of the maze.
Raises `MazeSizeError` if the maze is smaller than 8 wide or 7 high.
If the entry or exit falls on the pattern, `create()` raises
`InvalidEntryExitError`.

```python
cfg = MazeConfig(width=20, height=15, hooks=[Add42Pattern()])
```

### `AddBlockedArea(start, width, height, maze_resize=False)` — pre

Blocks a rectangle of `width × height` cells.

`start` is either `(x, y)` of the top-left corner or a string `"X:Y"`:

- `X`: `left`, `center`, `right` or a number
- `Y`: `top`, `center`, `bottom` or a number

With `maze_resize=True`, the maze is first enlarged by `width × height`.
Raises `MazeSizeError` if the area does not fit.

```python
hook = AddBlockedArea(start=(2, 2), width=4, height=3)
hook = AddBlockedArea(start="center:center", width=4, height=3)
```

### `BreakPerfect(percent=0.1, seed=None)` — post

Opens a random share of the remaining inner walls, which creates loops and
several paths. Outer border walls and walls of blocked cells are kept.

| Parameter | Type          | Default | Description |
|-----------|---------------|---------|-------------|
| `percent` | `float`       | `0.1`   | Share of inner walls to open, `0.0` to `1.0` |
| `seed`    | `int \| None` | `None`  | Seed for picking the walls. Pass one for a reproducible result. |

```python
cfg = MazeConfig(width=20, height=15, seed=7, hooks=[BreakPerfect(percent=0.1, seed=7)])
```

### Custom hook

```python
from mazegen.models.maze import Maze


class BlockCorner:
    stage = "pre"

    def __call__(self, maze: Maze) -> Maze:
        maze.add_blocked_cells([(0, 0), (1, 0), (0, 1)], offset=(maze.width - 2, 0))
        return maze


cfg = MazeConfig(width=20, height=15, hooks=[BlockCorner()])
```

If a pre-hook's blocked cells cut the maze into separate parts, `create()`
raises `MazeSizeError`.

---

## Errors

Library errors inherit from `MazeError`:

```python
from mazegen.exceptions import MazeError, InvalidEntryExitError, MazeSizeError, MazeWallError
```

| Error | Raised when |
|-------|-------------|
| `MazeError` | Unknown algorithm or solver name. Also the base class of the errors below. |
| `InvalidEntryExitError` | Entry and exit are the same cell, or one of them is blocked. |
| `MazeSizeError` | The maze is too small for `Add42Pattern`, a blocked area does not fit, or blocked cells split the maze. |
| `MazeWallError` | Wall mask outside `0x0`–`0xF`, or `remove_walls_between` on cells that are not adjacent. |
| `ValueError` (built-in) | Entry or exit point outside the grid, including `width` or `height` ≤ 0. |

Catch both to handle every bad config:

```python
try:
    maze = MazeGenerator.create(cfg)
except (MazeError, ValueError) as e:
    print(f"Maze generation failed: {e}")
```

---

## Building from source

From the repository root, with [`uv`](https://docs.astral.sh/uv/) installed:

```bash
make build
# → mazegen-1.0.0-py3-none-any.whl in the repository root
```

Without `uv`:

```bash
cd src/
python3 -m pip install build
python3 -m build --wheel --outdir ..
```

Then install it:

```bash
pip install mazegen-1.0.0-py3-none-any.whl
```
