# Launcher

The flow opens on a launcher before the client's own logo and login screens. The client has no such page; this one is
MS2Godot's, built from native Godot controls (no client movie and no client art).

- **Single player** starts the offline sandbox (see [Offline sandbox](Offline-Sandbox)): the client's login screen accepts any id and
  the character list is a stub list. No server is contacted.
- **Servers** is a list of login servers. *Add server* asks for a name and an address (`host:port`, the port from 1 to
  65535); *Edit* and *Remove* change or drop an entry. *Connect* starts the live mode against that server: the client's
  login dialog follows, and the id and password typed there are the live login. The game reads the protocol version from the
  server's hello and speaks the KMS2 (2525) or the GMS2 (12) protocol; any other version is refused. On open and on *Refresh* each entry
  gets one TCP connect with a short timeout, off the main thread, and shows reachable with the time it took, or
  unreachable. Only the address is contacted, never logged in.
- The list is `user://servers.json`, in Godot's user data folder. A missing file, or one that does not parse, is an
  empty list.
- Keys: Tab moves between controls, Enter activates the focused one, Esc closes the add/edit dialog (and quits on the
  launcher itself).

The launcher is skipped, and the run starts as it did before it existed, when the command line names a server with
`--ip=<host> --port=<n>`, together with `--ticket=<token>` (the launcher's own start) or with `MS2_LIVE_ACCOUNT`
(`user:password`), or the flow is scripted (`--flow-shots`); the test and perf scenes (`setup.tscn`, `hud.tscn`, `field.tscn`,
`tests/*.tscn`) never show it. Then the live mode runs against that address, with the ticket in the login or with that account.
An address alone does nothing. A game launcher's whole command line can be pasted: a leading bare port is the fallback for `--port`, and
`--nxapp`, `--stage`, `--title`, `--console` and unknown arguments are ignored. The ticket is a login credential and is never logged.
Godot reads the line from the engine's arguments (an exported executable takes it as is) and from the user arguments after `--`
(a project run through the editor binary needs `godot --path game -- 1234 --ticket=... --ip=... --port=...`).
