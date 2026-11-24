# Headless server

Soviet Jump Game has **no dedicated-server binary**: the "server" *is* the retail game run
headless. It is the `sjg-gameserver` role of the combined image, so normally you just start
`docker/docker-compose.yml` and it comes up alongside the backend.

> **No game files are shipped with this project.** Mount your own legally-purchased copy at
> `/game` (compose: `SJG_GAME_DIR=...`).

## How it works

`Headless.IsHeadless()` (in `Packages.dll`) is true when the game is launched with
`-batchmode`, `-nographics`, or when a `~HeadlessDebug.txt` file sits next to the executable.
The game then boots `Bolt.Samples.HeadlessServer.HeadlessServerManager`, loads a map from
`PlayFabManager.TitleData.MapNames[MapIndex]` and creates a Bolt session.

Networking is the game's own **local UDP transport** — plain UDP, no Photon cloud.

## Finding players (and never waiting)

1. **Registration** — the patch plugin sends `POST /server/heartbeat` every 5 s for any host
   it sees serving Bolt, *including* the headless server (BepInEx and the plugin live in the
   game folder). The backend prunes entries idle for 20 s.
2. **Discovery** — patched clients `GET /servers`, then connect straight to the server's UDP
   address.
3. **Bot backfill** — the lobby targets `BotCount − (humans − 1)` bots, so a lone player is
   dropped into a full match immediately and bots yield their slots as real players join.
   Nobody ever sits in an empty lobby.

## Files

- [`gameserver/README.md`](https://github.com/gfisher1/soviet-jump-game-server/blob/main/gameserver/README.md)
- [`gameserver/run-headless.sh`](https://github.com/gfisher1/soviet-jump-game-server/blob/main/gameserver/run-headless.sh)
- [`gameserver/run-headless.ps1`](https://github.com/gfisher1/soviet-jump-game-server/blob/main/gameserver/run-headless.ps1)
- [`docker/sjg-gameserver`](https://github.com/gfisher1/soviet-jump-game-server/blob/main/docker/sjg-gameserver) — the launcher baked into the image

## Running it by hand (no Docker)

```bash
./gameserver/run-headless.sh "/path/to/Soviet Jump Game" "Soviet Jump Game Map A"
```

It exports `WINEPREFIX` (default `$HOME/.sjg-wine`), `WINEDLLOVERRIDES="winhttp=n,b"` (needed
by the BepInEx loader) and `WINEDEBUG=-all`.

Prefer a fixed, heartbeat-free listing (locked-down box, LAN, testing)? Add the server to
[Static servers](Static-Servers) instead.
