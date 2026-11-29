# Field rendering

The camera follows the client's default field camera: a fixed direction, a field of view, and a pitch and target
height that change with the zoom distance. The values come from the field's entry in `table/fielddata.xml`, or
the client's defaults when the entry has none.

The field comes from these packs:

- `Resource/Exported.m2d`: the field entity set (`xblock/<field>.xblock`) and the model defaults (`flat/`).
- `Resource/asset-web-metadata.m2d`: maps an entity's `urn:llid:` asset id to a model path.
- `Resource/Model/Map.m2d`: the models, their textures and their PhysX collision meshes; `Effect.m2d` and
  `Textures.m2d` for textures of effect meshes.
- `Resource/Image.m2d`: the backdrop pictures (`bg/`).
- `Xml.m2d`: `mapxblock/<field>.xml` (fog, backdrop) and `table/fielddata.xml` (camera, bloom).

Field meshes are lit with the field's ambient and directional light entities, the way Gamebryo's standard
material does it: in gamma space, with the entity's material colour, vertex colours and alpha blending from the
NIF (`game/shaders/field_lit.gdshader`). Details:

- Lighting is not clamped, as in the client's HDR target. The sun's ambient colour lights the side facing away from it.
- Point and spot light entities light the field meshes they reach and every character, with the client's falloff
  (1 / max(1, constant + linear d + quadratic d²), the spot cone and exponent, no range cut-off). As in the client, a mesh
  takes at most 3 point and 2 spot lights, picked by range, bound and the light's priority (`FieldLightSet`).
- Entities without a `MaterialColor`, such as portals, keep the NIF material's own colours.
- Glow maps add their colour.
- The decal slot is drawn over the base (banner emblems).
- Additive blending is used where the alpha property asks for it.
- Flipbooks (`NiFlipController`) and uv scrolls (`NiTextureTransformController`) play, as on the water.
- Fluid cubes (water) are merged into one mesh per model, without the faces two of them share.
- The `bgDay` picture of the field's mapxblock is the backdrop (`FieldBackdrop`).

`game/scripts/Ms2Bloom.cs` is the client's bloom, a compositor effect:

1. A quarter-size copy of the scene.
2. A bright pass, max(c - threshold, 0) / (that + offset).
3. A horizontal, then a vertical 15-tap Gaussian blur (deviation 3, weights doubled), each into 8-bit targets.
4. The result is added to the scene, times bloomscale.

The values come from the field's `<hdr>` entry (defaults 0.27, 30, 2). The blur's gain of about 2 per pass is what
lifts lit floors by 15-20%.

Collision follows the client:

- The NIF's own PhysX meshes.
- For cubes without them, the box the client generates from `GeneratePhysXDimension`.
- Boxes for `PhysXWhitebox` entities.

Props without PhysX data, such as the low fences, have no collision in the client either, so the character can
step onto the water surface.

Sound comes from `Sound/MS2Sound.fev` and the `MS2Sound_*.fsb` banks next to it (FMOD Designer 4 project and FSB5 banks of
MPEG layer II). `src/Ms2.Audio` reads them without Godot: music cue id (the `<bgm id>` of `table/fielddata.xml`) to bank
sample, event path to sound definition to bank sample, volume and 3D range, and decodes the payloads to PCM. `game/audio` plays:

- the field's bgm cue, looped (an intro sample plays once first);
- the field's sound entities (flat mixin `MS2Sound`, `soundEventID`) as looped positional sounds with the event's min / max distance;
- footsteps: the ground cube's `MapAttribute` selects `groundeffect/<ground>.xml`, the action (walk, run0, run1, land) the sound
  events. The player's KF files carry no footstep text keys, so steps run at two per animation cycle;
- UI sounds by the client's key (`table/systemsound.xml`: `FieldAudio.Instance.PlayUi("button_click")`, `dialog_open`, ...).

`game/audio_probe.tscn` is a headless check of these paths.

## Shadows and particles

- The sun casts one orthogonal shadow map over a fixed range around the camera target; characters and mobs also get the
  client's ground shadow quad (`Shadow.dds`).
- Point and spot lights light meshes but cast no shadows.
- Effect particle systems (`NiPSParticleSystem`) are drawn as camera-facing or aligned quads, one MultiMesh per system.
- Glow maps feed the bloom through a separate half-size target (signs get their halo); the combination in the bright
  pass is inferred.
