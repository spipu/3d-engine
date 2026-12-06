# Spipu3D documentation

[← Spipu3D](../README.md)

How to use the Spipu3D engine and the PWA core of this repository, one file per subject.

## Engine

- [Getting started](./getting-started.md) — wiring the engine in a page, from the bootstrap to the frame loop.
- [The engine](./engine.md) — `Engine3d` and `ScreenManager`: frame loop, camera, lights, depth shading, bloom, culling.
- [Renderers](./renderers.md) — the four renderers (webgl, full, flat, fast), how to pick one and switch.
- [Entities](./entities.md) — `Object3d`, `Instance`, `Billboard` and `World`, and how a world is defined.
- [Loading](./loading.md) — the `Loader`, by URL or from in-memory data, batches and callback.
- [Models](./models.md) — static and animated glTF models and how to place them.
- [Animation](./animation.md) — skeletal animation: clips, events, cross-fades, root motion, held objects.
- [Physics](./physics.md) — FPS physics: users, collision, gravity, jump, crouch, moving platforms, forces.
- [Input](./input.md) — keyboard, mouse, gamepad, touch pad and swipes, the `Inputs` layer and the command sampler.
- [Interactions](./interactions.md) — switches and other interactions attached to instances.
- [Sound](./sound.md) — audio buses, samples, tone synthesis, the effect player and the music player.
- [HUD](./hud.md) — HUD bases: debug overlay and screen flash.

## PWA core

- [Bootstrap and versions](./webapp-bootstrap.md) — loading a page from its definitions, offline cache, versions and updates.
- [Storage, settings and translations](./webapp-storage.md) — versioned IndexedDB, persistent settings, translation catalogs.
- [Menus](./webapp-menus.md) — menu building blocks: display, screens, navigation, modals, settings pages, text entry.
- [Network](./webapp-network.md) — peer-to-peer links, QR pairing, sessions, the game session layer and the turn cycle.
