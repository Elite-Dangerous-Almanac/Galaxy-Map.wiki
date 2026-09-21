# Interface: DatasetView

Imported from `@elite-dangerous-almanac/galaxy-map`.

Where the camera opens on a load. It carries the fields of `StartView` and one more,
`fit`, which frames the set the load wrote. A field the entry names beside `fit` wins
over what `fit` worked out.

The `StartView` fields are repeated here rather than imported, because `create-map.ts`
imports this module and not the other way round.

## Properties

### cursor?

> `readonly` `optional` **cursor?**: readonly \[`number`, `number`, `number`\]

***

### distance?

> `readonly` `optional` **distance?**: `number`

***

### fit?

> `readonly` `optional` **fit?**: `"systems"`

Centres on the box of the set and frames the whole of it.

***

### pitch?

> `readonly` `optional` **pitch?**: `number`

***

### system?

> `readonly` `optional` **system?**: `string`

***

### yaw?

> `readonly` `optional` **yaw?**: `number`
