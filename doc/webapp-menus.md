# Webapp menus

[← Documentation](./README.md)

`js/webapp/menu/` builds DOM menus where mouse, touch, keyboard and gamepad all move one highlighted entry. A project creates a letterboxed display, subclasses a screen and opens modals over it. Texts come from `appTranslator`.

## Display and screens

- `new AppMenuDisplay(screenId, orientation)` (`AppMenuDisplay.LANDSCAPE` by default, or `AppMenuDisplay.PORTRAIT`), then `init(transparent = false)` (transparent: over a running game) adds to the element `screenId` a virtual 1920x1080 (or 1080x1920) screen letterboxed in the window and scales its font for the em-based `appMenu.css`. Also `getContainer()`, `destroy()`.
- Subclass `AppMenuAbstractScreen(display)`: implement `_titleText()` (the brand) and `_build()`. You can override `_onBack()`, `_footerPrefix()` (default `beta`) and `_footerOwner()` (default `Spipu`). `show()` builds the screen and its footer (version and `appBootstrap` stats); `hide()` removes it.
- Layouts: `_buildSimpleMenu(title, subtitle = null)` (a centred column) or `_buildPanel(subtitle)` (a panel, plus `_addDetailPanel()`). `_buildSimpleMenu` returns `{titleEl, subtitleEl, listEl}`, `_buildPanel` returns `{panel, subtitleEl, listEl}`. Entries: `_addListItem(listEl, label, onActivate)`, `_addListItemInfos(item, text)`, `_addBackButton(panel, label = null)` (default label `menu.back`), `_addLinks([{label, action}])`, `_addCornerButtons([{icon, label, action}])`, `_addStatus(panel)` with `_setStatus(msg)` and `_setError(msg)`.
- `_openModal(modal)` takes an `AppMenuAbstractListModal` and returns it; the screen is shown again when the modal closes, so a changed setting (such as the language) appears on it; the modal's opening method (`show()` below) is defined by the project's subclass, as `ShowcaseOptionsModal.show()` does with `_openTabs`.

```js
class HomeScreen extends AppMenuAbstractScreen {
    _titleText() { return 'MyGame'; }
    _build() {
        const {listEl} = this._buildSimpleMenu('MyGame');
        this._addListItem(listEl, 'Options', () => this._openModal(new MyOptionsModal(this._display)).show());
        this._nav.selectFirst();
    }
}
```

## List navigation and modals

- `this._nav` is an `AppMenuListNavigation`: `selectFirst()`, `selectIndex(i)`, `setOnSelect(cb)`, `addItem(el, onActivate, onAdjust = null)`. Arrows move, Enter validates, Backspace goes back, Escape too once `setEscapeAsBack(true)` is set (screens, list modals and button modals set it; the text entry modal handles Escape itself). On a gamepad, button 0 validates and button 1 goes back. Inputs pause while a modal is on top.
- `new AppMenuModal(display)` then `confirm(message, onConfirm, confirmLabel = null, cancelLabel = null, destructive = false, detail = null)`, `info(message, onClose = null)`, `notice(message, isError = false, onClose = null)`, `showLoading(message)` (ends with `close()`), `showError(message, detail, onClose)` or `choose(title, [{icon, label, hint, note, disabled, action}], {back, modalClass})` (a line break in `hint` is kept; `note` sits at the bottom of its tile; a `disabled` tile is greyed and out of reach; `back` replaces the closing of the modal by Back, `modalClass` adds a class to the modal). `AppMenuDom.setBackIcon('back')` gives every Back button of the menus an icon (none by default); `AppMenuDom.markBack(button, isBack)` marks a Back button built by the project. `AppMenuAbstractListModal`, the base of list modals, adds `setOnClose(cb)`, `_openShell(title, buttonLabel, confirmation = null)` and `_openSimpleShell(title, subtitle = null)`.

## Settings modal

- Subclass `AppMenuSettingsModal(display, settings)`. Open it with `_open(standalone, titleCode, builder, confirmation = null)` or `_openTabs(titleCode, [{titleCode, builder}], extra = null)` (`extra`: a `{labelCode, action}` button), and stack sub-pages with `_pushPage(titleCode, builder, noBack = false)` (`noBack`: the back button cannot leave it).
- `_buildSettingsList(this._settings.getDefinitions(prefix))` lists the settings: `bool` and `list` change with Left/Right, `text` opens the text entry, and `char`, `padButton` and `padAxis` open a capture page.
- Hooks: `_applySettings()` after each change, `_rebuildsPage(def)` (the language), `_activateSetting(def, valueEl)` and `_customValueText(def)` for your own types. Text pages: `_addLines(codes, params)`, `_addHeading(text)`, `_addBindings(heading, prefix)`, `_addExternalLink(url)`.

## Text entry, sound, translations

- `new AppMenuTextEntryModal(display).open(title, textDefinition, value, onValidate, onCancel = null)` shows an on-screen keyboard (`AppMenuVirtualKeyboard`, AZERTY in French, QWERTY otherwise) and reads the physical keyboard too. `onValidate` receives the cleaned value. Definition options: `masked: true` shows stars, `layout: 'phone'` a digit keypad, `cancel: 'corner'` a close cross in place of the cancel key.
- `AppMenuSound.setPlayer((event) => …)` plugs in sounds for `choose`, `cursor`, `change`, `backup`, `prompt` and `invalid`. Without a player, the menus are silent.
- `appTranslator.addCatalog(AppMenuTranslations.CATALOG)` adds the menu texts in `fr`, `en`, `it` and `es`.

## Files

| File | Role |
|------|------|
| `website/js/webapp/menu/appMenuAbstractScreen.js` | Base of the screens |
| `website/js/webapp/menu/appMenuListNavigation.js` | One selection for every input |
| `website/js/webapp/menu/appMenuModal.js` | Confirm, info, notice, loading, error, choice modals |
| `website/js/webapp/menu/appMenuSettingsModal.js` | Settings pages and captures |
| `website/css/webapp/appMenu.css` | Menu layout in em; colours come from the page theme |
