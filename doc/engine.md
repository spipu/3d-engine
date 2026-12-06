# The Spipu3D engine

[← Documentation](./README.md)

`js/engine/` is a standalone 3D engine with no external dependency: it draws textured, lit 3D objects in the browser through the HTML5 `<canvas>`, and carries an FPS physics engine for one or several users sharing a world. It knows no game: it exposes primitives (depth shading, per-instance light and render offset, external forces, screen sprites...) that a game feeds with its own constants. `Engine3d` draws, `ScreenManager` holds the canvas.

## Screen and view
- `new ScreenManager(id, options)` adds a container, a canvas and a HUD layer to the element `id`; options: `fullscreen` (follows the window through a `ResizeObserver`), `width`/`height`, `viewPortWidth` (default 64), `virtualWidth`/`virtualHeight` (letterboxed display, `getRatio()` gives its scale).
- `new Engine3d(screen, renderer)` calls `screen.bindEngine()`, which sets `setScreen(w, h)` and `setView()` at once and on each resize in fullscreen; `getCanvas()`, `getDisplay()`, `getAspectRatio()` and `destroyContainer()` are on the screen.
- `setFov(degrees)` (default 45), `setZBuffer(near, far)` (1 and 80 when left out), `setBackground(r, g, b)`, `setSky(sky)` (WebGL only), `setTextureSmoothing(bool)` (WebGL only); every setter returns the engine.

## Frame and camera
- `calculateDeltaTime(timestamp)` stores the time since the last call in ms, 0 on the first frame and capped at 50; `getDeltaTime()` reads it; call `resetDeltaClock()` on resume so the pause does not count.
- `displayWorld(world, user)` does a whole frame: `setCamera(user)` (eye position, `yaw`, `pitch`, strafe lean), lights, map, then the instances in view.
- Without a world: `drawInit()`, `matrixIdentity()`, `matrixTranslate(x, y, z)`, `matrixRotateX/Y/Z(degrees)`, `matrixPush()`/`matrixPop()`, `lightsCalculatePosition()`, `drawObject(obj)` or `drawInstance(inst)`, then `drawFinish()`; in between, `clearDepth()` starts a new depth layer: what follows lies over what was drawn (a cockpit over the scenery).
- `setOverlayCallback(fn)` is called with `(renderer, engine)` after the scene, for 2D overlays such as `renderer.drawScreenSprite(engine, texId, x, y, w, h, light, alpha)`; `getFps()` is updated each second.
```javascript
engine.calculateDeltaTime(timestamp);
engine.drawInit();
engine.matrixIdentity();
engine.lightsCalculatePosition();
engine.matrixTranslate(4, 5, -50);
engine.matrixRotateY(-30);
engine.drawObject(loader.objects().getByCode('lotus'));
engine.drawFinish();
```

## Light and shading
- `setLightAmbient([r, g, b])` and `addLight(new Light(color, range, position))`; a light fades to 0 at `range` (0: no fade) and reads its `position` array at each `lightsCalculatePosition()`; `initFromWorld(world)` takes the world background, sky, ambient light and lights.
- `setDepthShading({visibility, visibilityMax, shadeBase, shadeScale, rampCount, strength})` darkens by view depth (webgl and full), `null` turns it off.
- `setLightOverride(0..1)` is a scene-wide light floor that also skips depth shading; `setLightBoost(0..1)` adds light to every non-fullbright face (brief flashes); both webgl and full.
- Per instance: `instance.setRenderLight(factor)` multiplies the light of one instance (not in `fast`, which draws no light), so instances sharing an object can be lit differently.

## Bloom
- WebGL only: `setBloom({})` gives the faces marked `glow` a halo of their colour, their core going towards white, the scene anti-aliased by FXAA; `setBloom(null)` turns it off and nothing is drawn twice.
- Options, each optional: `strength` 2.5, `levels` 4, `levelWeights` [1, 0.8, 0.6, 0.4], `resolution` 0.5, `coreWhite` 0.5.
- `glowDepthShading` (0 to 1, default 1): how much depth shading the halo keeps (0: a distant thin line keeps its whole halo).
- `glowFar` (view depth, default 0 = off) and `glowFarMax` (default 1): past `glowFar` the glow grows with depth, up to `glowFarMax` times, so a distant halo keeps its size on screen.

## Culling and skeletal animation
- In `displayWorld`, whatever the renderer, each instance is tested against the view frustum in camera space (bounding sphere against the side, near and far planes) before any per-vertex work; translucent instances are drawn last, farthest first.
- Skeletal characters come from glTF 2.0 (skeleton, skinned mesh, clips and events, sockets for held objects), played with cross-fades and root motion (the feet do not slide); held objects follow a socket, taken (`attach`) and laid down (`detach`) at once or over a transition; static models come from glTF too.

## Files
| File | Role |
|---|---|
| `website/js/engine/engine3d.js` | `Engine3d`: frame, camera, lights, shading, culling |
| `website/js/engine/screenManager.js` | `ScreenManager`: canvas, HUD layer, resizing |
| `website/js/engine/entity/light.js` | `Light`: colour, range, position |
| `website/js/engine/renderer/webgl/bloom.js` | bloom pass and its `DEFAULTS` |
