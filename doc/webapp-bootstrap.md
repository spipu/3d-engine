# Webapp bootstrap

[← Documentation](./README.md)

`appBootstrap`, the global instance of `AppBootstrap`, loads a whole PWA from JSON definitions. It checks the version, loads every file (in PWA mode, a Service Worker caches them for offline use), then calls the project's entry point.

## Page, definitions and loading

- A definition is a JSON file `{version, files: {assets: [], css: [], js: []}}`. The showcase has one, `js/libBootstrap.json`, which lists the library, engine, PWA core, showcase and asset files; with the files the Service Worker caches at install (`/`, `js/webapp/appBootstrap.js`, `css/main.css`, the manifest), the application is cached at the first visit.
- `addBootstrapDefinition(jsonUrl)` adds a definition. Several can be stacked: their files are joined in call order and their versions joined with `|` (`v2.001|v1.018`).
- Call it, and `disablePwaMode()` if needed, before `DOMContentLoaded`, when `init()` runs. With no definition, `init()` only logs an error.
- `#progressBar` gets the loading percent as its width. `#progressBarContainer` is removed once every file is loaded.

```html
<div id="screen">
    <div id="progressBarContainer"><div id="progressBar"></div></div>
</div>
<script src="./js/webapp/appBootstrap.js"></script>
<script>
    appBootstrap.addBootstrapDefinition('/js/libBootstrap.json');
</script>
```

- Files load one after the other: first `assets` (fetched only, so they enter the cache), then `css` as `<link>` tags, then `js` as `<script>` tags. A file that fails logs `Error on loading file …` and the loading stops.
- A js file registers the entry point, called once every file is loaded: `js/main.js`, the last file of the showcase list, calls `appBootstrap.setReadyCallback(loadApp)`. Without a callback, an error is logged.

## Version check, update and offline

- At start, the definitions are read from the server, bypassing the cache, and compared with the copy saved in `localStorage`. No saved copy: first install, which needs the network. Server unreachable: offline mode on the saved copy. Same version: normal start. Other version: full update.
- In PWA mode, an update makes the Service Worker delete its caches and the page reload, so every file is downloaded again. In classic mode, an active Service Worker is asked to do the same. Otherwise, the page just reloads.
- `buildUrl(url)` returns `url` in PWA mode and `url?v=<version>` in classic mode (cache busting). `fetchAsync(url)`, `fetchJsonAsync(url)` and `fetchJson(url, callback)` go through it.
- `checkForUpdate()` is for a moment when an update would disturb nobody. It reads the server version again and returns `Promise<boolean>`: true when the update starts, false when the version is the same, the server is unreachable or the start check has not chosen a version yet. It also refreshes the offline flag.
- `getVersion()` returns the running version. `getStatsText(formatSize = AppBootstrap.formatMegabytes)` returns the mode (`[PWA]` or `[Classic]`, plus ` Offline`), then in PWA mode the cache numbers (` - server: … | cache: … | size: …`, or ` - no stats` before the first answer). `askStats()` refreshes these numbers (PWA mode only); the bootstrap asks once before the ready callback.
- Each online start sends a ping `./ping.json?swBypass=1&m=install|start|update&v=<version>&t=<time>`; an offline start sends none. No ping is sent after `disablePwaMode()`.
- `appServiceWorker.js` sits next to the page and is registered as `./appServiceWorker.js`. Without Service Worker support, when its registration fails, or after `disablePwaMode()`, the classic mode runs.
- The Service Worker serves same-origin GET requests from the cache first and stores every OK response fetched on a miss. Other origins, other methods and URLs with `swBypass=1` go to the network.

## Versioning

- After any file change, increment the `version` of `js/libBootstrap.json`. It drives both the PWA cache refresh and the classic-mode cache busting. A project that copies a changed file increments the version of its own definitions as well.

## Files

| File | Role |
|------|------|
| `website/js/webapp/appBootstrap.js` | `AppBootstrap`, `appBootstrap`: version check, loading, update |
| `website/appServiceWorker.js` | Offline cache, stats, cache clearing |
| `website/js/libBootstrap.json` | Definition of the showcase |
| `website/index.html` | Page: progress bar and bootstrap call |
| `website/js/main.js` | Ready callback of the showcase |
