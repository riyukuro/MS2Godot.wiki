# Chinese client files

MS2Godot can run on the files of the Chinese version (CMS2). As with the other versions you bring your own files; nothing of
them is shipped.

## Which servers they fit

Servers that speak the **Korean protocol** (KMS2, version 2525). **A server that speaks the Chinese version's own protocol is
not supported**: its packets are not known, and MS2Godot does not guess at them. Global (GMS2) servers do not fit either; the
server list says so and asks before it connects.

## Setting it up

- As the only files: choose the Chinese client's `Data` folder on the setup screen of the first start.
- For one server only: open the server in the list (Add or Edit) and choose the folder in its **Game Files** row. It is shown as
  the Chinese version (CMS2).

The first start prepares the files once, which takes several minutes. Files of several versions can be used on one install; what
is prepared for one version is kept apart from the others.

## What works

The Chinese archives are split into many parts and use forms the other versions do not have; they are read directly. Maps, npcs,
sounds with the Chinese voices, films and all windows come from the Chinese files, in Chinese, drawn with that client's own
fonts. Played through on a server for the Korean version: login, making a character, quests, fights, shops, bank, mail, a
dungeon and a house.

What the Chinese client does differently by itself is followed: its chat commands, the health advice on the character list, and
the features its files turn on or off. The meret counter at the top of the screen, for example, is off there.

## Good to know

- The server decides what exists, and it knows items the Chinese files do not. Some 900 items of the Korean version have data
  but no name there, and about 680 have no data at all. Both are shown under their number, in the bag and in every other window.
  An item without data has a plain icon when its picture is missing too, and it can be moved, sold, dropped or stored. An item
  that only the Chinese version has is refused by a server for the Korean version.
- The server also decides which character names it takes. Many allow Latin letters and digits only, and then refuse a Chinese
  name with the Chinese client's own message. Chat and mail take Chinese text, and Korean text of other players is shown.
- Revival, crafting and design market fees are shown as a server for the Korean version charges them. The Chinese client's own
  formulas differ and would show prices nobody asks for.
- MS2Godot's own texts (launcher, added options) have a Chinese translation. It is machine written, corrections are welcome.
- Some map names are Korean in the Chinese files themselves.
