# Security

## The enrollment key
There are no user accounts for the agents: every request carries the PC's **host name** and the shared **enrollment key**. The server accepts a request when the key matches.

- Anyone who knows the key can act as any host name, **including reading that host's backups**. Use a long random value and keep it secret.
- Rotating the key means changing it on the server and in every agent's `appsettings.json`, and on the recovery keys.
- Two PCs with the same host name are treated as the same device. Keep host names unique.
- A recovery USB key contains the key in clear text: store it like a password.

## The network
- The key travels in a header with every request. **Use HTTPS** outside a trusted network: put a reverse proxy with TLS in front of the server (Caddy, Traefik, nginx), allow WebSockets, and use the `https://` address in the agents.
- Better still, keep the server reachable only through a VPN (WireGuard, Tailscale).
- The agent only makes outbound connections. Nothing is opened on the PCs.

## The web interface
The web interface has **no login**: anyone who can reach port 5080 can see and change everything. Do not expose it to the internet. Restrict it to your network, a VPN, or a reverse proxy that asks for authentication.

## Your data
- Backups are stored **unencrypted** in VHDX images. Protect the server's disk (disk encryption, access rights) and its backups.
- Content is verified with SHA-256 while it is received, so corrupted or altered uploads are not stored.
- The taskbar tool talks to the service over a local pipe that any signed-in user of the PC can read and use to pause, resume or cancel a backup.

## Downloads
Verify the agent zip with `SHA256SUMS.txt` before installing it. The programs are not code-signed, so Windows SmartScreen shows a warning on the first run.
