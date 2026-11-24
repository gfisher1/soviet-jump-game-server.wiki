# Soviet Jump Game — Server

A self-hosted replacement for the dead online services of **Soviet Jump Game**
(Steam AppID `1072710`, by Fantastic Passion / Game Grumps).

It ships **one image with two roles**:

- **`sjg-api`** — a **FastAPI** service ("SovietAPI") that answers the client's login and
  matchmaking calls and keeps a **live server registry** (the server browser),
- **`sjg-gameserver`** — the retail game run **headless** under Wine: the actual gameplay
  server, which registers itself and backfills empty slots with bots.

> **No game code is shipped.** The gameserver role mounts **your own** copy of the game.

Runs on **Windows**, **Linux** and **Docker**. The client side lives in
[soviet-jump-game-patch](https://github.com/gfisher1/soviet-jump-game-patch).

## Quick start

```bash
export SJG_GAME_DIR="/path/to/Soviet Jump Game"   # your retail copy
export SJG_PUBLIC_HOST="sjg.example.com"          # what clients connect to
docker compose -f docker/docker-compose.yml up --build   # backend :8080/tcp + server :42010/udp
```

Backend only (no game files needed):

```bash
./run.sh        # Linux / macOS -> http://localhost:8080
.\run.ps1       # Windows
```

Clients then just **click MATCHMAKING**: the patch's default backend is `sjg.dnd.wtf` and it
auto-connects, falling back to a local bot match if nothing is reachable.

## Server browser

The backend keeps a live registry of game servers:

* `POST /server/heartbeat` — a host advertises itself. The patch sends this automatically for
  any host it sees serving Bolt, **including the headless gameserver container** (the plugin
  is loaded there too). The source IP is used if the body's `Address` is empty.
* `GET /servers` — the current list.
* Servers idle for 20 s are pruned.
* **Bot backfill** — lobbies target `BotCount − (humans − 1)` bots, so joining a quiet server
  drops you straight into a full match; bots step aside as real players join.

You can also list servers permanently with `SJG_STATIC_SERVERS` — see
[Static servers](Static-Servers).

## Documentation

| Page | What's in it |
| --- | --- |
| [Configuration](Configuration) | Environment variables |
| [Deployment](Deployment) | Docker, compose, the prebuilt image |
| [API](API) | HTTP endpoints |
| [Static servers](Static-Servers) | `SJG_STATIC_SERVERS` |
| [Headless server](Headless-Server) | Run the retail game as a server |
| [Protocol](Protocol) | Client ⇄ server contract |
| [Troubleshooting](Troubleshooting) | Common problems |

## Status

| Piece | State |
| --- | --- |
| Mock backend (`/authenticate`, `/server/*`, `/player/ingame/*`) | ✅ |
| Server browser (`/servers` + heartbeat + static servers) | ✅ |
| One combined image (backend + headless gameserver) | ✅ |
| Auto server registration (heartbeat) | ✅ |
| Full online matchmaking (PlayFab QoS + join) | ✅ |
| Bot backfill (a lone player never waits) | ✅ |

## Legal / disclaimer

Reverse-engineered for interoperability and preservation, with the developer's permission,
using a legally purchased copy. No game assets or binaries are included — you must own the game.

## License

MIT.
