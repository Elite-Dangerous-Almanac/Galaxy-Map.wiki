# Interface: SystemDetails

Imported from `@elite-dangerous-almanac/galaxy-map`.

What a host's `details` loader returns.

## Properties

### actions?

> `readonly` `optional` **actions?**: readonly [`HudAction`](HudAction)[]

The footer buttons, in the order the panel shows them.

***

### description?

> `readonly` `optional` **description?**: `string`

The description, in the Markdown subset. It replaces the record's own.

***

### values?

> `readonly` `optional` **values?**: readonly [`SystemDetailValue`](SystemDetailValue)[]

The extra values, in the order the panel shows them.
