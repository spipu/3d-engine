# The Spipu3D engine

[← Documentation](./README.md)

`js/engine/` is a standalone 3D engine with no external dependency: it renders textured, lit 3D objects entirely in the browser through the HTML5 `<canvas>` API, and carries a full FPS physics engine (collision detection, gravity, jumping, crouching, animated objects) for one or several users sharing a world, each moved by its own command and blocking the others. It knows no game: it exposes parameterisable primitives (depth shading, per-instance light and render offset, external forces, screen sprites…) that a game feeds with its own constants.

It also animates skeletal characters: models read from glTF 2.0 files (a skeleton, a skinned mesh, clips and their events, sockets for held objects), played with cross-fades from one clip to the next, moved by root motion (the clips' own travel, so the feet do not slide), objects held in a hand following it, taken and laid down over a short transition so that they never jump. Static models (a mesh and its materials, the props such a character handles) are read from glTF too.

Four rendering modes are available (the **Renderer** of *Options › Display* switches every example between them):

| Mode | Description |
|---|---|
| `webgl` | WebGL — GPU shaders, z-buffer, texture mapping (default, falls back to `full` if unavailable) |
| `full` | Per-pixel z-buffer with Gouraud shading and texture mapping |
| `flat` | Painter's algorithm with flat shading — one colour per face, the average colour of its texture — on a neutral grey backdrop |
| `fast` | Wireframe — no lighting, canvas 2D paths only, on the same grey backdrop |

With the WebGL renderer, faces marked `glow` can get a bloom (`engine.setBloom({})`): a halo of their colour and a core going towards white, the scene anti-aliased by FXAA; `glowDepthShading` (0 to 1, default 1) sets how much of the depth shading the halo keeps (0: a distant thin line keeps its whole halo); `glowFar` (view depth, default 0 = off) and `glowFarMax` make the glow grow with the depth past `glowFar`, up to `glowFarMax` times, so a distant halo keeps its size on screen; without it the renderer draws exactly as before.

Whatever the mode, instances are frustum-culled in camera space before any per-vertex work. The static collision geometry is indexed once per world in a uniform XZ spatial grid, so every floor/wall/ray query only tests the triangles of the cells it touches; dynamic movers stay on a linear scan.
