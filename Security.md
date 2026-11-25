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
The web interface is protected by a **single administrator account**.

- On the first visit, a setup page asks you to create the administrator (user name and a password of at least 10 characters). Until the account exists, anyone who can reach the console can create it: do this right after starting the server.
- Passwords are stored as salted PBKDF2 hashes. After 5 wrong attempts from the same address, sign-in is blocked for 10 minutes.
- Change the password from the account menu (top right). All sessions, including the current one, are then closed.
- **Forgot the password?** Stop the server, delete the administrator from the database (`sqlite3 backup.db "DELETE FROM Admin"`, in the data folder), start it again and repeat the setup.
- The agents and the recovery keys are not affected: they keep using the enrollment key.
- The sign-in is not encrypted over plain HTTP. Outside a trusted network, use HTTPS (see above) and do not expose the console to the internet without a VPN or a reverse proxy.

## Your data
- Backups are stored **unencrypted** in VHDX images. Protect the server's disk (disk encryption, access rights) and its backups.
- Content is verified with SHA-256 while it is received, so corrupted or altered uploads are not stored.
- The taskbar tool talks to the service over a local pipe that any signed-in user of the PC can read and use to pause, resume or cancel a backup.

## Agent upgrades
An upgrade started from the console makes every PC run a new program as **LocalSystem**. The agent therefore accepts only a package **signed by the publisher** (ECDSA key kept outside the source and the servers; the public key is built into the agent) and **newer** than the installed one. Through an upgrade, a modified download, a compromised server or someone on the network cannot make an agent install another program, or an older version. This protects upgrades only: the server still decides what the agent backs up and where it restores files, so protect the server and use HTTPS. The server checks the same signature before it offers a package.

This signature is not Windows code signing: SmartScreen still does not know the programs. A first installation is only as trustworthy as where you took the zip from.

## Downloads
Verify the agent zip with `SHA256SUMS.txt` before installing it. The programs are not code-signed, so Windows SmartScreen shows a warning on the first run.
