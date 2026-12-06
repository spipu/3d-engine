# Interactions

[← Documentation](./README.md)

An interaction is an object that reacts when an instance's trigger fires, such as a switch that moves a lift. You register it in the loader under a code, an instance names that code, and the world calls it during `world.update()`.

## The base class

- `AbstractInteraction` is the contract; a subclass gives a `code` getter, the name instances use.
- `triggered(instance, activator = null)`: called when the trigger of `instance` fires; `activator` is the user or actor, null when unknown.
- `update(dt)`: called on every world turn, `dt` in milliseconds.
- `exportState()` returns plain data (null by default) that `importState(state)` restores after a rebuild.

## SwitchInteraction

- `new SwitchInteraction(code)` starts off, in once mode.
- `setModeOnce()`: the first trigger turns it on, then it never reacts again.
- `setModeToggle(minOnTime, minOffTime)`: each trigger flips it on or off, once the current state has lasted that long (ms).
- `setModeTimed(minOnTime, minOffTime)`: a trigger turns it on and it turns itself off after `minOnTime`; triggers while on are ignored, and it must stay off `minOffTime` first.
- Extend it and override `_triggerOn(instance)` and `_triggerOff(instance)` (the base only logs). `_triggerOn` returning `false` refuses the press: the state is kept and the switch stays usable.

## Attaching to instances

- Register it: `loader.interactions().loadFromData(interaction)` for an object built in memory, or, for a world loaded from its URL, list script URLs in its `interactions` array; such a script calls `loader.interactions().register(interaction)`.
- An instance names it in its data with `interaction: code`, plus `trigger` (`'action'`, `'proximity'` or `'always'`) and, for the first two, `interactionRadius`.
- `interactionShape`: `'sphere'` (default), `'planar'` (height ignored) or `'cylinder'` with `interactionReachBelow` / `interactionReachAbove`.
- `world.update()` checks each instance for each user: `'action'` needs the user in range with `UserCommand.ACTION` pressed, `'proximity'` only in range. When the instance starts, its interaction's `triggered()` runs; every interaction then gets `update(dt)`.
- `instance.addTriggerCondition((user) => bool)` adds a check to proximity and action triggers (a door that wants a key).
- `instance.fireZoneTrigger(activator)` fires it for a non-user actor and returns true when it fired.

```javascript
class LiftButton extends SwitchInteraction {
    _triggerOn(instance) {
        return loader.instances().getByCode('lift').start();
    }
    _triggerOff(instance) {
    }
}
loader.interactions().loadFromData(new LiftButton('lift-button').setModeTimed(3000, 1000));
// in the button instance data: {trigger: 'action', interactionRadius: 1.5, interaction: 'lift-button', ...}
```

## Files

| File | Role |
|---|---|
| `website/js/engine/interaction/abstractInteraction.js` | Interaction contract |
| `website/js/engine/interaction/switchInteraction.js` | Switch with once, toggle and timed modes |
| `website/js/engine/loader/interactionLoader.js` | Registers interactions by code, updates them |
| `website/js/engine/entity/instance.js` | Trigger, range and call to the interaction |
