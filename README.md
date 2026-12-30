# UltimateTunes server

Personal music server for the UltimateTunes app and other OpenSubsonic players, ready to run with
Docker Compose.

This repository holds the installation files and the source of the server, which arrives with each version.
Problems and questions are welcome in its issues.

- Image: `ghcr.io/alforjadigital/ultimatetunes-server` (amd64 and arm64), no sign-in needed
- Needs: Docker with Compose, and HTTPS in front (`tailscale serve` or a reverse proxy)

You are responsible for the music you add and for the terms of the services you use.

## Install

1. Get the files:
   ```sh
   git clone https://github.com/alforjadigital/ultimatetunes-server.git
   cd ultimatetunes-server
   cp .env.example .env              # then edit it
   ```
2. Create a new, empty music folder:
   ```sh
   sudo mkdir -p /srv/ultimatetunes/music
   sudo chown 10001:10001 /srv/ultimatetunes/music
   ```
3. Create the two secrets:
   ```sh
   mkdir -p secrets && chmod 700 secrets
   openssl rand -hex 32 > secrets/worker_token
   openssl rand -hex 32 > secrets/admin_session_secret
   chmod 644 secrets/*               # the containers do not run as your user
   ```
4. Start it and create the first administrator:
   ```sh
   docker compose up -d
   docker compose exec api ultimatetunes bootstrap-admin <your-name>
   docker network inspect ultimatetunes-server_default --format '{{(index .IPAM.Config 0).Gateway}}'
   ```
   Put the address printed by the last command in `UT_TRUSTED_PROXIES`, followed by `/32`, and run
   `docker compose up -d` again.
5. Publish it inside your tailnet:
   ```sh
   sudo tailscale serve --bg --https=443 http://127.0.0.1:8044
   ```

The player is at the address shown by `tailscale serve status`, and the admin panel at `/admin`.
Create an API key there and scan its QR code with the phone. Never forward port 8044 on your router.

## Update

```sh
docker compose stop && docker compose cp api:/data ./backup-data   # a copy first
git pull                          # then copy the new UT_VERSION from .env.example to .env
docker compose pull && docker compose up -d
```

If you used `ghcr.io/qtekfun/ultimatetunes-server` before, only the image name changes. Keep the same
folder and `.env`, so that Docker uses the same volumes.

## API keys

Each device signs in with a key of its own, made in `/admin`: it can be revoked without changing the
password. Players that ask for a user name and a password need one that supports OpenSubsonic API keys.

## iPod nano

An iPod nano 6 or 7 can be synced from the browser or with a small helper: see
[docs/ipod-guide.md](docs/ipod-guide.md).

## Check or build the image yourself

GitHub builds the image here ([image.yml](.github/workflows/image.yml)) and signs which commit it came from:

```sh
gh attestation verify oci://ghcr.io/alforjadigital/ultimatetunes-server:X.Y.Z --repo alforjadigital/ultimatetunes-server
docker build -f server/Dockerfile -t ultimatetunes-server .   # your own build
```

The check works from version 1.0.0 on.

## License

GPL-3.0-or-later, see [LICENSE](LICENSE).
