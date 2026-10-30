# Server installation

The server is a Linux container. It runs the web interface and the API used by the agents. It listens on port **5080**.

## Run it

```bash
docker volume create bearbackup-data
docker run -d --name bearbackup --restart unless-stopped -p 5080:5080 \
  -e EnrollmentKey=<long random value> -e TZ=America/Toronto \
  -v bearbackup-data:/data ghcr.io/frankjacket/bearbackup-server:latest
```

Open `http://<docker host>:5080`.

### Settings
Settings are environment variables.

| Variable | Default | Purpose |
|---|---|---|
| `EnrollmentKey` | placeholder | The key shared by the server, the agents and the recovery keys. **Always set it** to a long random value: anyone who knows it can use the server. |
| `DataDir` | `/data` | Where the catalog (`backup.db`) and the backup images are stored. |
| `TZ` | `America/Toronto` | Time zone of the schedules (they use the server's local time). |
| `ASPNETCORE_HTTP_PORTS` | `5080` | Port inside the container. |

## Storage
- Backups grow quickly, and a full machine image is a full copy of the used space. Put `/data` on a disk sized for your backups.
- To use a folder of the host instead of a named volume (a NAS share, for example), the container runs as user **1654**, who must be able to write there:

  ```bash
  sudo chown -R 1654:1654 /srv/bearbackup
  docker run ... -v /srv/bearbackup:/data ...
  ```

  On NFS or SMB shares the permissions come from the share. As a test, add `--user 0` to run as root.
- On Docker Desktop for Windows, prefer a named volume or a folder inside WSL: bind mounts of `C:\...` folders are slow for large images.
- Back up `backup.db` **together with** the images: the catalog and the image files must stay consistent.

## HTTPS
The enrollment key travels in a header on every agent request. Outside a trusted network, put a reverse proxy with TLS in front of the container (Caddy, Traefik, nginx) and **allow WebSockets**: the web interface needs them. Then use the `https://` address in the agents.

## Docker Compose
Create a `.env` file next to a `compose.yaml` that runs the image, and keep the key out of your repositories:

```yaml
services:
  bearbackup:
    image: ghcr.io/frankjacket/bearbackup-server:latest
    container_name: bearbackup
    restart: unless-stopped
    ports: ["5080:5080"]
    environment:
      EnrollmentKey: ${ENROLLMENT_KEY:?Set ENROLLMENT_KEY in the .env file}
      TZ: ${TZ:-America/Toronto}
    volumes:
      - bearbackup-data:/data
      - bearbackup-keys:/home/app/.aspnet/DataProtection-Keys
volumes:
  bearbackup-data:
  bearbackup-keys:
```

The second volume keeps the web sessions valid across restarts.

## Update
Update the **server before the agents**: a new agent can use features an older server does not have.

```bash
docker pull ghcr.io/frankjacket/bearbackup-server:latest
docker rm -f bearbackup
# run the same docker run command again: the data is in the volume
```

Do not restart the server while a backup is running: the running backup fails and has to be run again.

## Moving an existing server into Docker
Stop the old server and copy its data folder (`backup.db` and `backups/`) into the volume. The catalog stores the image paths as absolute paths, so an old folder such as `C:\data` must be mounted at the same path in the container.
