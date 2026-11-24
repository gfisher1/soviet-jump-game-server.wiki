# Soviet Jump Game — Server

A self-hosted replacement for the dead online services of **Soviet Jump Game**
(Steam AppID `1072710`, by Fantastic Passion / Game Grumps).

It is a **FastAPI** service ("SovietAPI") that:

- answers the client's login and matchmaking calls,
- keeps a **live server registry** (the server browser),
- ships tooling to run the retail game **headless** as an actual game server.

Runs on **Windows**, **Linux** and **Docker**. The client side lives in
[soviet-jump-game-patch](https://github.com/gfisher1/soviet-jump-game-patch).

## Quick start

```bash
./run.sh                                                # Linux / macOS -> http://localhost:8080
.\run.ps1                                               # Windows
docker compose -f docker/docker-compose.yml up --build  # Docker
```

Point the patched client at it with `Server.ApiBaseUrl = http://<host>:8080/`.

## Server browser

The backend keeps a live registry of game servers:

* `POST /server/heartbeat` — a host advertises itself. The patch sends this automatically for
  matches you host (`RegisterWithServer = true`). The source IP is used if the body's
  `Address` is empty.
* `GET /servers` — the current list.
* Servers idle for 20 s are pruned.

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
| Docker image + compose | ✅ |
| Headless game-server launcher | ✅ |
| Full online matchmaking (PlayFab QoS + join) | 🚧 roadmap |

## Legal / disclaimer

Reverse-engineered for interoperability and preservation, with the developer's permission,
using a legally purchased copy. No game assets or binaries are included — you must own the game.

## License

MIT.
