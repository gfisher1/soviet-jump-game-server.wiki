# Configuration

Everything is configured with environment variables (see `.env.example` and
`config/server.env.example`).

## Backend (`sjg-api`)

| Var | Default | Meaning |
| --- | --- | --- |
| `SJG_PUBLIC_HOST` | `127.0.0.1` | Address handed to clients for the game server. |
| `SJG_GAME_PORT` | `42010` | UDP port of the game server. |
| `SJG_ACCOUNT_GROUP` | `Administrator` | `ApiAccountType` returned by `/authenticate`. |
| `SJG_JWT_SECRET` | `sjg-local-secret` | HS256 secret for the issued token. |
| `SJG_STATIC_SERVERS` | *(empty)* | Always-listed servers: `host:port[:Name],…`. |
| `HOST` / `PORT` | `0.0.0.0` / `8080` | Listen address/port (used by the run scripts). |

## Game server (`sjg-gameserver`)

| Var | Default | Meaning |
| --- | --- | --- |
| `SJG_GAME_DIR` | `/game` | Where your retail game files are mounted. |
| `SJG_MATCH_MAP` | `Soviet Jump Game Map A` | Map the headless server hosts. |
| `SJG_GAME_PORT` | `42010` | UDP port it serves on. |
| `WINEPREFIX` | `/wine` | Wine prefix (keep it on a volume so it is created once). |
| `WINEDLLOVERRIDES` | `winhttp=n,b` | Required for the BepInEx loader. |

> In production, always set `SJG_JWT_SECRET` to a long random string and
> `SJG_PUBLIC_HOST` to the address clients should connect to for games
> (e.g. `sjg.dnd.wtf`), and forward **UDP 42010** to the gameserver container.
