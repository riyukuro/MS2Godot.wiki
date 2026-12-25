# Testing

```
dotnet test MS2Godot.sln -c Release                              # every suite; tests that need game data skip
dotnet test tests/Ms2.Net.Tests -c Release                       # one suite
dotnet test tests/Ms2.Ui.Tests -c Release --filter FullyQualifiedName~Party
```

CI runs the first command with no game data, so the data-dependent tests skip there. For a real run, set:

| variable | meaning |
|---|---|
| `MS2_DATA` | the client's `Data` folder the tests read (the KMS2 client, or a GMS2 one) |
| `MS2_GMS2_DATA` | a GMS2 client's `Data` folder; the GMS2-only tests read it |
| `MS2_KMS_DATA` | a KMS2 `Data` folder, for KMS cases in a run whose `MS2_DATA` is GMS2 data |
| `MS2_CMS2_DATA` | a CMS2 (Chinese) `Data` folder; with it set the data tests also run on those files |
| `MS2_NIFXML` | `nif.xml`; the NIF tests also find `external/nifxml/nif.xml` (the submodule) when it is unset |

A NIF test that finds no `nif.xml` is ignored, so a run with skipped tests is not a full run.

Suites (`tests/`): `Ms2.Formats.Tests` (packs, NIF, tables), `Ms2.Swf.Tests`, `Ms2.Avm2.Tests` (the ActionScript runtime), `Ms2.Ui.Tests`
(dialogs and controllers; the largest suite, give it several GB of RAM), `Ms2.Net.Tests` (packets and protocol profiles),
`Ms2.Quest.Tests`, `Ms2.Audio.Tests`, `Ms2.Video.Tests`, `Ms2.Navigation.Tests`, `Ms2.Devtools.Tests`.

`game/tests/` holds scene checks: a scene (`*.tscn`) and a script (`*Check.cs`) that build a field or a dialog in Godot and print
or assert what they find. Run one with `godot-mono --path game res://tests/<name>.tscn` and your data configured.

`tools/perfgate` measures the game's CPU-side cost headless and compares it with a stored baseline; see its README.
The in-game debug endpoint (scene tree, screenshots, AS3 state) is described in
[docs/debug-endpoint.md](https://github.com/riyukuro/MS2Godot/blob/main/docs/debug-endpoint.md).
