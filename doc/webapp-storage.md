# Webapp storage

[← Documentation](./README.md)

Three global pieces keep the data of a PWA: a versioned IndexedDB wrapper, persistent settings stored in it, and a translator for every user-facing text. The showcase wires them up in `ShowcaseNavigator.start()` and `js/main.js`.

## Database

- `new AppDatabaseSchema(name).addVersion(1, (upgrade) => …)`: declare the versions in order, starting at 1. Any number other than the next one throws. The schema version is the number of versions.
- On open, every step after the stored version, up to the last, runs inside the upgrade transaction. A new database runs all of them. A step that fails aborts the upgrade.
- `AppDatabaseUpgrade` has `createStore(name, {keyPath, autoIncrement, indexes: [{name, keyPath, unique}]})`, `deleteStore(name)` and `copy(from, to, transform)`. By default the key is `id`, auto-incremented. `transform` returns the new record, or null to drop it.
- `new AppDatabase(schema)`, then `await open()`, which throws without IndexedDB. `setOnBlocked(cb)` fires when the upgrade waits for other tabs that keep the old version open. `setOnClosed(cb)` fires when another tab asks for a newer version: this tab's connection is then closed.
- Reads: `get(store, key)` and `getByIndex(store, index, value)` return null when nothing is found. `getAll(store)` and `getAllByIndex(store, index, value)` return lists.
- Writes, each in one transaction: `put(store, record)`, `delete(store, key)`, `clear(store)`, `putMulti([{storeName, record}])`, `deleteMulti([{storeName, key}])` and `writeMulti(records, keys)`.
- `insert(store, record, linked = [])` adds the record under a new id. `upsert(store, uniqueIndex, record, linked = [])` writes over the record the unique index finds, or under a new id. Both return the id. The optional linked records `[{storeName, record}]` are stored under the same id.
- `AppDatabase.requestPersistentStorage()` asks the browser not to evict this origin. Call it on a user action. It returns `Promise<boolean>`.

```js
const schema = new AppDatabaseSchema('mygame').addVersion(1, (upgrade) => {
    upgrade.createStore('setting', {indexes: [{name: 'key', keyPath: 'key', unique: true}]});
});
const database = await new AppDatabase(schema).open();
const settings = await new AppSettings(DEFINITIONS, 'setting', 'key').init(database);
appTranslator.setLanguage(settings.get('display.language'));
```

## Settings

- `new AppSettings(definitions, store, keyIndex)`, or a subclass, stores `{key, value}` rows. `init(database)` loads them. If storage fails, the defaults are kept.
- A definition is `{key, nameCode, type, default, …}`. Types: `bool`; `list` with `values: [{code, label | labelCode | format}]` (format `percent`, `number` or `minutes`); `text` with `charset` and `maxLength` (the value is uppercased).
- Control bindings have an `action`. Their types are `char` (a key code, `''` for none), `padButton` (an index, null for none) and `padAxis` (`'+3'`, `'-3'` for inverted, `'none'`). `bind(def, value)` takes the control away from every other action. `applyBindings(keyboard, gamepad)` passes the bindings to the inputs.
- `get(key)` reads a value. `set(key, value)` saves in the background. Also: `getPercent(key)`, `getListLabel(def)`, `nextListValue(def, direction = 1)`, `getDefinitions(prefix)`, `getDefinition(key)`, and `resetAll()`, which clears the whole store.
- On load, a stored value that its definition refuses is repaired: a text is cleaned, anything else goes back to the default. A subclass adds types by overriding `isValidValue(def, value)`.

## Translator

- `appTranslator` is global. `addCatalog({code: {fr: '…', en: '…'}})`, `setLanguage(lang)` and `setFallbackLanguage(lang)` can be chained.
- `get(code, params = null)` fills `{name}` placeholders from `params`; a missing parameter keeps its `{name}`. An unknown code returns the code itself. A missing language uses the fallback, then the code itself. Each problem is logged once.
- `has(code)` and `getLanguage()`. `getLocale()` gives the locale for `Intl`: `en-GB`, `fr-FR`, `it-IT`, `es-ES`, or the bare code.

## Files

| File | Role |
|------|------|
| `website/js/webapp/appDatabaseSchema.js` | Versions of a database |
| `website/js/webapp/appDatabaseUpgrade.js` | Store operations of an upgrade |
| `website/js/webapp/appDatabase.js` | Open, read, write |
| `website/js/webapp/appSettings.js` | Persistent settings and bindings |
| `website/js/webapp/appTranslator.js` | `AppTranslator`, `appTranslator` |
