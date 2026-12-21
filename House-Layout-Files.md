# House layout files

MS2Godot can save the layout of a house to a file and load one back, so players can share layouts outside the game. The original client has no such file. Its own layout copies are the server's design and blueprint slots. This feature is client-side only. It sends no new packets and never places or creates items.

## Using it

The buttons are on the **Interface** tab of the game options, under **Housing**. They show only in a field, not in the lobby.

- **Export house layout...** saves the cubes placed in the house you are standing in to a `.ms2house` file. Only cubes inside the house area are saved.
- **Import house layout...** loads a file as a **plan**. Nothing is placed. In your own house, each planned cube is drawn as its item's model at half transparency, with no shadow (the same look as the cube you hold while placing). You build the layout yourself with your own items through the normal housing tools.
  - A planned cube disappears once the right item stands there at the planned rotation.
  - A cell with the right item at another rotation shows a yellow box.
  - A cell where another item stands shows a red box.
  - A planned item with no drawable model (for example an animated function cube) shows a blue box.
  - Plan cells outside the current house area (a smaller house than the one exported) are not drawn.
- After an import, a message box counts the plan's cubes by state and names up to five items your furnishing storage is missing. The chat gets the full list: for each item, how many are missing, needed and stored.
- **Clear house layout plan** removes the plan.

The plan stays loaded across fields. It is drawn only while you are in your own house.

## File format (version 1)

A layout file is UTF-8 JSON:

```json
{
  "format": "ms2godot-house-blueprint",
  "version": 1,
  "name": "My house",
  "area": 10,
  "height": 5,
  "cubes": [
    { "item": 50100101, "x": 0, "y": 0, "z": 1, "rot": 90 },
    { "item": 50200701, "x": 1, "y": 0, "z": 2, "rot": 0, "on": [1, 0, 1], "look": true }
  ]
}
```

| Field | Meaning |
|---|---|
| `format` | always `ms2godot-house-blueprint` |
| `version` | format version, a whole number. This client reads version 1 and refuses later ones |
| `name` | the house name at export. Text, cut to 64 characters, control characters removed |
| `area` | the house area (cells on a side) at export, 1 to 64 |
| `height` | the house height at export, 1 to 64 |
| `cubes` | the list of placed cubes, at most 20000 |

Each cube entry:

| Field | Meaning |
|---|---|
| `item` | the item id |
| `x`, `y`, `z` | the cell, counted from the house area's low corner (x and y from the area box's lowest cell, z from the floor cubes' lowest cell). x and y are 0 to area-1, z is 0 to 127 |
| `rot` | rotation about the vertical axis in degrees: 0, 90, 180 or 270. Optional, 0 when missing |
| `on` | optional `[x, y, z]`: the cell of the cube this one hangs on (a wall or ceiling item) |
| `look` | optional `true`: the exported cube had a custom (UGC) look. The file does not carry the look itself |

Readers ignore header and cube fields they do not know, so a later version can add fields without breaking older readers as long as the version stays the same. A change that older readers cannot read raises `version`.

## Validation

A file is untrusted. The reader checks every field.

- **The whole file is refused** (the current plan stays) when:
  - it is larger than 4 MB or is not JSON
  - `format` is wrong
  - `version` is missing or newer than this client
  - `area` or `height` is out of range
  - the cube list is missing, is not a list, or has more than 20000 entries
  - a header field appears twice
- **Only that cube entry is left out** (the import message counts these) when:
  - it is not an object, or has no item or cell
  - a field is not a whole number (or `look` is not true/false)
  - a field appears twice
  - the cell is outside the area
  - the rotation is not a multiple of 90
  - the item is not a housing item (an item with no install model or preset)
  - a second cube is in the same cell
  - it hangs on its own cell, or on a cell the file does not keep
