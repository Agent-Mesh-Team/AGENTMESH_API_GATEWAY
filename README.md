# AgentMesh API Gateway

This repository provides the initial local-first gateway and infrastructure skeleton for the AgentMesh workspace. It is designed to run entirely with free, locally hosted Docker images.

## Workspace routing

| Repository | Docker service | External port | Gateway route |
| --- | --- | --- | --- |
| [AGENTMESH_API_GATEWAY](../AGENTMESH_API_GATEWAY) | `gateway` | `8080` | `/`, `/api/*`, `/ws/*` |
| [agentmesh-platform](../agentmesh-platform) | `platform-api`, `platform-web` | `8000`, `3000` | `/api/platform/*`, `/ws/*`, `/` |
| [agentmesh-admin](../agentmesh-admin) | `admin-api`, `admin-web` | `8001`, `3001` | `/api/admin/*` |
| [agentmesh-monitor](../agentmesh-monitor) | `monitor-api`, `monitor-web` | `8002`, `3002` | `/api/monitor/*` |

The gateway is the single entry point on `http://localhost:8080`. Platform API, admin API, monitor API, and web services are attached to `agentmesh-net`.

## Ports and infrastructure

| Service | Host port |
| --- | --- |
| Gateway | `8080` |
| PostgreSQL | `5432` |
| Redis | `6379` |
| Qdrant HTTP/gRPC | `6333` / `6334` |
| Platform API/web | `8000` / `3000` |
| Admin API/web | `8001` / `3001` |
| Monitor API/web | `8002` / `3002` |

Copy [`.env.example`](.env.example) to `.env` and replace placeholder secrets before starting infrastructure.

```powershell
Copy-Item .env.example .env
docker compose up -d
docker compose ps
```

Only gateway infrastructure services are active initially. Uncomment the ready service blocks in `docker-compose.yml` when corresponding Dockerfiles are available in the other repositories.

## Validate configuration

Validate Docker Compose rendering:

```powershell
docker compose config
```

Validate nginx from inside the gateway container (the gateway should be running):

```powershell
docker compose run --rm --entrypoint nginx gateway -t -c /etc/nginx/nginx.conf
```

Alternatively, when nginx is installed locally:

```text
nginx -t -c gateway/nginx.conf
```
