# Diorama

Personal experiment. No maintenance commitment. External pull requests and issues are disabled. Bring your own paintings and sprites.

Diorama turns one painted 2D image into a layered 2.5D stage that game units can walk on: roads, build sites, things that cover units, and painted water that moves. It is written in [Blood](https://github.com/anomalyco/blood) and made for agents: every function is a command.

```
blood build -o build/diorama --release     # Linux, Blood 0.0.20
./build/diorama guide                      # how a stage works, step by step
./build/diorama                            # all commands
blood test
```


## Two doors, one core

- **CLI**: `diorama COMMAND STAGE --argument value`. Answers are JSON, pictures go to files.
- **MCP**: `diorama mcp`, a local stdio server. The stage stays open between calls and pictures come back in the answer. `.mcp.json` registers it for this project only.

Both call `run` in `src/ops.blood`. Names, help, schemas and argument checks come from one table in `src/tools.blood`.

| Command | What it does |
|---|---|
| `open` | open a stage, or start one from a painting |
| `look` | render the stage, a close-up, overlays, units over time, or one unit along a path |
| `edit` | add, reshape, move or remove items; reports new and fixed faults |
| `check` | walk every path and list the faults |
| `probe` | ask what is at a position |
| `undo` | take edits back or redo them, across sessions |
| `export` | write the stage for a game |
| `guide` | explain all of it |

The stage file is the source of truth. Each command reads it fresh, edits take a lock and write it whole, so the CLI, the MCP server and a later window can share one stage. The undo history sits beside it in `.diorama/`.

## How it separates a painting

No model and no paid service. Ground and water grow from seed positions over similar colours. An outline that an agent draws roughly is pulled onto the painted edge by a graph cut in a narrow band (`snap`). Paths follow the middle of the ground between given stops (`through`). Nothing is painted in behind occluders: units are cut by the layer in front, so the painting never needs to be repaired.

## How the water moves

The painting supplies all of it. In streams the brush marks drift with the current over a still base colour, and bright foam changes over fleck by fleck. Each fall is combed into an endless band of its own streaks, which runs down without a pause and gathers speed. Rocks, posts and steam stay still. `export` writes this as `water.png` and `water.hlsl`, a shader body that Unreal takes as a custom node. Another engine has to rename the texture calls.


## Source

| File | Holds |
|---|---|
| `stage.blood`, `json.blood` | the stage file and its rules |
| `region.blood`, `snap.blood`, `water.blood`, `falls.blood` | ground, routes, outlines, streams, falls |
| `scene.blood`, `cast.blood`, `view.blood`, `raster.blood` | the loaded stage, unit sprites, drawing |
| `check.blood` | the fault finder |
| `ops.blood`, `edit.blood`, `export.blood` | the commands |
| `main.blood`, `mcp.blood`, `tools.blood` | CLI, MCP server, the shared command table |

A new game gets one function in `export.blood` and a cast file with its unit sprites. `size`, `depth` and `camera.pitch` are in the file for a later 3D use.
