# Deployment

One image, two roles:

| Service | Port | What it is |
| --- | --- | --- |
| `sjg-api` | `8080/tcp` | The FastAPI backend (auth + server browser) — what the client talks to |
| `sjg-gameserver` | `42010/udp` | The retail game run headless — the actual gameplay server |

> **No game code is shipped.** The `sjg-gameserver` role needs **your own** legally-purchased
> copy of the game, mounted at `/game`. The backend role needs nothing extra.

## Docker Compose

```bash
export SJG_GAME_DIR="/path/to/Soviet Jump Game"   # your retail copy (required)
export SJG_PUBLIC_HOST="sjg.example.com"          # what clients should connect to
export SJG_JWT_SECRET="$(head -c32 /dev/urandom | base64)"   # recommended

docker compose -f docker/docker-compose.yml up --build
```

That builds `docker/Dockerfile` once and runs both services from it. Compose refuses to start
the gameserver role until `SJG_GAME_DIR` is set — that is deliberate, so nobody ships a
server with no game files.

Under the hood the two roles are just two commands on the same image:

```bash
# backend
docker run -d --name sjg-api -p 8080:8080 \
  -e SJG_PUBLIC_HOST=sjg.example.com \
  git.gfi.sh/gfisher/soviet-jump-game-server:latest \
  uvicorn app.main:app --host 0.0.0.0 --port 8080

# gameplay server (bring your own files)
docker run -d --name sjg-gameserver -p 42010:42010/udp \
  -v "/path/to/Soviet Jump Game:/game" -v sjg-wine:/wine \
  --entrypoint /usr/local/bin/sjg-gameserver \
  git.gfi.sh/gfisher/soviet-jump-game-server:latest
```

## Network / firewall

Clients need **both**:

* `8080/tcp` — the API (usually behind your reverse proxy on 443, since the patch's default
  backend `sjg.dnd.wtf` is assumed to be HTTPS);
* `42010/udp` — gameplay. **UDP, not TCP**, and it must be forwarded unchanged from the
  outside world; Bolt cannot be proxied by a normal HTTP reverse proxy.

## Behind a domain

The patch's default backend is **`sjg.dnd.wtf`**, and a bare host is assumed to be **HTTPS**.
Put a reverse proxy (TLS) in front of `:8080`; for gameplay, forward **UDP 42010** straight to
the gameserver container. For a plain-HTTP or non-standard endpoint, give clients a full URL
with a scheme (e.g. `http://192.168.2.3:8080/`) in `Server.ApiBaseUrl`.

## TrueNAS (custom app)

The reference deployment runs as a single custom app with two services from the same image
(`sjg-api` publishing `8080/tcp`, `sjg-gameserver` publishing `42010/udp`), the host game
folder bind-mounted at `/mnt/Data/docker/sjg-server/game:/game`, and the app's listing
advertised through `SJG_STATIC_SERVERS=sjg.dnd.wtf:42010:Soviet Jump Game` +
`SJG_PUBLIC_HOST=sjg.dnd.wtf` (so clients get a routable address instead of the container's
private IP).

## Prebuilt image (CI)

Every push to `main` and every `v*` tag builds and publishes
`git.gfi.sh/gfisher/soviet-jump-game-server:latest` (plus `:sha-<sha>` and the tag name) to
the Gitea container registry. The GitHub mirror is
[github.com/gfisher1/soviet-jump-game-server](https://github.com/gfisher1/soviet-jump-game-server).

## On a host that cannot reach the registry

Each `v*` release attaches a `docker load`-able tarball:

```bash
docker load -i soviet-jump-game-server-v1.1.0.tar.gz
```

## Health check

`GET /health` returns `ok` — handy for compose healthchecks and probes.
