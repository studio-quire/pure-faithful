# Changelog

Every release has one version number, shared by the mods, the LWJGL component, the pack and the server package
(docs/release.md > Versions). Newest first. Entries say what a player or server owner notices; the commits have the
rest.

## 0.1.8 (2026-12-21)

Released with Old Faithful 0.2.11, which carries it. Worth updating for: it fixes several ways a world could still lose
land, or a player what they carried. We found them going over our own code, not from a world that was lost.

- If another program (cloud sync, an antivirus, a backup) was holding one of a world's region files as the game opened
  it, the land in it, 512 by 512 blocks, came up as new land, as in beta, and once the file was let go the new land
  could be saved over yours. Now nothing is saved over it. The land still shows as new until the file can be opened,
  and nothing you do there meanwhile is kept; the game says so in chat (a server, in its log). Leaving the world and
  coming back once the file is free brings yours back; on a server, restart it.
- Land that couldn't be saved, because the disk was full, is saved once there's room, as long as the game still has it
  loaded: it tries again every 30 seconds and when you leave the world (or a server saves everything). Beta counted it
  as saved, so what you'd built there while the disk was full was gone the next time you played, unless you changed
  something there again. If the disk is still full when you leave, or on a server when everyone has moved away from that
  land, what changed there is still lost.
- Opening a world from before beta 1.3, which converts it to the newer save format, no longer deletes the old files if
  some of the land couldn't be converted (a full disk, a damaged file). Beta deleted them all the same. Now they all
  stay in the world's folder, and the game says so. It doesn't convert them again by itself, so keep a copy of that
  folder before you play on.
- When the file holding your inventory and place in the world (`level.dat`; on a server, each player's own) can't be
  read, nor a copy of it kept, the game leaves it alone and doesn't save over it. But it went on not saving after the
  file could be read again, until the game or server was restarted, so what you did in that time was lost. Now it saves
  again once you've opened the world again, or on a server rejoined, and the file has read. (A server's own `level.dat`
  still waits for its next start.)
- If the game ran out of memory while making a save safe on the disk, it no longer stops doing that for the rest of the
  session. Until now a power cut later on, or the game being killed, could have lost everything since the world was
  last saved whole.
- With another mod that reads the world from a thread of its own (some minimaps may), the game could go on using a
  piece of land it had just put away, and what changed there wasn't saved. It no longer can.
- **Updating**: import the new zip as a new instance, and before you first launch it copy these from the old one's
  `.minecraft`: `saves`, `stats` (your statistics and achievements), `config` and `options.txt` (your controls and
  options).

## 0.1.7 (2026-11-15)

Released with Old Faithful 0.2.10, which carries it.

- Opening or closing a screen (the inventory, chat, the pause menu) no longer stands still for up to a tenth of a
  second when it comes during the game's background save of its statistics: it goes on as soon as that save is done.
- Big explosions and floods of particles cost less: clearing out particles that have died no longer shifts all the
  others along, and neither does adding one once its kind is at beta's limit of 4,000 (each new one drops the oldest
  of its kind). The same particles, drawn in the same order.
- Unplugging or switching off your only display during play no longer brings a crash screen: the game's frame timing
  keeps the refresh rate it last had.

## 0.1.6 (2026-11-11)

Released with Old Faithful 0.2.6, which carries it.

- The bow, doors opening and closing, and explosions sound as they did in beta. Launchers today give later recordings
  of these four (for explosions, version 1.2's set of four in place of beta's single one), so until now every edition
  played those. Beta's explosion is still among Mojang's own files, and comes from there. Beta's bow and doors, which
  Mojang no longer offers, are fetched from the archive of beta's files kept by Modification Station, a community of
  beta modders, over HTTPS and checked against their known contents, and kept in
  `.minecraft/cache/purefaithful-hardening/`. So an instance fetches them once, on its first start; if they don't
  come then, it tries again at each start until they do. Until then the later recordings play, as before. With
  `resources.download=false` in `.minecraft/config/purefaithful-hardening.properties`, no sounds are fetched, from
  Mojang or the archive; the game writes that file on its first start, so in a new instance set it before you
  launch, creating the file if it isn't there. A settings file kept from an earlier version doesn't mention the
  fetch, but the setting works the same.

