# API

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/authenticate` | Login; returns `{token, group}` |
| GET | `/server/regions` | Region list |
| GET | `/servers` | **Server browser list** |
| POST | `/server/heartbeat` | Register a server |
| POST | `/server/private/create` · GET `/server/private/connect/{code}` | Private matches |
| GET | `/server/public/{region}` | Public matchmaking |
| GET | `/player/ingame/{playfabId}` | In-game check |
| GET | `/health` | Liveness |

The exact request/response shapes are described in
[`docs/PROTOCOL.md`](https://git.gfi.sh/gfisher/soviet-jump-game-server/src/branch/main/docs/PROTOCOL.md).
