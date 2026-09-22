# Interface: DatasetView

Imported from `@elite-dangerous-almanac/galaxy-map`.

Where the camera opens on a load. It carries the fields of `StartView` and one more,
`fit`, which frames the set the load wrote. A field the entry names beside `fit` wins
over what `fit` worked out.

**A camera that already shows the new set keeps its place.** A `loadDataset` that is
not the start load leaves the view alone when all five of these hold:

1. the entry names `bounds`;
2. those bounds resolve to a restricted space, and the new set holds a system;
3. the `view` names `fit: 'systems'` and no other field;
4. the cursor is inside those bounds and the distance is at or under their far zoom
   limit;
5. the distance is at or above the distance `fit: 'systems'` writes for the new set.

A catalog of one region therefore keeps the angle and the zoom the user set up. A host
that wants every load to frame its set names a field beside `fit`, such as the pitch
the camera holds, or drops `bounds` from the entry.

The five `StartView` fields come from `./view-input`, which holds the reader both
options take.

## Extends

- [`StartView`](StartView)

## Properties

### cursor?

> `readonly` `optional` **cursor?**: readonly \[`number`, `number`, `number`\]

The point the camera centres on, in game coordinates.

#### Inherited from

[`StartView`](StartView).[`cursor`](StartView#cursor)

***

### distance?

> `readonly` `optional` **distance?**: `number`

The distance from the cursor to the camera, in light years.

#### Inherited from

[`StartView`](StartView).[`distance`](StartView#distance)

***

### fit?

> `readonly` `optional` **fit?**: `"systems"`

Centres on the box of the set and frames the whole of it.

***

### pitch?

> `readonly` `optional` **pitch?**: `number`

The camera's elevation above the galactic plane, in degrees.

#### Inherited from

[`StartView`](StartView).[`pitch`](StartView#pitch)

***

### system?

> `readonly` `optional` **system?**: `string`

The identity of a system to centre on: the `id64` where the record carries one, and
the name where it does not. The host adds its records after the map is built, so the
map holds the identity and applies it in the first frame the set holds the record.

#### Inherited from

[`StartView`](StartView).[`system`](StartView#system)

***

### yaw?

> `readonly` `optional` **yaw?**: `number`

The camera's angle around the cursor, in degrees.

#### Inherited from

[`StartView`](StartView).[`yaw`](StartView#yaw)
