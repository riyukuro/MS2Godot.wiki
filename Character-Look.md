# Character look

`game/scripts/character/` builds the local player:

- `StarterLook` picks the look a new character gets from `table/defaultitems.xml`. That is the first face, hair and
  ears for the gender, and the job's starter outfit (CL, PA, SH). An item fits a gender by its itemdata
  `genderLimit`.
- Colours come from `table/colorpalette.xml`. Each item uses its item model's `defaultColorIndex` row, and the skin
  uses row 0 of palette 10000.
- `net/EquipApplier` attaches the items. An item whose itemdata has `tool itemPreset` uses that item's model, as
  the female copies of the starter outfits do.

Characters are drawn with `game/shaders/character_lit.gdshader`, after the client's MS2 character materials:

- The `_C` control map blends the texture towards three dye colours. Skin parts take the skin colour pair; items
  take their dye.
- Lighting uses a squared half-lambert sun term, a Fresnel rim, the sun's ambient colour on the unlit side, and a
  red scatter band on skin.
- The light direction comes from the camera.
- The material values come from the NIF's extra data (`OverrideColor0..2`, `FresnelBoost`, `FresnelExponent`,
  `ColorBoost`).

Further material features:

- Normal maps.
- Blinn-Phong specular from the gloss map, with the NIF's specular colour and glossiness and the sun's specular colour.
- Anisotropic hair highlights along the tangent map of `MS2CharacterHairMaterial`.

The job's starter weapons come from `table/job.xml` `startItems` (one-handed `RH` / `LH`, two-handed `BH` in `RH` with
any `LH` model group linked to the left hand, and dual-wield `OH` filling `RH` then `LH`). When sheathed, each weapon
hangs at the bone its model asks for (`targetnode`: `Weapon_Side_L_Point`, `Weapon_Side_R_Point` for a left-hand
dual-wield weapon, `Weapon_Back_B_Point`, `Weapon_Back_R_Point`, or `Scene Root`) after the item's per-gender `dummy`
offset. In battle stance (`--battle`, the offline attack key `X`, or the server's `FieldAddUser` / `UserBattle` emotion
byte), weapons re-parent instantaneously to their hand points (`attachnode`, or `Weapon_Hand_R_Point` /
`Weapon_Hand_L_Point` when `table/weaponaction.xml` `allowWeapon` permits the off-hand and the asset has no world-space
dummy) with the dummy transform reset for the hand bone, and the stand/movement sequences take the weapon action's
prefix (`Sword_Attack_Idle_A`, `LargeSword_Attack_Idle_A`, etc.). States whose weapon-hold answer (the state's slot 15) is 0 (slow walk,
water idle, swim, ladder, rope, dash, mount) return the weapons to their sheathed points.

Not done: face decals (FD) on the preview. The KR itemmodel table has no `worldmode` or `worldlerp` dummy, so the world-space weapon lerp has no data to act on.

Command line, for the field and the viewer:

| argument | effect |
|---|---|
| `--gender male\|female` | default female |
| `--job <code>` | default 10, knight |
| `--battle` | start in battle stance with weapons held in hands |
| `--skin-color <row>` | palette row for the skin |
| `--hair-color <row>` | palette row for the hair |
| `--eye-color <row>` | palette row for the eyes |