## 0.1.5 (2026-11-09)

Released with Old Faithful 0.2.3, which carries it.

- Servers make new land faster: in our tests, a server generating new chunks as fast as it could took about a third
  less time. The land is the same. The speed mod (purefaithful-speed) now works on servers too, and the server package
  includes it. Single player is unchanged.

## 0.1.4 (2026-11-08)

Released with Old Faithful 0.2.2, which carries it.

- Fixed a rare crash when a server makes a new world: about once in 900 new worlds, it stopped at "Preparing level".
- Saves: the messages in chat about trouble in a world's files (a chunk that couldn't be read, or one too big for
  beta's format) say what happened, where, and where the original is kept, without the file-format detail, which stays
  in the log. In Old Faithful or Still Faithful they start with that edition's
  name instead of Pure Faithful's.

## 0.1.3 (2026-11-02)

Bug fixes.

- Fixed a rare server crash involving pistons near the edge of the loaded area.
- Saves: a spawner set to something that isn't a mob, which only an edited world can hold, crashed the game (or
  stopped the server) whenever a player came near. It's set back to a pig spawner when its chunk loads, and reported
  with the other repairs.

## 0.1.2 (2026-11-02)

Released with the first Old Faithful, which carries it. Nothing changes for Pure Faithful players.

- The title line can name an edition built on Pure Faithful instead: Old Faithful says "Old Faithful" and its own
  version there.
- The pack's README and this one point to Old Faithful.

## 0.1.1 (2026-11-02)

Bug fixes.

- Saves: a chest, furnace, dispenser, jukebox, sign, note block or spawner whose contents can't be read now loads
  empty (reported with the rest of the damage). 0.1.0 left it with nothing behind it, and breaking such a chest,
  furnace, dispenser or jukebox crashed the game or stopped the server; worlds that 0.1.0 saved that way are mended
  when the chunk next loads.
- Server: with `allow-nether=false`, stopping or `save-all` no longer puts the world's time and weather back to where
  the session began (time 0 on a world made that way), nor replaces a new world's spawn point with the Nether's. A
  beta 1.7.3 bug; servers with the Nether on save as before.
- A double slab under another block no longer builds a face nobody can see: a little less work, the same picture.
- Display settings: `window.remember` keeps fullscreen too, and a new `window.startMaximized` opens the window
  maximised when neither Prism nor a remembered window says otherwise. Both are off here, so nothing changes unless
  you turn them on.

## 0.1.0 (2026-11-02)

The first release of Pure Faithful, for Windows.

- Runs on Java 21 on our own LWJGL (the LWJGL 2 API on LWJGL 3 and SDL3, natives built from source): its own
  resizable window, sharp on high-resolution screens, borderless fullscreen with F11, paste with Ctrl+V, mouse look
  that follows Windows' pointer settings as the original did (raw input is a setting), sound that follows a change of
  output device.
- The window opens at the size, or maximised, as set in Prism's instance settings (Window size, Start Minecraft
  maximized), as the original game did in Prism; Fabric's launch had lost those settings. (Remembering the window
  between launches is a setting, `window.remember`, off here; Old Faithful will turn it on.)
- Vsync on by default, with even frame pacing and chunk building that keeps up under it.
- Faster with the same picture: batched clouds, faster chunk lookups, light cached while a chunk is rebuilt, an
  unused per-frame calculation skipped.
- Safe online: sounds from Mojang's asset index over HTTPS, checked by hash; skins and logins over HTTPS; the access
  token never sent in the clear or printed. The client and the server are hardened against malicious servers and
  clients.
- Saves: chunks, level.dat, player and map files written so a crash or power cut leaves the old or the new version,
  never a damaged one; unreadable chunks kept in `corrupt/` and reported instead of regenerated over.
- Screenshots (F2) work after the window is enlarged.
- "Pure Faithful 0.1.0" on the title screen, under beta's version line; the client's log in
  `.minecraft/logs/purefaithful/`.
