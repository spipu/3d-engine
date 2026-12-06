# HUD

[← Documentation](./README.md)

A HUD draws over the 3D view, in an HTML layer owned by the screen. The engine gives a base class with a screen flash and a ready debug HUD; a game writes its own HUD by extending the base.

## Binding and feeding

- `new HudDebug(engine)`, or any `AbstractHud` subclass, takes the `Engine3d`.
- `bindUser(user)` and `bindInputs(inputs)` give it the user to show and the `Inputs` to read; both return the HUD.
- `screen.bindHud(hud)` calls `hud.init(container)` with the screen overlay (a full-size `div` that lets the pointer through), then `hud.setRatio(ratio)`.
- `screen.update()` passes the ratio again and calls `hud.update()`: call it once per frame, after drawing. The screen needs a HUD bound before its first `update()`.

```javascript
const hud = new HudDebug(engine)
    .bindUser(world.getUser())
    .bindInputs(inputs)
    .addDescription('Use the keyboard to move');
screen.bindHud(hud);
// each frame, after engine.displayWorld(world, world.getUser())
screen.update();
```

## AbstractHud

- Override `init(container)` (call `super.init(container)`) to build your elements, `update()` to refresh them, `setVisible(visible)` to show or hide your root element.
- Ready for subclasses: `this._engine`, `this._user`, `this._inputs`, `this._ratio`, `this._container`.
- `_applyScreenFlash()` paints the container background with `_computeScreenTint()`, and does nothing without a user or before `init()`. Default tint: red 0.5 when dead, red when hurt (`getEnergyFlash()`, up to 0.6), gold on pickup (`getPickupFlash()`, up to 0.35). Override `_computeScreenTint()` to return a CSS colour or null.
- `AbstractHud.rgba([r, g, b], alpha)` builds a CSS colour; `AbstractHud.addBlend(blend, rgb, alpha)` mixes one tint into an `[r, g, b, a]` array in place.

## HudDebug

- `addDescription(message)` adds a fixed line at the end; returns the HUD.
- Each `update()` applies the screen flash, then writes monospace lines at the bottom left: engine (fps, renderer, app version), user (position, yaw, pitch, energy, shield) when bound, inputs (mode, movement, last look deltas, held buttons) when bound, then the descriptions.
- Its inputs line calls `inputs.readButtonPause()`, which also consumes the pointer-lock-loss flag.
- `setVisible(visible)` shows or hides the panel.

## Files

| File | Role |
|---|---|
| `website/js/engine/hud/abstractHud.js` | HUD base, screen flash, colour helpers |
| `website/js/engine/hud/hudDebug.js` | Debug overlay |
| `website/js/engine/screenManager.js` | Owns the overlay, `bindHud()` and `update()` |
