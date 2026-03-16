# n8n Docker

Docker Compose setup for running **n8n** locally.

- **n8n**: official image from `docker.n8n.io/n8nio/n8n`
- **PostgreSQL**: recommended database for credentials, executions, and workflows
- **Persistent volumes**: for n8n and PostgreSQL data
- **Timezone**: configurable (default `Atlantic/Canary`)

## Prerequisites

- [Docker](https://www.docker.com/get-started) (Docker Engine or Docker Desktop)
- [Docker Compose](https://docs.docker.com/compose/install/) (v2 or later)

## Running project

- Clone or download the project

```bash
git clone <repo-url>
cd n8n-docker
```

- Start the services

```bash
docker compose up -d
```

Images will be pulled and the n8n and PostgreSQL containers will start.

- Access n8n

With the containers running, open in your browser:

**URL**: <http://localhost:5678>

On first access you will be guided to create the instance owner user.

## Environment variables (n8n)

Variables are set in `docker-compose.yaml`. To override them without editing the file, create a `.env` and reference them as `${VAR}` in the compose. Main options in this project:

| Variable                                | Description                                                          | Value in this project                             |
| --------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------- |
| `GENERIC_TIMEZONE` / `TZ`               | Timezone (cron, Schedule Trigger, etc.)                              | `Atlantic/Canary`                                 |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | Secure config file permissions                                       | `true`                                            |
| `NODE_OPTIONS`                          | Node.js memory limit; useful for heavy workflows                     | `--max-old-space-size=4096` (4 GB)                |
| `N8N_PAYLOAD_SIZE_MAX`                  | Maximum payload size in MB                                           | `64`                                              |
| `DB_*`                                  | PostgreSQL connection (host, port, database, user, password, schema) | See `postgres` and `n8n` in `docker-compose.yaml` |

## Resources

- [n8n – Docker installation](https://docs.n8n.io/hosting/installation/docker/)
- [n8n – Configuration](https://docs.n8n.io/hosting/configuration/)
- [n8n – Environment variables](https://docs.n8n.io/hosting/configuration/environment-variables/)
- [n8n-hosting repo (Docker Compose examples)](https://github.com/n8n-io/n8n-hosting)
- [Securing n8n](https://docs.n8n.io/hosting/securing-n8n/)
