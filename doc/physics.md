# Physics

[← Documentation](./README.md)

The engine carries a full FPS physics: collision detection, gravity, jumping, crouching, stairs and moving objects, for one or several users sharing a world, each moved by its own command and blocking the others. The `World` runs it at each turn; the `User` holds each body's settings and state, the `Collision` answers the geometry queries.

## Running a world

```javascript
loader.world().load('./assets/world/definition.json');   // in the batch
const world   = loader.world().get();                    // in the loader callback
const sampler = new InputCommandSampler(inputs);         // then engine.initFromWorld(world)
engine.calculateDeltaTime(timestamp);                    // at each frame
const dt = engine.getDeltaTime();                        // milliseconds
world.update(dt, new Map([[world.getUser(), sampler.collect(dt).sample()]]));
engine.displayWorld(world, world.getUser());
```

- Once loaded, the world builds its `Collision` from the map, every collidable instance and every user, and snaps each user to the floor under it.
- `world.update(dt, commands)` takes a `Map` of `User` to `UserCommand` (a user without one stands still); `displayWorld` frustum-culls each instance in camera space before any per-vertex work.

## The user

- Built from the world definition `user`: `position`, `yaw`, `pitch`, `maxEnergy`, `height`, `eyeRatio`, and optionally `radius`, `gravity`, `maxJumpVelocity`, `maxSlopeAngle`, `moveSpeed`, `runSpeed`, `stepHeight`, `voidKillY`, `fallSafeFactor`, `fallMaxFactor`. Defaults: radius 0.2, gravity 15, jump velocity 5, max fall speed 20, slope 45°, step height 0.25; each has a `set...` method that returns the user.
- Gravity is stronger while falling (`setApexGravityBoost`, 0.8); a fall above `fallSafeFactor` heights (2.5) hurts, up to the whole energy at `fallMaxFactor` (10), unless `setFallDamage(false)`; below `voidKillY` the user dies.
- Jump: on the press, on the ground or within the coyote time (100 ms); a press just before landing is kept 150 ms; releasing while rising halves the speed. `applyVerticalImpulse(v)` sets the vertical speed (m/s, up) like a jump.
- Crouch: the height shrinks to `crouchRatio` (0.55) at `crouchSpeed` (4), the speed drops by up to 40%, and the user stands back only when the ceiling allows.
- Step height: a step no higher than `stepHeight` is climbed or stepped down at once, the camera gliding over it (`getStepViewOffset()`); a floor steeper than `maxSlopeAngle` is not ground.

## Collision and the spatial grid

- On `world.getCollision()`: `getFloor(x, z, r, maxY)`, `getFloorNormal(...)`, `getFloorInfo(...)` (`{y, instance}`), `getCeiling(x, z, r, headY)`; `raycast(ox, oy, oz, dx, dy, dz, maxDist, {floors, ceilings, dynamic, includeShotPassable})` (walls always) returns `{point, dist, normal, tri}` or `null`.
- The static geometry (the map, and instances whose `collisionShape` is `static`, their object read without the instance transform) is indexed once per world in a uniform XZ grid (`SpatialGrid`): a query only tests the triangles of the cells it touches.
- Other shapes: `none` (default), `box` (a square blocker, `syncBoxFor` after moving it), or any other value such as `faces`: a dynamic mover, its triangles moved each turn and kept on a linear scan.

## Platforms, forces and several users

- A user standing on a moving instance follows its move and turn, held back by the static floors and ceilings; a mover blocked by a user is set back, with the users it carried; its `blockedBehavior` is `stall` (default), `reverse` (it turns back), or `crush` (no set back, damage by `crushDamage`).
- `instance.setRideOn(floorInstance)` makes an instance follow the height of a moving floor; `clearRide()` stops it.
- `user.getExternalForces()`: `addThrust(x, z)` (wind), `addCarry(x, z)` (conveyor speed), `setGroundFriction(f)` (ice) are cleared at the start of the user's turn, so set them again each turn from inside `world.update()`, such as in an interaction's `update(dt)`; `addImpulse(x, z)` is a one-shot kick.
- `loader.world().createUser(position, yaw)` builds a user from the definition; `world.addUser(user)` snaps it to the floor and adds it to the collision; `removeUser(user)`, `getUsers()`; `loader.world().setUserClass(UserClass)` makes the world build a `User` subclass; living users block one another.

## Files

| File | Role |
|---|---|
| `website/js/engine/entity/world.js` | `World` and its turn |
| `website/js/engine/entity/user.js` | `User` |
| `website/js/engine/collision.js` | `Collision`, its static geometry in a `SpatialGrid` (`website/js/engine/spatialGrid.js`) |
| `website/js/showcase/example/worldExample.js` | Reference usage |
