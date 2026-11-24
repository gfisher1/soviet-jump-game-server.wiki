# Configuration

Everything is configured with environment variables (see `config/server.env.example`).

| Var | Default | Meaning |
| --- | --- | --- |
| `SJG_PUBLIC_HOST` | `127.0.0.1` | Address handed to clients for the game server. |
| `SJG_GAME_PORT` | `42010` | UDP port of the game server. |
| `SJG_ACCOUNT_GROUP` | `Administrator` | `ApiAccountType` returned by `/authenticate`. |
| `SJG_JWT_SECRET` | `sjg-local-secret` | HS256 secret for the issued token. |
| `SJG_STATIC_SERVERS` | *(empty)* | Always-listed servers: `host:port[:Name],…`. |
| `HOST` / `PORT` | `0.0.0.0` / `8080` | Listen address/port (used by the run scripts). |

> In production, always set `SJG_JWT_SECRET` to a long random string and
> `SJG_PUBLIC_HOST` to the address clients should connect to for games.
