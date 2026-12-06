# Spipu3D

A 3D engine and a PWA core in pure JavaScript — no framework, no build step, no server side — with the examples that drive them: textured, lit scenes in WebGL or on a plain canvas, FPS physics through a labyrinth, a van to drive, glowing lights, a skeletal character read from glTF, devices paired by QR code over WebRTC. Every example runs in a showcase driven by mouse, keyboard, gamepad or touch, installable as a PWA and usable offline. It is the reference copied unchanged into Spipu-Doom, Spipu-Racing and Light Lane.

**See it: [test.spipu.net](https://test.spipu.net/)**

![The main menu](doc/menu.jpg)

## Description

This repository is the **reference** of both libraries: they are changed here first, then copied unchanged into the projects that use them ([Spipu-Doom](https://github.com/spipu/doom-js), Spipu-Racing and the other Spipu PWAs, which carry the whole or part of `js/webapp/`). A project never adapts a copy of its own.

- `website/js/engine/` — **Spipu3D**, the 3D engine.
- `website/js/webapp/` and `website/css/webapp/` — the **PWA core**: bootstrap and versions, offline cache, storage, settings, translations, input devices, menu building blocks, network, QR codes.

The application itself (`index.html`) is a PWA built on that core, driven by mouse, keyboard, gamepad or touch: **Examples**, **Options** in tabs (display: language and renderer of every example; controls of every device; saved in the browser) and **About**. Every example runs inside it like a level, its files cached with the rest for offline use; Escape, the gamepad's Start or the menu button of the touch pad brings the menu back.

| Example | Description |
|---|---|
| Still render | The Lotus F1, no interaction |
| Objects | A list of objects, then the object alone, turned by the mouse, a finger or the movement stick |
| Lights | Coloured light sources shown by glowing balls (bloom with WebGL) — move them around |
| Van | Drive the van |
| Labyrinth | First-person navigation inside a 3D labyrinth, FPS physics |
| Animation | A skeletal character read from glTF walking on an endless ground, the camera behind it: up walks, down walks back, left / right side-step, turn while walking, the walking pace following the stick, and run forward with the run control, the run cycle taking over past twice the walking pace (arrow keys or movement stick); motion capture from the [CMU Graphics Lab Motion Capture Database](http://mocap.cs.cmu.edu) (funded by NSF EIA-0196217) |
| Network bench | Devices pair by QR code (or two tabs in loopback), link over WebRTC, measure their ping and exchange chunked bursts |
| Network game | The main drives the van through the synchronous turn cycle (a state to every sub, a command back from each, then the next turn), every paired sub watches it live with its ping and the turn rate |

The 3D examples run in a 16:9 letterboxed fullscreen and take keyboard, gamepad or touch pad; the network ones keep their own diagnostic page, with a Menu button. Their objects (cube, sphere, lotus, van…), the animated character (`models/`) and the labyrinth world live in `website/assets/`.

## How to install

Worth doing on mobile, where the browser bars otherwise eat the screen. There is no in-app install button: the browser's own menu does it.

- **iOS / iPadOS** — use **Safari** (the option is unreliable in the other iOS browsers): tap the *Share* button, scroll down the sheet, *Add to Home Screen*, then *Add*. Launch it from the new icon. iOS ignores the landscape request, so turn the device to landscape yourself.
- **Android** — use **Chrome** (Edge and Samsung Internet work too): accept the install banner if it appears, otherwise *⋮* → *Install app* (older versions say *Add to Home screen*), then *Install*. It comes up in landscape on its own.
- **Desktop** — Chrome and Edge: the install icon in the address bar, or *⋮* → *Install*. Firefox has no PWA install; just play in the tab.

## Run it locally

A modern browser (Chrome, Firefox, Edge) and any static HTTP server — no build step, nothing server side:

```bash
python3 -m http.server 8084 --directory website
```

Then open `http://localhost:8084`.

## Checks

Run from the repository root, in Node, without a browser:

```bash
node bench/bootstrap.js
node bench/animation.js
node bench/bloom.js
node bench/swipe.js
```

- `bootstrap.js` — every file served is declared in `js/libBootstrap.json`, every declared file exists once, each class after the class it extends.
- `animation.js` — the skeletal animation primitives against known results (interpolations, rotation convention, joints, events, speed jumps, cross-fade, root motion, skinning, objects taken and laid over a transition, animated and static glTF reading, allocations by frame); all must come out `ok`.
- `bloom.js` — the WebGL renderer driven by a recording fake WebGL context: without bloom nothing changes, with bloom its framebuffers, passes and restored GL state.
- `swipe.js` — the swipe gestures of the PWA core against fake touch events: threshold, one gesture per touch along the larger component (no diagonal, a crooked or curving slide stays one gesture), several fingers, cancel, queue.

## Documentation

The engine and the PWA core are documented in [./doc/](./doc/README.md).

## Tree

```
bench/                        Checks run in Node: bootstrap definitions, animation primitives, bloom, swipes
doc/                          Documentation of the engine and the PWA core, one file per subject, and the screenshot shown in this README
website/                      The showcase, served as it is
├── assets/                   The examples' objects, models, textures and world
├── css/                      Shell, showcase menu theme, network examples' page; webapp/: the structure of the generic menus
├── icon/                     The standard icon set, drawn from icon.svg
├── js/
│   ├── engine/               Spipu3D — the game-agnostic 3D engine: viewport, lights, render loop, frustum culling, FPS physics
│   │   ├── animation/        Skeletal animation: matrices and quaternions, skeleton and pose, curves, clips and events, skinned mesh, player (cross-fade, root motion), animated instance
│   │   ├── entity/           Object3d, Billboard, Instance (keyframes/triggers/cycles), AnimatedModel, StaticModel, User, UserCommand, World, external forces
│   │   ├── hud/              HUD bases (debug overlay, screen flash)
│   │   ├── input/            FPS controller over the webapp devices: game actions, gamepad and touch layouts, and the command sampler
│   │   ├── interaction/      Interaction bases (switch modes once/timed/toggle)
│   │   ├── loader/           URL or in-memory loaders (textures, objects, instances, interactions, world, glTF animated and static models)
│   │   ├── model/            ModelMesh: the geometry of a model read from a file, made into an Object3d
│   │   ├── renderer/         webgl / full / flat / fast renderers
│   │   └── sound/            Audio primitives: shared AudioContext with music/effects buses, in-memory PCM samples, tone synthesis, music player over a swappable synth contract
│   ├── showcase/             The showcase: navigator, menu screens, options and settings (IndexedDB), texts (en + fr + it + es)
│   │   └── example/          The examples, each a class run like a level (load, scene, frame loop, back to the menu)
│   └── webapp/               PWA core — bootstrap/versioning, IndexedDB wrapper with versioned schema upgrades, persistent settings, translation catalog, content hash, wake lock, iOS viewport
│       ├── input/            Raw input devices: keyboard, mouse, gamepad with rebindable actions, virtual touch gamepad laid out by the page, swipe gestures
│       ├── menu/             Building blocks of DOM menus: letterboxed display, list navigation (mouse, keyboard, gamepad, touch), modals, settings pages, on-screen keyboard, the multiplayer entry, pairing and lobby modals, their texts
│       ├── net/              Peer-to-peer network layer — WebRTC and loopback links, compact signals, pairing codes and flows, messages, ping, star sessions; the game session over them — protocol, lobby, main and sub sessions with the game's hooks, synchronous turn cycle, on-screen notice
│       └── qr/               QR code writing, camera scanning, camera probe and the pairing view (code shown, code read)
└── lib/
    ├── libadlmidi/           Vendored libADLMIDI-JS OPL3 synthesizer (LGPL v3 — own LICENSE.md + modification README.md)
    ├── oswald/               Vendored Oswald font of the menus (SIL OFL 1.1 — own LICENSE.md + README.md)
    └── zxing-wasm/           Vendored zxing-wasm QR code reader and writer (MIT, Apache-2.0, BSD-3 — own LICENSE.md + README.md)
```

## License

This program is distributed under the MIT License — see the [./LICENSE.md](./LICENSE.md) file, except:

* the motion capture of `website/assets/models/character.bin`, taken from the [CMU Graphics Lab Motion Capture Database](http://mocap.cs.cmu.edu) (created with funding from NSF EIA-0196217), free to use with this credit.
* the `website/lib/libadlmidi/` directory (the vendored libADLMIDI-JS music synthesizer), distributed under the LGPL v3, with its own LICENSE.md and attribution README.
* the `website/lib/oswald/` directory (the Oswald font of the menus), distributed under the SIL Open Font License 1.1, with its own LICENSE.md and attribution README.
* the `website/lib/zxing-wasm/` directory (the vendored QR code library), distributed under the MIT, Apache-2.0 and BSD-3-Clause licences of its three components, all permissive, with its own LICENSE.md.
