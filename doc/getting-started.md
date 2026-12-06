# Getting started

[← Documentation](./README.md)

This page wires the engine in a page, from the HTML file to the frame loop. Every class is a global: no modules, no bundler, the files only have to load in the right order. The showcase examples (`website/js/showcase/example/`) follow the same steps.

## Bootstrap and loading
- The page holds a `<div id="screen">`, loads `js/webapp/appBootstrap.js`, then calls `appBootstrap.addBootstrapDefinition('/js/libBootstrap.json')`; see [Webapp bootstrap](./webapp-bootstrap.md). A definition is `{version, files: {assets, css, js}}`; the js files load one after the other in list order, then the callback of `appBootstrap.setReadyCallback(callback)` runs (the showcase sets it in `js/main.js`, its last file).
- `loader` is a global `Loader`: `reset()` empties it, `world().load(url)` reads a world definition with its map, instances and interactions (see [Entities](./entities.md)). Between `beginBatch()` and `endBatch()`, add the files and `setCallback(init)`: it runs once everything is loaded and finalized; call `clearCallback()` in it so later entities do not call it again.

## Scene
- `new ScreenManager('screen', options)` builds the canvas and the HUD layer: `{fullscreen: true}`, or `{width, height}`, or `{fullscreen: true, virtualWidth: 1920, virtualHeight: 1080}` (letterboxed).
- `Inputs` is one single instance per page (a second `new` returns the first); `bindScreen(screen)` ties the mouse and the touch pad to the screen; `InputCommandSampler` turns the devices into one `UserCommand` per turn: `collect(dt)` reads them, `sample()` returns the command and starts afresh.
- `new Engine3d(screen, renderer)` binds itself to the screen; the renderer comes from `Object3dRendererList` (see [Renderers](./renderers.md)).
- `HudDebug` shows the fps, the renderer and the version, the bound user and inputs, then each `addDescription()` line; `screen.update()` needs a HUD bound by `screen.bindHud()`; `engine.initFromWorld(world)` copies the world background, sky, ambient light and lights into the engine.
```javascript
let world, screen, inputs, sampler, engine;
function init() {
    world   = loader.clearCallback().world().get();
    screen  = new ScreenManager('screen', {fullscreen: true});
    inputs  = new Inputs().bindScreen(screen);
    sampler = new InputCommandSampler(inputs);
    engine  = new Engine3d(screen, new Object3dRendererList().getRenderer('webgl'));
    screen.bindHud(new HudDebug(engine).bindUser(world.getUser()).bindInputs(inputs).addDescription('(c)2026 Spipu'));
    engine.initFromWorld(world);
    requestAnimationFrame(animate);
}
```

## Frame loop
- `calculateDeltaTime(timestamp)` then `getDeltaTime()` give the milliseconds since the last frame, 0 on the first one and at most 50 (see [Engine](./engine.md)); `world.update(dt, commands)` takes a `Map` from each user to its command (a user missing from it gets a neutral command); `displayWorld(world, user)` draws with the camera looking through that user; `screen.update()` refreshes the HUD overlay.
- To leave: cancel the frame request, then `engine.destroy()`, `screen.destroyContainer()` and `loader.reset()`, as `AbstractShowcaseExample.stop()` does.
```javascript
function animate(timestamp) {
    engine.calculateDeltaTime(timestamp);
    const dt = engine.getDeltaTime();
    world.update(dt, new Map([[world.getUser(), sampler.collect(dt).sample()]]));
    engine.displayWorld(world, world.getUser());
    screen.update();
    requestAnimationFrame(animate);
}
```

## Files
| File | Role |
|---|---|
| `website/js/webapp/appBootstrap.js` | `appBootstrap`: loads the files of the definitions, then the ready callback |
| `website/js/engine/loader.js` | global `loader`, its batches and callback; the sub-loaders are in `engine/loader/` |
| `website/js/engine/screenManager.js` | `ScreenManager`: canvas, HUD layer, resizing |
| `website/js/showcase/example/worldExample.js` | the same wiring in a real example |
