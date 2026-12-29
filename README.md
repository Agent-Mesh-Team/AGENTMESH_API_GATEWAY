# AgentMesh API Gateway

Run the stack from the [workspace root](../README.md). The gateway is the only service that publishes a host port.

| Component | Web route | API routes |
| --- | --- | --- |
| Platform | `/` | `/api/platform/`, `/ws/` |
| Admin | `/admin` | `/api/admin/` |
| Monitor | `/monitor` | `/api/monitor/` |

From the root, validate the gateway configuration with `docker compose exec gateway nginx -t`.
