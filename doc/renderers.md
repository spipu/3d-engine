# Renderers

[← Documentation](./README.md)

`Engine3d` draws through one of four renderers, chosen when the engine is built. They range from the GPU (`webgl`) to a plain wireframe (`fast`); each draws the same objects, with more or less detail.

## Getting one
- `new Object3dRendererList().getRenderer(code)` returns a new renderer for `'webgl'`, `'full'`, `'flat'` or `'fast'`; any other code throws an `Error`.
- Only `webgl` can be unavailable (no WebGL context in the browser): `getRenderer` then warns in the console and returns a `full` renderer.
- `renderer.code` and `engine.getRendererCode()` give the code really used, so check it after a fallback; `HudDebug` shows it.
- Pass the renderer to `new Engine3d(screen, renderer)`: it opens its context on the canvas there (`webgl`, or `2d` for the three others).

## Switching live
- `Engine3d` has no renderer setter: to switch, build a new screen and a new engine, then set the scene again.
- The showcase does so: the renderer of *Options › Display* (setting `display.renderer`, default `webgl`) is read each time an example starts.
```javascript
function switchRenderer(code) {
    screen.destroyContainer();
    screen = new ScreenManager('screen', {fullscreen: true});
    inputs.bindScreen(screen);
    engine = new Engine3d(screen, new Object3dRendererList().getRenderer(code));
    screen.bindHud(new HudDebug(engine));
    engine.initFromWorld(world);
    if (engine.getRendererCode() === 'webgl') {
        engine.setBloom({});
    }
}
```

## What each one supports
- `webgl`: GPU shaders, z-buffer, texture mapping; the only one with the sky (`setSky`), bloom (`setBloom`), texture smoothing (`setTextureSmoothing`) and the depth bias of an instance (`setRenderDepthBias`).
- `full`: per-pixel z-buffer on the CPU, Gouraud shading and texture mapping, always the nearest texel.
- `webgl` and `full` both apply `setDepthShading`, `setLightOverride` and `setLightBoost`, and do their own projection.
- `flat`: painter's algorithm (farthest triangle first, no depth buffer) with flat shading: one colour per face, lit from its centre: the face colour, times the average colour of its texture when it has one.
- `fast`: wireframe with no lighting: near-white faces at 0.7 alpha with dark edges (`#222222`), canvas 2D paths only.
- `flat` and `fast` draw on a fixed grey backdrop (`#666666`) and get no sky; `clearDepth()` paints what is queued so far.
- `Object3d.setRenderTint([r, g, b])` gives a whole object one colour in `flat` and `fast` (in place of the face colour, or of the texture average colour); in `fast` the edges get that colour darkened.
- Whatever the renderer, `displayWorld` frustum-culls the instances first (see [Engine](./engine.md)), `drawInstance` alone does not; every renderer draws screen sprites with `drawScreenSprite(engine, texId, x, y, w, h, light, alpha = 1)` (`x`, `y`, `w`, `h` in fractions of the screen, `light` and `alpha` from 0 to 1).

## Files
| File | Role |
|---|---|
| `website/js/engine/renderer/object3dRendererList.js` | `Object3dRendererList`: code to renderer, fallback to `full` |
| `website/js/engine/renderer/object3dRendererBase.js` | shared code: depth queue, clipping, screen sprites, backdrop |
| `website/js/engine/renderer/object3dRendererWebGL.js` | `webgl` renderer |
| `website/js/engine/renderer/object3dRendererFull.js` | `full` renderer |
| `website/js/engine/renderer/object3dRendererFlat.js` | `flat` renderer |
| `website/js/engine/renderer/object3dRendererFast.js` | `fast` renderer |
| `website/js/showcase/example/abstractShowcaseExample.js` | builds each example's engine with the renderer of the options |
