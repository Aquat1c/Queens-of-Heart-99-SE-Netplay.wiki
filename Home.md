# Queen of Heart '99 netplay: developer wiki

This wiki describes how the mod is built, for people who want to read or change its code. Each page covers one area and describes its current behaviour.

## What the mod is

The mod adds rollback netplay to the fighting game Queen of Heart '99. A launcher starts the game, injects a runtime DLL, and a replacement `ddraw.dll` draws the picture.

The mod ships four products:

- Rollback netplay: two players over UDP, with input delay and rollback chosen from a measured connection. Start at [Online session flow](Online-Session-Flow) and [Rollback and pacing](Rollback-and-Pacing).
- Spectating: viewers receive the confirmed input stream of a live match and replay it locally. Start at [Spectating](Spectating).
- Replays: games are recorded to `.q99r` files and played back with verification. Start at [Replays](Replays).
- Training: an offline practice mode with a controllable dummy, recording, savestates and a hitbox display. Start at [Training mode](Training-Mode).

## Supported game builds

Two editions of the game executable are supported, November and December. A session, a replay or a spectated stream is tied to one exact build, and two peers on different builds are refused. See [Game builds and addresses](Game-Builds-and-Addresses) and [Content and compatibility](Content-and-Compatibility).

## Architecture

The mod is three programs that run together.

1. The caster (`qoh99caster.exe`) is the launcher. It shows the menus, keeps the settings, negotiates an online session, starts the game suspended, injects the runtime DLL and hands it one configuration block. During the game it also serves spectators and writes replay files. See [Caster](Caster), [IPC](IPC) and [Spectator sidecar](Spectator-Sidecar).
2. The runtime (`qoh99_netplay.dll`) runs inside the game process. It hooks the game's per-frame dispatch and input read, walks the game to character select, and then drives every frame: it captures input, exchanges it with the peer, saves and restores game memory, rolls back and re-simulates on a misprediction, and paces the result. See [Hooks and patches](Hooks-and-Patches), [Direct boot](Direct-Boot) and [Game runtime](Game-Runtime).
3. The wrapper (`ddraw.dll`) is loaded by the game in place of DirectDraw. It emulates the surfaces the game draws into, presents the finished frame, owns the window and draws the overlay and menus. The runtime tells it which frames to show. See [Wrapper](Wrapper) and [Menus and overlay](Menus-and-Overlay).

A relay service, run separately, pairs players who cannot reach each other directly. See [Relay](Relay).

## Where to start

- To follow one frame of netplay: [Game runtime](Game-Runtime), then [Game policies](Game-Policies) and [Rollback and pacing](Rollback-and-Pacing).
- To change what travels between players: [Wire protocol](Wire-Protocol), [Player link](Player-Link) and [Transport](Transport).
- To change what the caster passes to the runtime: [IPC](IPC).
- To add or change saved game memory: [Savestate and determinism](Savestate-and-Determinism).
- To change a menu, the HUD or the overlay: [Menus and overlay](Menus-and-Overlay) and [In-game HUD](In-Game-HUD).
- To change training behaviour: [Training internals](Training-Internals) and [Training game mechanics](Training-Game-Mechanics).
- To build and run the tests: [Testing](Testing) and [Netplay tests](Netplay-Tests).
- To read a log or a crash report: [Diagnostics](Diagnostics).

## Pages

### Architecture

- [Caster](Caster): the launcher.
- [IPC](IPC): the configuration block and the launch handshake.
- [Direct boot](Direct-Boot): from launch to character select without the menus.
- [Hooks and patches](Hooks-and-Patches): what is hooked in the game and why.
- [Game runtime](Game-Runtime): the per-frame driver.
- [Game policies](Game-Policies): the pure decision code the driver calls.
- [Game builds and addresses](Game-Builds-and-Addresses): build detection and address resolution.
- [Content and compatibility](Content-and-Compatibility): installation checks and peer compatibility.

### Netplay

- [Online session flow](Online-Session-Flow): one session from host or join to launch.
- [Networking and NAT](Networking-and-NAT): sockets, routes, hole punching and port mapping.
- [Relay](Relay): the rendezvous and traffic relay service.
- [Wire protocol](Wire-Protocol): message layouts.
- [Player link](Player-Link): the in-game link between the two players, including session events.
- [Transport](Transport): the UDP pump inside the runtime.
- [Rollback and pacing](Rollback-and-Pacing): delay and rollback budgets and the rollback session.
- [Savestate and determinism](Savestate-and-Determinism): saving, restoring and hashing game memory.
- [Rematch](Rematch): the play-again prompt.

### Spectating

- [Spectating](Spectating): publication, routes and the source and viewer state machines.
- [Spectator playback](Spectator-Playback): the viewer inside the game process.
- [Spectator protocol](Spectator-Protocol): spectator wire formats.
- [Spectator sidecar](Spectator-Sidecar): the caster-side service that serves viewers.
- [Spectator topology](Spectator-Topology): the relay tree of viewers.

### Replays

- [Replays](Replays): recording, the library and playback launch in the caster.
- [Replay file format](Replay-File-Format): the `.q99r` container.
- [Replay runtime](Replay-Runtime): recording and playback inside the game.

### Training

- [Training mode](Training-Mode): what the product does.
- [Training game mechanics](Training-Game-Mechanics): the native behaviour the training code models.
- [Training internals](Training-Internals): how the product is built.

### Presentation

- [Wrapper](Wrapper): the DirectDraw replacement.
- [Menus and overlay](Menus-and-Overlay): everything drawn over the game.
- [In-game HUD](In-Game-HUD): the session state the runtime publishes to the overlay.
- [Movie playback](Movie-Playback): the opening movie.
- [Audio](Audio): sound under rollback.
- [Input](Input): bindings, devices and the input pipeline.
- [Localization](Localization): the language setting and string lookup.

### Quality

- [Testing](Testing): the test suites and how to run them.
- [Netplay tests](Netplay-Tests): the network and rollback test code.
- [Diagnostics](Diagnostics): logs, session files, crash reports and environment variables.
- [Platform](Platform): paths, encoding and Wine or Proton support.

## Glossary

- Canonical frame: a frame of the shared simulation timeline. Both players number frames the same way.
- Input delay: the number of frames between sampling a player's input and the game consuming it. Each player has their own value.
- Rollback window: the largest number of frames a player's simulation may run ahead of the remote input it has received. Past that point the simulation waits. Also called max rollback.
- Prediction: running a frame with a guessed remote input because the real one has not arrived.
- Rollback: restoring an earlier saved state and re-simulating, after a real remote input differs from the guess.
- Frontier: the next new frame a simulation will run.
- Confirmed frame: a frame for which every earlier remote input is real and any correction has finished. Only confirmed frames are hashed, recorded and sent to spectators.
- Record: one confirmed frame of input as published to spectators and replays.
- Set: the games two players play in a row by rematching. A set is one stream for spectators and one folder of replays.
- Set event: a lifecycle event (roster, match start, round end and so on) placed at an exact record boundary.
- Source and viewer: the side that serves a spectated stream and a side that receives it.
- Cushion: the number of records a viewer buffers before and during playback, so that a late packet does not stall the picture.
- Session event: an action both players must apply at the same frame, such as leaving the match or returning to character select.
- Doorway: the frame at which a prompt or transition takes over native state, and the state saved there for restore.
- Pin: a static assertion or test that fixes a value, a layout or a version number, so that changing it is a deliberate act.
- Fail closed: on an unexpected state, stop the session with a reason instead of continuing with a guess.
