# Deployment

## Docker Compose

```bash
docker compose -f docker/docker-compose.yml up --build
```

It builds from `docker/Dockerfile` and publishes:

| Port | Proto | Purpose |
| --- | --- | --- |
| 8080 | tcp | the HTTP API (what the client talks to) |
| 42010 | udp | the game server (only if you also run one) |

Set `SJG_PUBLIC_HOST` to the address clients should be told to connect to, and
`SJG_JWT_SECRET` to a long random string. See [Configuration](Configuration).

## Prebuilt image (CI)

Every push to `main` and every `v*` tag builds and publishes
`git.gfi.sh/gfisher/soviet-jump-game-server:latest` (plus `:sha-<sha>` and the tag name) to
the Gitea container registry.

## On a host that cannot reach the registry

Each `v*` release attaches a `docker load`-able tarball:

```bash
docker load -i soviet-jump-game-server-v1.0.0.tar.gz

docker run -d --name sjg --restart unless-stopped \
  -p 8080:8080 \
  -e SJG_PUBLIC_HOST=your.host.example \
  -e SJG_JWT_SECRET=change-me \
  git.gfi.sh/gfisher/soviet-jump-game-server:latest
```

## Behind a domain

The patch's default backend is **`sjg.dnd.wtf`**, and a bare host is assumed to be **HTTPS**.
Put a reverse proxy (TLS) in front of `:8080` and the default works with no client config.
For a plain-HTTP or non-standard endpoint, use a full URL with a scheme, e.g.
`http://192.168.2.3:8080/`.

## Health check

`GET /health` returns `ok` — handy for compose healthchecks and probes.
