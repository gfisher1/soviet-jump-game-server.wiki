# Headless server

The "game server" is the retail game itself run headless (`-batchmode`). The launcher and its
notes live in the repo:

- [`gameserver/README.md`](https://github.com/gfisher1/soviet-jump-game-server/blob/main/gameserver/README.md)
- [`gameserver/run-headless.sh`](https://github.com/gfisher1/soviet-jump-game-server/blob/main/gameserver/run-headless.sh)
- [`gameserver/run-headless.ps1`](https://github.com/gfisher1/soviet-jump-game-server/blob/main/gameserver/run-headless.ps1)

You supply your own legally purchased game files. The launcher starts the game in batch mode
and points it at this backend; the game then appears in the server browser (via heartbeat, or
add it to `SJG_STATIC_SERVERS`).

Dockerising it needs Wine — see the commented `sjg-gameserver` service in
`docker/docker-compose.yml`.
