# Interface: HudHandle

Imported from `@elite-dangerous-almanac/galaxy-map`.

What the HUD builder gives back. The map handle carries it as `hud`.

## Properties

### element

> `readonly` **element**: `HTMLElement`

The root element of the HUD.

## Methods

### categoryCountMs()

> **categoryCountMs**(): `number`

How long the category panel's last count pass took, in milliseconds. The map
re-exports it on its `debug` object, so a browser test reads the budget the pass
holds without reaching into the HUD.

#### Returns

`number`

***

### dispose()

> **dispose**(): `void`

Removes the HUD element and every listener it added.

#### Returns

`void`

***

### refresh()

> **refresh**(): `void`

Rebuilds the panels from the map's current state.

#### Returns

`void`
