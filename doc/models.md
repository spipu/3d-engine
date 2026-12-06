# Models

[← Documentation](./README.md)

The engine reads models from glTF 2.0 files: a static model (`StaticModel`, a mesh and its materials) or an animated one (`AnimatedModel`, with a skeleton, clips and sockets). A model is loaded once and shared; what is drawn is an `Object3d` built from it, placed by an `Instance`.

## Loading a model

- `loader.staticModels().loadByCode(code, url)` or `loader.animatedModels().loadByCode(code, url)` reads the `.gltf`, then the single `.bin` it names, in the same folder.
- `loadFromData(code, {gltf, binary})` takes the `.gltf` JSON and the `.bin` content (`ArrayBuffer`) already in memory; after the loader callback, `getByCode(code)` returns the model.
- Refused with an error naming the cause: another glTF version than 2, a buffer count other than one, `extensionsUsed` or `extensionsRequired`, cameras, textures, images, a material with a texture, a primitive without a material, morph targets, sparse accessors, an attribute other than `POSITION`, `JOINTS_0`, `WEIGHTS_0`, `NORMAL`, `TEXCOORD_0`, integer data that is not normalized.
- Static subset: exactly one mesh in triangles, no skin, and neither the node of the mesh nor any node above it may move it. Animated subset: exactly one skin and one skinned mesh, in triangles too.
- glTF is right-handed and the engine left-handed: x is negated on reading, and triangles turn the other way.

## Materials and colors

- `getMaterials()` returns frozen `{color, doubleSided, extras}`, `color` being `[r, g, b, a]` from 0 to 1 (the glTF base color); no palette is applied, a material may carry a `paletteIndex` (or anything else) in its `extras`.
- `ModelMesh.materialColor(material)` is the default color: `[r, g, b]` from 0 to 255, plus the alpha (0 to 1) only when below 1.
- A double-sided material gives each triangle a second, reversed face; `extras.glow: true` marks its faces `glow`.

## Placing a static model

- `staticModel.toObjectData(materialColor = ModelMesh.materialColor, mirror = false)` returns the objects loader data `{points, faces}`; `mirror` negates x and turns the faces inside out.
- Models load asynchronously: build the object in the loader callback, with `spawnFromData` so only the new entities are finalized. The instance joins `loader.instances()`, which `displayWorld()` draws; a scene drawn by hand calls `drawInstance()` between `drawInit()` and `drawFinish()`.

```javascript
const model    = loader.staticModels().getByCode('crate');
const objectId = loader.objects().spawnFromData('crate', model.toObjectData());
const id       = loader.instances().spawnFromData(null, {
    object: objectId, position: [2, 0, 0], rotation: [0, 90, 0],
    trigger: 'none', keyframes: [], collisionShape: 'none',
});
engine.drawInstance(loader.instances().get(id));   // drawn by hand, between drawInit() and drawFinish()
```

## Placing an animated model

- `new AnimatedInstance(model, {position, rotation, mirror, materialColor})` gives the character its own copy of the geometry; call `bind()` once the loader is ready (see [Animation](./animation.md)).
- `getClipNames()`, `getClip(name)`, `getSocket(name)`, `getSkeleton()` read the model (`getClip` and `getSocket` throw on an unknown name).

## Files

| File | Role |
|---|---|
| `website/js/engine/entity/staticModel.js` | `StaticModel` |
| `website/js/engine/entity/animatedModel.js` | `AnimatedModel` |
| `website/js/engine/model/modelMesh.js` | `ModelMesh`, geometry and `materialColor` |
| `website/js/engine/loader/staticModelLoader.js` | Loader of static models |
| `website/js/engine/loader/animatedModelLoader.js` | Loader of animated models |
| `website/js/engine/loader/gltfParser.js` | Reads the glTF subsets |
