# AgentMesh API Gateway

This repository owns the full-stack Compose file. Clone all four repositories side by side under one parent folder, with these directory names:

```text
agent mesh/
  AGENTMESH_API_GATEWAY/
    compose.yaml
  agentmesh-platform/
  agentmesh-admin/
  agentmesh-monitor/
```

Run the following commands from `AGENTMESH_API_GATEWAY`. On an existing installation, stop any standalone Compose projects that use the same ports or volumes before switching to this stack.

On a fresh installation, create the five external volumes once:

```powershell
docker volume create agentmesh_postgres-data
docker volume create agentmesh_redis-data
docker volume create agentmesh_qdrant-data
docker volume create agentmesh-platform-backend_postgres-data
docker volume create agentmesh-platform-backend_redis-data
```

```powershell
docker compose up -d --build --wait
docker compose ps
```

The gateway publishes `127.0.0.1:8080` by default. PostgreSQL, Redis, Qdrant, and the app containers communicate over the Docker network. Compose preserves the external volumes when it removes the stack.

| Component | Web route | API routes |
| --- | --- | --- |
| Platform | `/` | `/api/platform/`, `/ws/` |
| Admin | `/admin` | `/api/admin/` |
| Monitor | `/monitor` | `/api/monitor/` |

Validate the running gateway with `docker compose exec gateway nginx -t`. See the [Docker walkthrough](DOCKER-WALKTHROUGH.md) for the architecture and file-by-file explanation.
