# Loading

[← Documentation](./README.md)

Everything a scene uses goes through the global `loader` (one `Loader` object), which has one sub-loader per kind of entity, filled from URLs or from data built in memory. When all of them are ready, it finalizes every entity and calls your callback.

## The loader

- The sub-loaders: `textures()`, `objects()`, `instances()`, `interactions()`, `world()`, `staticModels()`, `animatedModels()`; `loader.reset()` empties them all and removes the callback, before a new scene.
- `setCallback(fn)` sets the function called once all is loaded (at once if already loaded); `clearCallback()` removes it, so entities added at runtime do not call it again.
- `beginBatch()` suspends the global check (a `loadFromData` is synchronous and would finalize everything after each call); `endBatch()` runs it once: when every sub-loader is ready, it finalizes textures, animated models, static models, objects, instances, interactions, then the world.

## Sub-loaders

- Shared by all but the world loader (`abstractLoader.js`): `load(url)` returns the entity id; a URL already loaded returns the same id (the objects loader always loads a fresh one).
- `loadByCode(code, url)` also registers a name (it returns nothing), and throws if the code is taken or the URL already has another code; `loadFromData(code, data)` builds from memory (`code` may be `null`) and returns the id (interactions take one argument, see below).
- `spawnFromData(code, data)` (not on interactions) is the runtime version: it finalizes only this entity, with no global check and no world collision rebuild.
- `get(id)`, `getAll()`, `getByCode(code)` throw while loading; `getByCode` throws on an unknown code, `idByCode(code)` returns `null`.
- Textures: an `ImageData`.
- Objects: `{textures?, points, faces, tint?}`, a texture entry being a URL or a loaded texture id; `loadBillboardFromData(code, data)` adds a billboard.
- Instances: the data of `Instance.populate` (`object` is a loader id or a URL); a `data.code` is registered as a code too, and replaces the code given to `loadFromData`; without one, the instance keeps that code.
- Interactions: `loadFromData(interaction)` takes one built `AbstractInteraction`; by URL, the script must call `loader.interactions().register(interaction)`.
- World: `load(url)` reads a JSON (user, background, sky, lights, `map`, `instances`, `interactions`) and loads the map as code `map`; `loadFromData(definition)` needs the map (code `map`), instances and interactions already loaded. `get()` returns the `World`.
- glTF models: a `.gltf` and the single `.bin` next to it, or `{gltf, binary}` in `loadFromData` (see [Models](./models.md)).

## In-memory loading

A game can build its world from data instead of URLs:

```javascript
loader.reset();
loader.beginBatch();                                    // suspends the global finalize check
const texId = loader.textures().loadFromData(null, imageData);          // ImageData
const objId = loader.objects().loadFromData('map', {textures: [texId], points, faces});
loader.instances().loadFromData(null, {...instanceData, object: objId});
loader.interactions().loadFromData(new SwitchInteraction('door'));
loader.world().loadFromData(definition);                // user, background, lights
loader.setCallback(init);
loader.endBatch();                                      // finalizes everything once, fires init
```

## Files

| File | Role |
|---|---|
| `website/js/engine/loader.js` | The global `loader`, batches and callback |
| `website/js/engine/loader/abstractLoader.js` | Shared methods of the sub-loaders |
| `website/js/engine/loader/worldLoader.js` | The world and its users |
| `website/js/showcase/example/abstractShowcaseExample.js` | Reference batch load |
