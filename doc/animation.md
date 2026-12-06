# Animation

[← Documentation](./README.md)

Skeletal animation plays the clips of an `AnimatedModel` (see [Models](./models.md)) on a character: an `AnimatedInstance` holds its pose, its `AnimationPlayer` and the objects it handles. The game calls it at each frame; the engine imposes no loop, and the player allocates nothing per frame.

## Usage

```javascript
loader.animatedModels().loadByCode('character', './assets/models/character.gltf');  // in the batch
const model     = loader.animatedModels().getByCode('character');            // in the loader callback
const character = new AnimatedInstance(model).bind();
character.getPlayer().setRootMotion(model.getSkeleton().indexOf('pelvis'));
character.getPlayer().crossFadeTo(model.getClip('walk'), 0.25, {loop: true});  // at each frame: when the clip changes
character.place(character.getInstance().getPosition(), [0, heading, 0]);  // heading in degrees
character.update(dt, events);                     // dt in seconds, events: an array kept between frames
character.applyRootMotion();
engine.drawInstance(character.getInstance());     // between drawInit() and drawFinish()
```

## Skeleton, pose and clips

- `Skeleton` is shared and fixed: `getJointCount()`, `getJointName(joint)`, `getParent(joint)` (-1 for a root), `indexOf(name)` (-1 when unknown).
- `SkeletonPose` is one character's state: `getTranslation()`, `getRotation()`, `getScale()` arrays per joint, `reset()` to the rest pose, `blend(other, weight)`; `computeWorld()` then `computeSkinning()` compute the joints' matrices; `getWorld(joint)` reads one, in the model's space.
- `AnimationClip`: `getName()`, `getDuration()` (the last key or event), `getChannels()`, `getEvents()` sorted by time; events come from the glTF animation extras (`{events: [{time, name, data}]}`); an `AnimationEvent` gives `getTime()`, `getName()` and a frozen `getData()`.

## The player

- `play(clip, {time, speed, loop})` starts a clip at once; `speed` is 1 by default and a negative one throws; a `time` below 0 is a delay holding the first pose.
- `crossFadeTo(clip, duration, options)` starts a clip while the one playing fades out over `duration` seconds (smoothstep blend); with nothing playing or `duration <= 0`, it is a `play`.
- `setSpeed(speed)` changes the clip playing (the one fading out keeps its own); `getClip()`, `getTime()`, `getSpeed()`, `isFinished()` (a non-looping clip at its end), `isFading()`.
- `advance(dt, eventsOut)` empties `eventsOut`, then fills it with the events crossed by the clip playing, in time order; a looping clip reports each turn.
- `setRootMotion(joint)` takes the joint's x and z travel out of the pose (`null`: none); `getRootMotion(out)` gives `[dx, dz]` of the last advance, in metres, in the model's space.

## The animated instance

- `new AnimatedInstance(model, {materialColor, mirror, position, rotation})` registers its geometry and instance in the loader; call `bind()` once the loader is ready.
- `getInstance()`, `getPlayer()`, `getPose()`; `place(position, rotation)` sets its place (rotation in degrees).
- `update(dt, eventsOut)` advances the player, poses and skins the mesh, moves the handled objects, and returns `eventsOut`; pass 0 under a pause.
- `applyRootMotion()` moves the instance by the root motion of the last update, turned as the character is: the feet do not slide.
- `attach(instance, socketName, transition = 0)` makes an instance follow a socket (read from the glTF joint node extras `{sockets: [{name, translation, rotation}]}`); `detach(instance, place = null, transition = 0)` lets it go, or lays it at `place` (a `Mat4` in the model's space, as events give it). `attach`, and `detach` with a place, move it over `transition` seconds with an eased start and end (0: at once); `detach` without a place leaves it where it is.
- `socketMatrix(name, out)`, `toWorld(out, local)` and `toLocal(out, world)` convert between the model's space and the world; a mirrored instance needs its handled objects built mirrored too.

## Files

| File | Role |
|---|---|
| `website/js/engine/animation/animatedInstance.js` | `AnimatedInstance` |
| `website/js/engine/animation/animationPlayer.js` | `AnimationPlayer` |
| `website/js/showcase/example/animateExample.js` | Reference usage |
