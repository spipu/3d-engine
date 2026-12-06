# Input

[← Documentation](./README.md)

Input comes in two layers. The PWA core (`webapp/input/`) reads the raw devices; the engine (`engine/input/`) puts them behind one `Inputs` object with game actions, and turns them into one `UserCommand` per turn.

## Raw devices (PWA core)

- `AppInputKeyboard`: one instance per page (`new` returns the same one), keys read by `KeyboardEvent.code` (WASD = ZQSD on AZERTY). `setActionDefaults({action: code})`, `addActionDefaults(...)`, `setMapping(...)` (player choices, `''` unmaps, merged over the defaults by `AppInputMapping.merge(defaults, overrides)` which ignores unknown actions), `readAction(action)`, `readKey(code)`.
- `AppInputMouse`: `bindCanvas(canvas)`, a click on it grabs the pointer lock (unless `allowLock(false)`). `readDeltaX()`, `readDeltaY()`, `readWheelNotches()` return the total since the last call; `isLeftClickDown()`, `consumeLockLoss()` (true once after Escape or any lock loss), `requestLock()`, `releaseLock()`, `allowLock(bool)`.
- `AppInputGamepad`: one instance per page; `isAvailable()` picks the pad to read (standard mapping first) and stays false until a button is pressed on the pad. `setActionDefaults({action: index|null}, {slot: {index, inverted}})`, `setButtonMapping(...)`, `setAxisMapping(...)`, `readAction(action)`, `readSlot(slot)` (-1..+1, dead zone 0.15); menus use `setMenuBindings({stickX, stickY, start})`, `readMenu*()`, `readDpad*()`, `readButtonValidate()` and `readButtonBack()`.
- `AppInputVirtualGamepad(layout)`: touch sticks and buttons placed in fractions of the display (`moveArea`, `aimArea`, `aimFireSplit`, `buttons`, `icons`...). `bindDisplay(element)`, `setVisible(bool)`, `setDeadZone('move'|'aim'|'fire', fraction)`, `setFireSensitivity(factor)`, `allowControl(name, bool)`, `placeButton(name, x, y)`; read `readMoveX/Y()`, `readAimX/Y()`, `readButton(name)`, `readFire()`.
- `AppInputSwipe(element)`: `attach()`, `setThreshold(fraction)` (default 0.06 of the element height); `poll()` returns `'left'`, `'right'`, `'up'`, `'down'` or null; `clear()`, `detach()`.

## Inputs (engine)

- `new Inputs()` returns the one page instance; call `bindScreen(screen)` for each new `ScreenManager` (mouse canvas, touch pad). The device is chosen alone: gamepad, then virtual gamepad on touch-only devices, then keyboard and mouse. `getMode()`, `getAvailableModes()`, `setPreferredMode(mode|null)`.
- Movement: `readJoy1X()` / `readJoy1Y()`, -1..+1 (+X strafe right, +Y forward). Look: `readJoy2DeltaX(dt)` / `readJoy2DeltaY(dt)`, pixel-like deltas (dt in ms) that consume the mouse deltas: once per frame.
- Buttons: `readButtonJump()`, `readButtonAction()`, `readButtonCrouch()`, `readButtonFire()`, `readButtonRun()`, `readButtonPause()` (also Escape), `readButtonMap()`, `readButtonWeaponNext()`, `readButtonWeaponPrev()`, `readWeaponWheel()`; keyboard only: `readButtonToggleHud()` (`KeyH`), `readButtonCheatFullKit()` (fixed `KeyO`).
- Bindings: defaults in `Inputs.KEYBOARD_DEFAULT_MAPPING`, `InputGamepad.DEFAULT_MAPPING` and `InputGamepad.DEFAULT_AXIS_MAPPING`; change them with `setKeyMapping({...})`, `setGamepadButtonMapping({...})`, `setGamepadAxisMapping({...})`, left-out actions keep their default. Own keys: `addKeyboardActions({name: code})`, read by `readKeyboardAction(name)`.
- Touch pad (`InputVirtualGamepad.LAYOUT`): `setVirtualPadControlAllowed(control, bool)`, `setVirtualPadButtonPosition(control, x, y)`, `setVirtualPadDeadZone(kind, fraction)`, `setVirtualPadSensitivity(factor)` (firing gesture), `setVirtualPadVisible(bool)`. Also `setLookInvertY(mode, bool)`, `setMouseLockAllowed(bool)`, `releaseMouse()`, `grabMouse()`.

## Commands

- `new InputCommandSampler(inputs)`: `collect(dt)` every frame, `sample()` returns one `UserCommand` per turn; look is turned into degrees (`setTurnSpeed`, default 0.1 per pixel), a tap between two commands is not lost. Built-in buttons `UserCommand.JUMP`, `CROUCH`, `RUN`, `ACTION`; add yours with `addButton(name, () => bool)` and `addImpulse(name, () => steps)`.
- `UserCommand`: `getMoveX()`, `getMoveY()`, `getLookYaw()`, `getLookPitch()`, `isPressed(name)`, `isJustPressed(name, previous)`, `isJustReleased(name, previous)`, `getImpulse(name)`.

```javascript
const inputs  = new Inputs().bindScreen(screen).addKeyboardActions({horn: 'KeyB'});
const sampler = new InputCommandSampler(inputs).addButton('horn', () => inputs.readKeyboardAction('horn'));
const command = sampler.collect(dt).sample();     // each frame
const move    = [command.getMoveX(), command.getMoveY()];
const horn    = command.isPressed('horn');
```

## Files

| File | Role |
|---|---|
| `website/js/webapp/input/appInputKeyboard.js` | Keyboard and its action table |
| `website/js/webapp/input/appInputMouse.js` | Mouse, pointer lock, wheel |
| `website/js/webapp/input/appInputGamepad.js` | Physical gamepad, rebindable |
| `website/js/webapp/input/appInputVirtualGamepad.js` | Touch gamepad laid out by the page |
| `website/js/webapp/input/appInputSwipe.js` | Swipe gestures |
| `website/js/webapp/input/appInputMapping.js` | Defaults merged with player choices |
| `website/js/engine/input/inputs.js` | `Inputs`, one entry point for all devices |
| `website/js/engine/input/inputGamepad.js` | Game actions on the gamepad |
| `website/js/engine/input/inputVirtualGamepad.js` | Engine touch layout |
| `website/js/engine/input/inputCommandSampler.js` | Devices to one command per turn |
| `website/js/engine/entity/userCommand.js` | `UserCommand` data |
