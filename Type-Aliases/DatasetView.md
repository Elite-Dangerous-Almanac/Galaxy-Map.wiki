# Type Alias: DatasetView

Imported from `@elite-dangerous-almanac/galaxy-map`.

> **DatasetView** = `ViewInput`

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

The fields are those of `ViewInput`, which the start view option reads as well. The
name stays, because hosts write it.
