# Webapp bootstrap

[← Documentation](./README.md)

Every page is loaded by the generic `appBootstrap` (global instance) from `libBootstrap.json`-style definitions (`{version, files: {assets, css, js}}`), several of which can be stacked (`v2.001|v1.018`). The showcase loads one, `js/libBootstrap.json`, which lists every file it serves — engine, PWA core, showcase and assets — so the whole application is cached at the first visit:

```html
<div id="screen"></div>
<script src="./js/webapp/appBootstrap.js"></script>
<script>
    appBootstrap.addBootstrapDefinition('/js/libBootstrap.json');
</script>
```

`js/main.js`, the last file of the list, registers the entry point (`appBootstrap.setReadyCallback(loadApp)`). A change of version triggers a full update — in PWA mode the Service Worker clears its cache and re-downloads everything; in classic mode the page reloads with `?v=` cache-busted URLs (`appBootstrap.buildUrl`).
