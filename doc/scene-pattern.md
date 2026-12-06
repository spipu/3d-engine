# Scene pattern

[← Documentation](./README.md)

What an example does in its scene, written here as a plain page would:

```javascript
function init() {
    const world = loader.world().get();
    screen = new ScreenManager('screen', { fullscreen: true });  // or { width, height }
                                                                 // or { fullscreen: true, virtualWidth: 1920, virtualHeight: 1080 }
    inputs  = new Inputs().bindScreen(screen);  // one single instance per page
    sampler = new InputCommandSampler(inputs);  // the devices, turned into one command per turn
    engine = new Engine3d(screen, new Object3dRendererList().getRenderer('webgl'));  // binds itself to the screen
    const hud = new HudDebug(engine)
        .bindUser(world.getUser()).bindInputs(inputs)
        .addDescription('(c)2026 Spipu')
    ;
    screen.bindHud(hud);
    engine.initFromWorld(world);
    requestAnimationFrame(animate);
}

function animate(timestamp) {
    engine.calculateDeltaTime(timestamp);
    const dt = engine.getDeltaTime();
    world.update(dt, new Map([[world.getUser(), sampler.collect(dt).sample()]]));  // one command per user
    engine.displayWorld(world, world.getUser());  // the camera looks through one user
    screen.update(); // updates HUD overlay
    requestAnimationFrame(animate);
}
```
