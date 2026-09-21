# Interface: HudInfoFields

Imported from `@elite-dangerous-almanac/galaxy-map`.

Which worked-out fields the information panel shows. Each one is on by default.

## Properties

### distanceFromSol?

> `readonly` `optional` **distanceFromSol?**: `boolean`

The distance from Sol.

***

### range?

> `readonly` `optional` **range?**: `boolean`

The range from the cursor.

***

### region?

> `readonly` `optional` **region?**: `boolean`

The galactic region. With this off the panel asks for no region, so the map never
fetches the region cell table.
