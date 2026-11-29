# Settings and options

The project contains no local paths. The paths are looked up in this order:

1. The environment variables `MS2_DATA` (the client's `Data` folder) and `MS2_NIFXML` (the path to `nif.xml`).
2. `game/local.cfg` (gitignored). Copy it from `game/settings.example.cfg`.
3. `user://settings.cfg`, the Godot user data folder. It uses the same format; the setup screen writes it.
4. For `nif.xml` only, when none of the above names one: the `external/nifxml` submodule, then the copy the setup screen
   downloaded to `user://nifxml/nif.xml`.

### Window

The window follows the client's graphic options (`GameOption.xml`, see Options below). These are the screen mode and
the resolution, applied as `MS2RenderService::OnInit` and `CWindowService::ApplyWindowMode` apply them:

- **Window** (screen mode 1): the client's window has the style `0xCA0000`: a caption, the system menu and a minimise
  box, with no maximise box and no sizing frame. Its size is the chosen resolution, clamped to the screen, and it is
  centred. The front-end scenes lay themselves out again when the window size changes.
- **Full window** (screen mode 2): on Windows, the display is switched to the chosen resolution, as the client does
  (`ChangeDisplaySettings`), and a borderless window covers it at 0,0. Leaving it, or quitting, restores the desktop's
  mode.
- A fresh or outdated option file starts as a full window at the desktop size and is saved with that mode and the
  desktop's resolution row, as the client does. A stored file's screen mode and resolution are applied.

The resolution list is the display's 32-bit modes of at least 1024x720, the client's filter. On Windows the modes come
from `EnumDisplaySettings`. On Linux they come from XRandR (the primary output's modes, read only). When the list
cannot be read, it holds only the desktop size.

Not the client:

- Windows: the display change is temporary (`CDS_FULLSCREEN`) rather than written to the registry
  (`CDS_UPDATEREGISTRY`), so a crash cannot leave the desktop at the game's resolution. The desktop's mode is also
  restored on an unhandled exception.
- Linux: the desktop's display mode is never changed. Wayland does not allow it, and on X11 a crash would leave the
  monitor at the game's resolution. The full window is a borderless window covering the screen. Its content is rendered
  at the chosen resolution and scaled to the screen with the aspect kept, so it looks like the client's mode switch.

### Options

The options dialog (in the game, Esc then Options) edits these. Sound options (category volumes, main volume, mute all, mute on
focus loss), graphics options such as antialiasing and vsync, and the screen mode and resolution take effect from the dialog. The
client's options are kept in `user://Config/GameOption.xml`, in the client's format (`Config/GameOption.xml` next to
the client). If that file is missing or not version 21, the shipped `table/default/defaultgameoption.xml` is read
instead, as the client does. Test runs can use their own file with the user argument `--options-file <path>`, so they
do not read or write the shared one.

`--language <code>` picks the UI language, as the client's `-language` does; otherwise the options file's language is used, and a fresh
file takes the region's language.

Screenshot mode runs a scripted walk of the offline field, saves frames to a folder and then quits:

```
godot-mono --path . -- --shots /some/dir
```

Navigation debug overlay: `--nav` (or F9 in the field) draws the field's navigation mesh. `src/Ms2.Navigation` builds it
with DotRecast (MIT) from the field's collision data, using the same settings as the Maple2 server fork it was adapted
from (AGPL-3.0, notices in the source files), and caches it under `user://navmesh`.
