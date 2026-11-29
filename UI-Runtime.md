# UI runtime

MS2Godot draws the client's own UI movies (Scaleform GFX, from `Resource/Gfx.m2d`) and runs each movie's own ActionScript.
The C++ side of each dialog is ported as a controller. The project ships no UI art, text or code from the client.

- `src/Ms2.Swf` reads the movies (layout, shapes, text, ABC bytecode); see [GfxLayout](GfxLayout).
- `src/Ms2.Avm2` is the ActionScript 3 runtime: an interpreter, and the Flash display and event classes the movies use.
- `src/Ms2.UiGen` translates every movie's ActionScript to C# from the player's own `Gfx.m2d` and compiles it with Roslyn.
  The game does this on first launch and keeps the result in its user data folder. The output is made on the player's
  machine and is never committed (CI refuses generated UI code in the repository, `tools/hooks/check-generated.sh`).
  `tools/UiGen` runs the same step by hand: `MS2_DATA=/path/to/Data dotnet run --project tools/UiGen -- --dll FILE [--out DIR]`.
- `game/ui/As3View.cs` draws a running movie's display list as Godot nodes: shapes with atlas sub-images (nine-sliced
  inside scale-9 sprites), vector fills as polygons, text, bitmaps, masks. It feeds the movie Godot's input.
- `src/Ms2.Ui` holds the dialogs' ported C++ side (`*Controller.cs` under `Hud/`, and tables and rules the dialogs use), with no
  Godot dependency. `game/ui/HudScene*.cs` hosts them in the field.
- Text uses the game's own UI fonts: `Ms2.Swf` reads the DefineFont3 outlines from `gfxfontlib` and writes a TrueType file at run
  time (`TtfWriter`), and Godot loads it as a `FontFile`. A system font (Noto Sans CJK / Noto Sans) covers missing glyphs.
- `UiBridge` carries what a dialog tells the game (the movies' `ExternalInterface.call`).

`tools/UiContract` writes the C# contract of a movie (callbacks both ways, named instances with their CLIK base, component
inspector values) from its ABC, layout and, for the host-called methods, the C++ dialog source:
`UiContract uilogindialog --cpp path/to/uilogindialog.cpp --out game/ui/contracts`. With `--lib MOVIE:CLASS[,CLASS...]` it also
writes the inspector values of library symbols the movie builds by name from a dependency movie, per class.

Open a front-end scene by itself:

```
cd game && dotnet build
MS2_DATA=/path/to/Data godot-mono --path . res://ui/login.tscn
MS2_DATA=/path/to/Data godot-mono --path . res://ui/login.tscn -- --shots DIR --clear "#e8c070"   # shots, then quit
```

## Character creation (game/ui/create)

`charcreate.tscn` runs character creation the way the client's lobby scene does. The job pick (`uicharactercreateselectdialog`, `JobSelectLogic`) shows the job tabs, name, description and art from `table/charactercreateselect.xml`, with the character list dimmed behind it. It plays the job's preview movie (`jobPreview_<code>.usm`) looped in the info panel, as the movie's `setMovieAndPlay` does. Create loads the job's create map from `table/lobbyfield.xml` (the `Character` field for most jobs), places the camera at the field's `Camera0` entity and puts a preview character at `SpawnPointPC0` in its idle pose. The customize page (`uicharactercreatedialog`, `CharacterCreateLogic`) has the gender buttons, seven categories (hair, face, makeup, skin, top, bottom, shoes) with the `table/defaultitems.xml` items for the job and gender as icon tiles, palette colours, random and back. The preview is dressed through `CreateLook`, which calls `StarterLook` and `EquipApplier`. Picking a hair or makeup item that the item model marks as customizable (`<customize scale rotation translation>`) opens the option panel (`CustomOptionPanel`): size sliders from the slot's `<scale>` ranges, the makeup angle, and the position presets from the `<custom>` lists. A new item starts from the client's defaults: a random preset and a random `<scale>` value (`ItemCustomize`, `CustomValues`). Create asks for a name and checks it as the client does. `BanTextChecker` in Ms2.Formats is a port of `CBanTextChecker`: 2 to 12 letters, Hangul counting twice, no spaces or punctuation, then the locale's word tables (`string/<lang>/reserveIDAll.xml`, `reserveIDAny.xml`, `reserveWord.xml`, `banWord.xml`, `startWithWord.xml`, `banWordAll.xml`), with the client's messages. It then builds the CharacterManagement create request with Ms2.Net (`CreateCharacter` plus `CreateItem` for the item block, with the hair and makeup values after the colour). Run on its own, the scene only prints the request; in the game flow the live session sends it.

The game flow uses `CharacterCreateScene`'s static entry and exit:
- `Enter(tree, startJob)` opens the job pick.
- `CharacterCreated(packet, bytes)` fires on a confirmed name.
- `Cancelled` fires on the job page's back button.
- `CreateFailed(message)` puts a server refusal under the name input.

Not ported:
- the guide videos of the option panel
- the camera edit overlay
- size and position changes on the preview: there are no morph weights, no face decals and no pony parts yet; the values only go into the request

```
MS2_DATA=/path/to/Data MS2_NIFXML=/path/to/nif.xml godot-mono --path . res://ui/charcreate.tscn            # job pick, then create
MS2_DATA=... godot-mono --path . res://ui/charcreate.tscn -- --page create --job 10 --gender female --shots DIR
```
