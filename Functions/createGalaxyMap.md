# Function: createGalaxyMap()

Imported from `@elite-dangerous-almanac/galaxy-map`.

> **createGalaxyMap**(`canvas`, `options?`): [`GalaxyMap`](GalaxyMap)

Builds the map on a canvas and returns its handle in the same tick. The handle takes
categories and systems before the scene data is ready, and `ready` settles when the
first frame is drawn or when the card refuses the map.

## Parameters

### canvas

`HTMLCanvasElement`

### options?

[`GalaxyMapOptions`](GalaxyMapOptions) = `{}`

## Returns

[`GalaxyMap`](GalaxyMap)
