# Protocol

The full reverse-engineered client ⇄ server contract lives in the repo:

**[`docs/PROTOCOL.md`](https://git.gfi.sh/gfisher/soviet-jump-game-server/src/branch/main/docs/PROTOCOL.md)**

It documents:

- the authentication flow (`/authenticate` → JWT + account group),
- region listing and public/private matchmaking calls,
- the server heartbeat + registry model used by the server browser,
- the in-game check endpoint,
- and §4, the roadmap for full online matchmaking (PlayFab QoS + join).
