# Static servers

Useful for fixed boxes, LAN setups and testing. Set `SJG_STATIC_SERVERS` to a comma- or
semicolon-separated list of `host:port[:Name]` entries. They always appear in `/servers`.

```bash
# Linux / macOS
export SJG_STATIC_SERVERS="192.168.1.50:42010:Comrade's LAN Server,10.0.0.9:42011"
./run.sh
```

```powershell
# Windows
$env:SJG_STATIC_SERVERS = "192.168.1.50:42010:Comrade's LAN Server,10.0.0.9:42011"
.\run.ps1
```

The name is optional. Entries are listed alongside any servers that registered via heartbeat.
