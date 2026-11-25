# Server installation

The server is a Linux container, for x64 and 64-bit ARM (ARM64) hosts: Docker picks the right one. 32-bit ARM is not supported. It runs the web interface and the API used by the agents. It listens on port **5080**.

## Run it

```bash
docker volume create ursavault-data
docker run -d --name ursavault --restart unless-stopped -p 5080:5080 \
  -e EnrollmentKey=<long random value> -e TZ=America/Toronto \
  -v ursavault-data:/data ghcr.io/frankjacket/ursavault-server:latest
```

Open `http://<docker host>:5080`.

The server needs outbound HTTPS access to `api.github.com` and `github.com` to fetch the Windows agent it offers (at start-up while it has none, then daily at 01:00). Without it everything else works, and the agent is installed from a zip you download yourself.

### Settings
Settings are environment variables.

| Variable | Default | Purpose |
|---|---|---|
| `EnrollmentKey` | placeholder | The key shared by the server, the agents and the recovery keys. **You must set it** to a long random value: while it is empty or still the placeholder `<long random value>`, the server refuses every agent and recovery key, and the web interface says so. Anyone who knows the key can use the server. |
| `DataDir` | `/data` | Where the catalog (`backup.db`) and the backup images are stored. |
| `TZ` | `America/Toronto` | Time zone of the schedules (they use the server's local time). |
| `ASPNETCORE_HTTP_PORTS` | `5080` | Port inside the container. |

## Storage
- Backups grow quickly, and a full machine image is a full copy of the used space. Put `/data` on a disk sized for your backups.
- To use a folder of the host instead of a named volume (a NAS share, for example), the container runs as user **1654**, who must be able to write there:

  ```bash
  sudo chown -R 1654:1654 /srv/ursavault
  docker run ... -v /srv/ursavault:/data ...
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
  ursavault:
    image: ghcr.io/frankjacket/ursavault-server:latest
    container_name: ursavault
    restart: unless-stopped
    ports: ["5080:5080"]
    environment:
      EnrollmentKey: ${ENROLLMENT_KEY:?Set ENROLLMENT_KEY in the .env file}
      TZ: ${TZ:-America/Toronto}
    volumes:
      - ursavault-data:/data
      - ursavault-keys:/home/app/.aspnet/DataProtection-Keys
volumes:
  ursavault-data:
  ursavault-keys:
```

The second volume keeps the web sessions valid across restarts.

## Update
Update the **server before the agents**: a new agent can use features an older server does not have.

```bash
docker pull ghcr.io/frankjacket/ursavault-server:latest
docker rm -f ursavault
# run the same docker run command again: the data is in the volume
```

Do not restart the server while a backup is running: the running backup fails and has to be run again.

## Moving an existing server into Docker
Stop the old server and copy its data folder (`backup.db` and `backups/`) into the volume. The catalog stores the image paths as absolute paths, so an old folder such as `C:\data` must be mounted at the same path in the container.
