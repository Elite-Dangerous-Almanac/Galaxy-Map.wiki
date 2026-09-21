# A dataset catalog

```ts
import { createGalaxyMap } from '@elite-dangerous-almanac/galaxy-map';
import type { DatasetContent } from '@elite-dangerous-almanac/galaxy-map';

const RUINS: DatasetContent = {
  categories: [{ name: 'Ruins', color: [255, 154, 60] }],
  systems: [
    {
      name: 'Guardian Ruins',
      coords: { x: 675, y: -47, z: -332 },
      categories: ['Ruins'],
    },
  ],
};

const BEACONS: DatasetContent = {
  categories: [{ name: 'Beacon', color: [153, 230, 255] }],
  systems: [
    {
      name: 'HIP 36823',
      coords: { x: 570.4, y: 17.5, z: -68.6 },
      categories: ['Beacon'],
    },
  ],
};

const map = createGalaxyMap(canvas, {
  hud: true,
  dataset: 'ruins',
  datasets: [
    {
      id: 'ruins',
      label: 'Guardian Ruins',
      collection: 'Canonn Research Group',
      view: { fit: 'systems' },
      load: async () => RUINS,
    },
    {
      id: 'beacons',
      label: 'Guardian Beacons',
      collection: 'Canonn Research Group',
      view: { fit: 'systems' },
      load: async () => BEACONS,
    },
  ],
});
```

[Run this example](https://elite-dangerous-almanac.github.io/Galaxy-Map/examples/a-dataset-catalog/)

`loadDataset(id)` calls the entry's `load()`, empties the system set and the category
table, and adds what comes back through the same calls any host uses. A later call wins.

The library fetches nothing and caches nothing: your `load()` reads the data. The HUD
draws the dataset field and the library dialog where the catalog holds entries.

## The reference

[DatasetEntry](DatasetEntry) is one entry of `datasets` and
[DatasetContent](DatasetContent) is what its `load()` gives back.
[DatasetLoadResult](DatasetLoadResult) is what `loadDataset` gives back, and
[DatasetInfo](DatasetInfo) and [DatasetView](DatasetView) are what the handle reads back
about the catalog.
