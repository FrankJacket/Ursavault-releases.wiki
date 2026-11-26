# Server installation

The server is a Linux container, for x64 and 64-bit ARM (ARM64) hosts: Docker picks the right one. 32-bit ARM is not supported. It runs the web interface and the API used by the agents. It listens on port **5080**.

## Data folder
> **`/data` must be a folder of the host mounted into the container (a bind mount), not a Docker named volume.** Named volumes are unstable with Ursavault.

In every example, replace `<data folder>` with the **absolute path** of the folder that will hold your backups, for example `/srv/ursavault`. A bare name (without `/`) would create a named volume. Create the folder first: the container runs as user **1654**, who must be able to write there.

```bash
sudo mkdir -p "<data folder>"
sudo chown -R 1654:1654 "<data folder>"
```

## Run it

```bash
docker run -d --name ursavault --restart unless-stopped -p 5080:5080 \
  -e EnrollmentKey=<long random value> -e TZ=America/Toronto \
  -v "<data folder>:/data" ghcr.io/frankjacket/ursavault-server:latest
```

Open `http://<docker host>:5080`.

The same image is also on Docker Hub, as [`frankjacket/ursavault-server`](https://hub.docker.com/r/frankjacket/ursavault-server): you can use that name instead of `ghcr.io/frankjacket/ursavault-server`.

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
- The folder can be on a NAS share mounted on the host. On NFS or SMB shares the permissions come from the share. As a test, add `--user 0` to run as root.
- On Docker Desktop for Windows, use a folder inside WSL: bind mounts of `C:\...` folders are slow for large images.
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
      - "<data folder>:/data"   # a folder of the host, not a named volume
      - ursavault-keys:/home/app/.aspnet/DataProtection-Keys
volumes:
  ursavault-keys:
```

Replace `<data folder>` as explained in [Data folder](#data-folder). The `ursavault-keys` volume holds no backups: it only keeps the web sessions valid across restarts.

## Update
Update the **server before the agents**: a new agent can use features an older server does not have.

```bash
docker pull ghcr.io/frankjacket/ursavault-server:latest
docker rm -f ursavault
# run the same docker run command again: the data is in your data folder
```

Do not restart the server while a backup is running: the running backup fails and has to be run again.

## Moving from a named volume
For an installation that mounts a named volume on `/data` (earlier versions of this documentation did). These commands are for a Linux host running Docker Engine.

1. Make sure no backup is running, then stop the server (`docker compose down`, or `docker stop ursavault`).
2. Find the name of the volume. With Compose it starts with the project name, for example `ursavault_ursavault-data`:

   ```bash
   docker volume ls
   ```

3. Copy its content into your data folder. The destination needs enough free space: images that share blocks can take more room once copied.

   ```bash
   sudo mkdir -p "<data folder>"
   sudo cp -a --sparse=always --reflink=auto "$(docker volume inspect -f '{{.Mountpoint}}' <volume name>)/." "<data folder>/"
   sudo chown -R 1654:1654 "<data folder>"
   ```

4. Replace the named volume with `<data folder>:/data` in your `compose.yaml` (and remove it from the `volumes:` list at the bottom) or in your `docker run` command, then start the server again.
5. Check that your backups are listed and that one can be browsed. Keep the old volume until then.

## Moving an existing server into Docker
Stop the old server and copy its data folder (`backup.db` and `backups/`) into the folder mounted on `/data`. The catalog stores the image paths as absolute paths, so an old folder such as `C:\data` must be mounted at the same path in the container.
