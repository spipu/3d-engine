# Entities

[← Documentation](./README.md)

What the engine draws and animates: `Object3d` holds a mesh, `Instance` places and animates it, `Billboard` is a sprite facing the camera, `World` ties a map, instances, lights and users together. Each is created by a sub-loader of the global `loader` (from a URL or from data, a billboard from data only), and can be read once the loader callback has run.

## Object3d
- `loader.objects().loadByCode(code, url)`, `load(url)` or `loadFromData(code, data)` (the last two return the id); read it with `getByCode(code)` or `get(id)`.
- Data: `{textures, points, faces, tint?}`; `textures` holds URLs or loaded texture ids, `points` holds `[x, y, z]`, each face `{pts: [1-based point indices], color?, texture? (1-based), map? (3 UVs)}`.
- Face flags: `glow` (bloom), `blendAdd`, `collisionOnly`, `clampV`, `passableUser`, `passableEnemy`, `lightGroup`, `textures: {ids (1-based), duration}` (animated, `duration` in seconds), `uvScroll: {u, v}` (per second), `passableShot` (rays pass through), `shotOnly` (stops shots, not bodies), `noDecal`, `uvAnchor: {code, v}` (the texture follows the vertical shift of the instance `code`); a 4th colour value is the alpha.
- A face below full alpha or additive makes the object translucent (`isTranslucent()`): drawn after the others, farthest first.
- `setGroupLightFactor(group, factor)` dims the faces of one `lightGroup` live; `getCenter()`, `getBoundingRadius()`; `refreshGeometry()` after the vertices were written.

## Instance
- Loaded from an `.instance.json` (listed in the world) or `loader.instances().loadFromData(code, data)`; `data.object` is an object URL or id; `position`, and `rotation` in degrees.
- `keyframes: [{t, translate, rotate}]`: `t` in seconds, interpolated linearly; `translate` then `rotate` (degrees) apply after `position` and `rotation`, so in the turned frame of the instance; `loop`, `onlyOnce`, `autoStart` (start once at load).
- `trigger`: `'none'`, `'always'`, `'proximity'` or `'action'` (use button), within `interactionRadius` (`always` starts whenever idle), shape `interactionShape` `'sphere'` (default), `'planar'` or `'cylinder'`; `addTriggerCondition(fn)` adds a test `fn(user)` that must return `true` for `proximity` and `action`.
- `collisionShape`: `'none'` (default), `'faces'` (its faces, moving with it), `'static'` (its object's faces as they are, the instance's place not applied) or `'box'`; `damage: {radius, delta, type}` hurts users in range (`type: 'direct'` once per entry, else `delta` per second).
- Cycles: `keyframeVariants` maps a name to `{keyframes, onlyOnce?, loop?, nextDefaultVariant?, blockedBehavior?, blockedSlowFactor?, crushDamage?}`, `defaultVariant` picks the one used by triggers; `start(variant)` returns whether it was taken (`false` while playing, or when the new cycle's first keyframe is not the current pose).
- Control: `startReverse(timeScale = 1)`, `pause()` (a later `start()` resumes), `stop()`; hooks `setOnStart(fn)`, `setOnComplete(fn)`, `setOnMotionChange(fn(dir))`.
- Moves and draw-time settings: `translate(dx, dy, dz)`, `placeAt(x, y, z)`, `setRotation([x, y, z])`, `setRenderOffset(dx, dy, dz)`, `setRenderLight(factor)`; `loader.instances().scheduleRemoval(instance)` removes it at the end of the turn.
```javascript
loader.instances().loadFromData('door', {
    object: './assets/world/objects/door.obj.json', position: [5.25, 0.97, -10.40], rotation: [-90, 0, 0],
    trigger: 'action', interactionRadius: 1.3, collisionShape: 'faces',
    keyframes: [{t: 0, translate: [0, 0, 0], rotate: [0, 0, 0]}, {t: 1, translate: [0, 0, 0], rotate: [90, 0, 0]}]
});
```

## Billboard
- `loader.objects().loadBillboardFromData(code, descriptor)` returns an object id an instance can use: a quad that turns around the vertical axis only, to face the camera.
- Descriptor: `{textures: [texture ids], halfWidth, height}`, optional `anchorTop` (origin at the top, else at the foot), `anchorOffsetX/Y`, `light` (0-255), `alpha`, `additive`, `animDuration` (seconds, several textures play in turn), `lightGroup`, `tint`, `flipX`.

## World
- `loader.world().load(url)` reads `{user, background?, sky?, lights: {ambient, sources: [{color, range, position}]}, map, instances?, interactions?}`; the map gets the object code `'map'`.
- `user` needs `position`, `yaw`, `pitch`, `maxEnergy`, `height`, `eyeRatio`; `radius`, `gravity`, `moveSpeed`, `runSpeed`, `stepHeight`... are optional; `loader.world().setUserClass(cls)` uses a `User` subclass.
- `loader.world().loadFromData(data)` takes the same data once the map (code `'map'`), instances and interactions are in their loaders (see [Loading](./loading.md)); `get()` throws until loaded.
- `getUser()` is the first user; `loader.world().createUser(position, yaw)` builds another, `world.addUser(user)` / `removeUser(user)`; `world.update(dt, commands)` runs a turn (`dt` in milliseconds) with a `Map` user to `UserCommand`.

## Files
| File | Role |
|---|---|
| `website/js/engine/entity/object3d.js` | `Object3d`: points, faces, textures, bounds |
| `website/js/engine/entity/instance.js` | `Instance`: placement, keyframes, triggers, cycles |
| `website/js/engine/entity/billboard.js` | `Billboard`: camera-facing quad |
| `website/js/engine/entity/world.js` | `World`: users, lights, turn update |
| `website/js/engine/loader/worldLoader.js` | world definition and its user |
| `website/assets/world/definition.json` | a real world definition |
