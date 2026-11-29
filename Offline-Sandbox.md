# Offline sandbox

The offline mode is the developer sandbox: the launcher's *Single player* choice, or a direct run of a field scene. Online play
uses the server for everything below that the client leaves to it (npc spawns, portal moves, quest state). Because the sandbox
stands in for the server, some of what follows differs from the online client.

`game/scripts/world/` adds what a field shows besides its static meshes, with no server (the single player start of the launcher, or `field.tscn`; online, the server sends these):

- Portals: entities with the Portal mixin. The volume follows the client's portal box: `PortalDimension`, turned by the Z
  rotation only, centred on the position and then moved by `PortalOffset`. As in the client, a portal is an action-key
  object: standing in an enabled portal and pressing Space moves to `TargetFieldSN`. The field loads behind the target
  map's loading picture (`table/loadingimage.xml`, a random one of the map's rows and the common rows in their period),
  and the player stands at `TargetPortalID`, facing its way. The server normally answers that move; the sandbox does it
  itself.
- Self-animating props: NIFs with `NiTransformController`s on their nodes (flags, signs, the merchant cart, portal
  marks) are drawn per entity with a skeleton and a looping animation of the controllers instead of in a MultiMesh.
  FieldBuilder still builds their collision.
- Actors (`MS2Actor`): the client places these itself. `KfmAsset` names the npc model and `InitialSequence` its
  looped sequence.
- Npc spawn points: in the client, the server spawns these (FieldAddNpc). The sandbox stands in for it: one npc per
  spawn point with `IsSpawnOnFieldCreate` set. The npc id comes from `NpcList` or the model name, and the npc plays
  its idle.

- Npc presence: each npc gets the client's body capsule (`<capsule radius height ignore>` from the npc table), which
  blocks the player unless `ignore` is set, and, for rows with `nametag="1"`, the `uinametag` name tag with the npc
  title, drawn above the model and faded with distance as in the client.
- Npc talk: Space near an npc picks it the way the client does (friendly 2, then 1; within `TalkableDistance` plus the
  capsule radius; in front of the player) and opens the `uitalkcinematic` talk window. The sandbox answers for the
  server: the npc's `<select>` pages (or its first `<script>`, or a neutral line) from `script/npc`, with the portrait
  from `quest/illust`, the client's Next / Close buttons, page voices, and the npc's talk start and end sounds.
- Quest masks: npcs and portals are masked as for a fresh character (every quest untaken): the `questmasknpc` and
  `questmaskportal` tables and a portal's own `MaskQuestID` / `MaskQuestState`. A masked portal is hidden and closed.
  Portals the field keeps invisible (opened by triggers or the server) stay closed.
- Loading screen: a portal move shows the `uiloadingprogress` movie in its frame mode: the loading picture (or a
  screenshot), the top and bottom bars with a random tip from `loadingdescription.xml` and the percent, and the
  keyboard guide. It shows 0% while the field loads and 100% once it is built, then fades out over 500 ms.
- Npc animations with TBC rotation keys (key type 3) play.
- Minimap places (HUD): the field's portals and spawned npcs on the minimap as the client's minimap builds them. Npcs
  get their minimap icon (`minimapIconName`, or by boss class or function kind, else friendly / enemy). Portals get
  their icon and the target map's name as a label. A portal into an indoor field instead shows the icon of that
  field's function npc (`fieldmetadata.xml`, `npcfunctionname.xml`). Portals hidden by `MinimapIconVisible` or by the
  quest masks are left out.

`godot-mono --path game -- --sandbox-shots DIR [--sandbox-portal 20] [--sandbox-npc ID]` runs a scripted walk. It talks
to an npc in Tria and walks into it, goes into a portal and on to the target field, walks off and back into the arrival
portal, and returns to Tria. It saves screenshots along the way. `--no-npcs` skips the stand-in npcs.

The quest navigator (`src/Ms2.Quest`, drawn by `game/scripts/world/QuestGuide.cs`) follows the client: a portal graph across fields (Floyd-Warshall over FieldMetaData.xml), a straight beam from the player toward the target npc, or toward the portal on the way when the npc is in another field, and the distance text. `-- --quest-npc ID` tracks a stand-in quest on that npc (there is no quest data offline).
