# n8n via Docker Compose

## Folder layout

```
n8n-docker/
├── docker-compose.yml
├── .env
└── local-files/     # mounted inside the container at /files
```

## First run

1. Open the folder in VS Code.
2. Generate an encryption key and paste it into `.env`:

   ```bash
   openssl rand -hex 32
   ```

3. Start it:

   ```bash
   docker compose up -d
   ```

4. Open http://localhost:5678 and create the owner account.

## Everyday commands

| Task | Command |
|---|---|
| Start | `docker compose up -d` |
| Follow logs | `docker compose logs -f n8n` |
| Stop | `docker compose down` |
| Update to latest n8n | `docker compose pull && docker compose up -d` |
| Restart after editing `.env` | `docker compose up -d --force-recreate` |
| Shell inside container | `docker compose exec n8n sh` |

## Notes

- Data lives in the named volume `n8n_data`, not in this folder. `docker compose down` keeps it. `docker compose down -v` deletes it, including all workflows and credentials.
- Read and write files from workflows using `/files` inside n8n. That maps to `./local-files` on your machine.
- Changing `N8N_ENCRYPTION_KEY` after the first run makes every stored credential unreadable. Back it up.
- For webhooks that need to be reachable from the internet, run a tunnel such as ngrok or cloudflared, then set `WEBHOOK_URL` to that public URL with a trailing slash and recreate the container.

## Pinning a version

`:latest` is convenient but moves under you. For anything you depend on, pin it:

```yaml
image: docker.n8n.io/n8nio/n8n:1.115.2
```