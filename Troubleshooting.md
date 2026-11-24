# Troubleshooting

| Symptom | Fix |
| --- | --- |
| Client can't reach the backend | Check `GET /health` returns `ok`, and that `Server.ApiBaseUrl` in the patch config matches the host/port. Remember a bare host means **HTTPS**. |
| `/servers` is empty | Nothing is heartbeating yet. Host a match with `RegisterWithServer = true`, or add fixed entries via `SJG_STATIC_SERVERS`. |
| Servers vanish from the list | They're pruned after 20 s without a heartbeat. Make sure the host keeps sending them. |
| Port 8080 already in use | Change the published port mapping (`-p 18080:8080`). |
| Token rejected by the client | The client and server must share the same `SJG_JWT_SECRET` if you re-issue tokens. |

## Where to look

- Backend logs: stdout of the process/container (`docker logs ...`).
- Client logs: `<game>/BepInEx/LogOutput.log`.
