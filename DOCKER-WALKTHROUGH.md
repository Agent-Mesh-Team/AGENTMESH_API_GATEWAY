# Agent Mesh Docker walkthrough

## Start here

An **image** is a packaged copy of a program and its dependencies. A **container** is a running instance of that image. A **Dockerfile** describes how to make an image. **Compose** describes how to run the containers together. A **volume** stores files outside a container’s own filesystem so a replacement container can open the same data.

```text
Browser → 127.0.0.1:8080 → NGINX gateway → Platform, Admin, or Monitor
                                             ↓
                         Docker network → databases, Redis, and Qdrant
```

The browser uses one address. NGINX looks at the URL path and forwards the request. For example, it forwards `/api/platform/health` to `http://platform-api:8000/health`. Docker finds the destination using the Compose service name. PostgreSQL can use `5432` in two containers because each container has its own network address. Redis can do the same with `6379`.

## Why we changed it

The old setup started two Compose projects with overlapping services and several Windows port mappings. For example, Platform PostgreSQL used Windows port `5433` and container port `5432`. Monitor’s database used Windows port `5432` and container port `5432`. One root file gives the full stack one startup command, one project in Docker Desktop, and consistent application image names. The gateway is the only published port and is bound to this computer’s loopback address by default.

We checked what used each store before switching. Monitor’s API kept the PostgreSQL volume that belonged to the old gateway project. Platform’s API kept its PostgreSQL and Redis volumes. The worker uses Platform Redis and Qdrant. The old gateway Redis has no configured application client in this Compose file, and its volume was retained. We stopped the legacy containers, backed up all five volumes, and attached them by their existing names. The Monitor tables had zero rows and both Redis instances had zero keys when checked before the switch. Even empty application tables still live in a real database directory.

The alternative was to keep separate Compose projects and connect them through an explicitly shared Docker network. That makes sense when teams start, deploy, or release parts independently, but requires coordinating project names, networking, and startup across files. Another option is one root file with a development override for optional local ports. Combining the databases would be a separate data migration with its own backup and verification.

## Root `compose.yaml`, line by line

Blank lines separate sections. Repeated directives below use the same meaning each time. Indentation decides which service or setting owns each line.

| Lines | What they do |
| --- | --- |
| 1 | `name` sets the Docker project name to `agentmesh`. |
| 3–9 | Line 3 defines reusable PostgreSQL settings. `&postgres` gives that block a name. Line 4 selects PostgreSQL 16 on Alpine Linux. Line 5 starts the readiness check. Line 6 runs `pg_isready` using the container’s database and user. The double dollar signs let the container’s shell expand its own variables. Lines 7, 8, and 9 set the interval, maximum wait per check, and retry count. |
| 11–17 | Line 11 defines a reusable Redis block. Line 12 selects the Redis image. Lines 13–14 run `redis-cli ping`. Lines 15–17 set its timing and retry count. |
| 19–30 | Line 19 starts the service list. Lines 20–21 name the gateway and choose its NGINX image. Lines 22–23 map the host address and port to container port 80. `${NAME:-value}` means use the default if the variable is missing or empty. Lines 24–25 mount the gateway config read-only. Lines 26–30 check that NGINX wrote a nonempty process ID file. This check confirms a process started. An HTTP readiness check could verify more. |
| 32–39 | Line 32 names Monitor’s database. Line 33 copies the PostgreSQL defaults into this service. Lines 34–37 set the database name, user, and password. Lines 38–39 mount the existing Monitor data at the directory PostgreSQL uses. Changing these environment defaults alone does not change the credentials in an already initialized database. |
| 41–44 | Lines 41–42 name the retained Redis service and reuse the Redis defaults. Lines 43–44 attach its original storage at `/data`. |
| 46–61 | Lines 46–49 name Qdrant, select its version, and mount its storage. Lines 50–55 set up `bash -c` and pass it one folded shell command. Line 56 opens a TCP connection to Qdrant. Line 57 sends an HTTP request for `/healthz`. Line 58 looks for HTTP 200 on the response’s first line. Lines 59–61 set timing and retries. |
| 63–70 | These mirror Monitor’s PostgreSQL settings using Platform-specific variables and Platform’s own volume. |
| 72–75 | These mirror the Redis settings using Platform’s own volume. |
| 77–87 | Lines 77–79 name the Platform API, tag the resulting image, and identify its build folder. Lines 80–82 give it the internal PostgreSQL and Redis addresses. The Redis URL ends in `/0`, the logical database number. Lines 83–87 wait for both stores to report readiness. |
| 89–99 | Lines 89–91 name, tag, and build the background worker. Lines 92–94 tell it where Redis and Qdrant are. Lines 95–99 wait for those two services to report readiness. |
| 101–109 | Lines 101–104 name, tag, and locate the Platform web build. Lines 105–107 pass the API path and an empty WebSocket base as build arguments. The empty base is intended to use the browser’s current address. The Platform Dockerfile declares both arguments for the Next.js build. Lines 108–109 set startup order for the API. |
| 111–113 | Name, tag, and locate the Admin API image. |
| 115–123 | Name, tag, and locate the Admin web build. Its two build arguments tell it to live under `/admin` and send browser API requests to `/api/admin`. The final two lines start the API first. |
| 125–132 | Name, tag, and locate the Monitor API build. Its environment points to Monitor PostgreSQL. The dependency waits for that database to become healthy. |
| 134–144 | Name, tag, and locate the Monitor web build. Lines 138–140 set the browser’s page prefix and API prefix. Lines 141–142 give server-rendered pages a direct internal API address. Lines 143–144 set startup order. |
| 146–161 | Line 146 starts the volume declarations. Each three-line block gives a volume a Compose name, marks it `external`, and maps it to the existing Docker volume name. The five blocks preserve Monitor PostgreSQL, the original gateway Redis, Qdrant, Platform PostgreSQL, and Platform Redis respectively. Compose expects those volumes to exist and keeps them when this project is removed. |

## Gateway `nginx.conf`, line by line

| Lines | What they do |
| --- | --- |
| 1, 3–5 | NGINX automatically chooses its worker process count. The events block sets a connection limit per worker. |
| 7–11 | Start HTTP configuration, load common file content types, set a binary fallback, and use Docker’s internal DNS resolver. DNS answers are cached for 30 seconds here. |
| 13–16 | Reuse a supplied request ID or generate one when the header is empty. The ID helps match a browser request to backend logs. |
| 18, 20–24 | Define a per-IP rate limit, listen on container port 80, and accept incoming host names. The limit permits 10 requests per second with a short burst of up to 20 excess requests. |
| 26–33 | Lines 26–28 let browsers make cross-origin requests and list allowed methods and request headers. Line 29 returns the request ID. Lines 31–33 answer an OPTIONS preflight with HTTP 204, an empty successful response. |
| 35–44 | Select the Platform API location. Line 36 sets the upstream address. Line 37 removes the gateway prefix. Line 38 forwards the request. Lines 39–43 send the original host, client IP, forwarded IP chain, request protocol, and request ID. Closing braces end the block. |
| 46–55 | Repeat those directives for Admin, with its own prefix and port 8001. |
| 57–66 | Repeat them for Monitor, with its own prefix and port 8002. |
| 68–77 | Route WebSocket traffic to Platform. Lines 71–73 use HTTP/1.1 and pass the upgrade headers to establish the persistent connection. Lines 74–75 forward the host and request ID. Line 76 sets the upstream read timeout to one day. |
| 79–84 | Match both `/admin` and its child paths. Forward the full path to the Admin web container and pass the original host header and protocol. |
| 86–91 | Do the same for the Monitor website. |
| 93–103 | Send other routes to Platform web and pass the same forwarding headers as for the APIs. The final braces close the location, server, and HTTP blocks. |

One important fix was moving each API’s `set` before `rewrite ... break`. When `break` ran first, the address assignment could be skipped, leaving NGINX with an empty destination and returning HTTP 500.

## The seven Dockerfiles

In these files, `FROM` picks a starting image, `WORKDIR` picks a directory inside it, `COPY` adds files, `RUN` executes a command while building, and `CMD` sets the default command when a container starts. `EXPOSE` documents a container port. Compose’s `ports` setting publishes a port on Windows.

| File | Current lines |
| --- | --- |
| `agentmesh-platform/backend/Dockerfile` | 1 starts with slim Python 3.11. 2 selects `/app`. 3 copies the dependency list first so it can be cached separately. 4 installs the packages without retaining pip’s download cache in the image. 5 copies the Python app. 6 documents port 8000. 7 starts Uvicorn with the FastAPI app, listening on all interfaces inside the container. |
| `agentmesh-admin/backend/Dockerfile` | Lines 1–7 follow the same pattern on port 8001. Line 4 also gives pip a 300-second network timeout and 10 retries to tolerate slow package downloads. |
| `agentmesh-monitor/backend/Dockerfile` | 1 selects Python 3.12. 3 selects `/app`. 5 copies the dependency list. 6 installs it. 8 copies the API source. 9 copies the separate evaluation code. 11 documents port 8002. 12 starts Uvicorn on that port. |
| `agentmesh-platform/engine/Dockerfile` | 1 starts with slim Python 3.11. 2 selects `/app`. 3 copies the dependency list. 4–5 install CPU-only PyTorch. 6 installs the other packages with a longer timeout and retries. 7 copies the worker code. 8 starts Celery with informational logging. |
| `agentmesh-platform/frontend/Dockerfile` | 1–4 start a Node 20 dependency stage, choose `/app`, copy package manifests, and run npm install. 6–12 start a build stage, copy dependencies and source, declare the public API and WebSocket arguments, and build Next.js. 14–19 start a runtime stage, choose its folder, set production mode, copy the built app, document port 3000, and run npm start. |
| `agentmesh-admin/frontend/Dockerfile` | 1–5 choose Node 20, prepare `/app`, install packages, and copy the code. 6–7 accept the public page prefix and API URL. 8 builds Next.js. 10–17 create the runtime image, accept and save the page prefix for runtime, select production mode, copy the built app, document its port, and start it. |
| `agentmesh-monitor/frontend/Dockerfile` | 1–4 choose Node 20, prepare `/app`, and install packages. 5–6 copy the config and real `src` directory explicitly so an empty top-level app folder cannot hide Monitor’s routes. 7–9 accept the public prefixes and build the app. 11–15 start the runtime stage and set its page prefix and production mode. 16–20 copy the compiled app, packages, package manifest, Next.js config, and source. 21–22 document port 3000 and start Next.js. |

### Files that support those builds

- **Platform, Admin, and Monitor frontend `.dockerignore`** have the same four lines. Line 1 excludes your computer’s installed npm packages. Line 2 excludes an old local Next.js build. Line 3 excludes environment files matching `.env*`. Line 4 excludes Git metadata. Docker sends the remaining files to the builder.
- **Admin and Monitor `next.config.mjs`** have the same three lines. Line 1 exports the configuration. Line 2 takes the page prefix from the environment and falls back to an empty prefix. Line 3 closes the configuration object. The relevant home pages use Next.js `Link` so those links follow the prefix.
- **Browser API code** reads the public URL settings in the frontend builds. The Platform WebSocket change in the migration was designed to derive `ws:` or `wss:` from the browser address when given a relative route.
- **Gateway repository `README.md`** explains how to start the stack and create empty external volumes for a fresh installation. The Monitor README points to the gateway repository.

## Three older Compose files found in the workspace

The original migration removed five split Compose files. Three are present again on disk. They define standalone projects with separate names and published ports. The full stack is defined in the gateway repository’s Compose file. Starting one of these separately could create another project or run into a port conflict.

| File and lines | What the older file would do |
| --- | --- |
| `agentmesh-platform/compose.yaml` 1–18 | Set a standalone Platform project name, start PostgreSQL with database credentials, map host `5433` to container `5432`, mount the data volume, and configure its health check. |
| Same file 20–38 | Start Redis with host `6380` to container `6379`, then Qdrant with host `6335` and `6336` to container `6333` and `6334`. Both services mount data volumes. Redis has a ping check. |
| Same file 40–52 | Build the backend, publish port `8000`, supply the PostgreSQL and Redis URLs, and wait for both services to be healthy. |
| Same file 54–66 | Build the worker, give it Redis for jobs and results, tell it where Qdrant is, and wait for Redis to be healthy and Qdrant to start. |
| Same file 68–79 | Build the frontend, map host `3000` to its port `3000`, start the backend first, and declare the three project-owned data volumes. |
| `agentmesh-platform/backend/compose.yaml` 1–18 | Start the separate backend-only project with PostgreSQL. Use the same host mapping `5433:5432`, volume mount, credentials, and health check as the standalone Platform project. |
| Same file 20–25 | Start Redis, publish `6380:6379`, and mount its data. |
| Same file 27–43 | Build from the backend folder, publish `8000`, configure internal database and Redis addresses, wait for PostgreSQL readiness and Redis startup, and declare both volumes. |
| `agentmesh-admin/compose.yaml` 1–18 | Start the separate Admin project and a PostgreSQL instance, with host port `5434`, a data volume, and a readiness check. |
| Same file 20–29 | Build the Admin API, publish `8001`, supply the database URL, and wait for PostgreSQL readiness. |
| Same file 31–42 | Build Admin web, map host `3001` to container `3000`, set its localhost API URL as a runtime environment variable, start the API first, and declare the volume. Browser-facing Next.js values are generally embedded at build time, which is why the root stack passes the URL during the build. |

## What changed in code during the migration

1. The root Compose file took over image names, startup order, gateway publishing, and external volume attachments.
2. NGINX gained `/admin` and `/monitor` page routes and fixed the order of setting an API destination and rewriting the path.
3. The frontend builds gained public API or page-prefix arguments. Admin and Monitor gained Next.js base paths and prefix-aware navigation. Monitor’s Dockerfile was corrected to build from its real source folder.
4. Platform gained same-address WebSocket handling and a frontend ignore file. The worker build gained a pinned CPU-only PyTorch install. These changes live in the Platform repository.

## What the CPU change means

A Docker **build** compiles the JavaScript, installs Python libraries, and prepares images. That can use a whole CPU core or several for a while. **Running** the finished containers is a separate activity. Compose grouping, image names, and port changes primarily affect organization and access. They are unlikely to explain a large drop in CPU by themselves. The CPU-only worker build avoided downloading CUDA packages. It can still use substantial CPU when running an embedding or model job.

The observed runtime snapshot had every container below 1% CPU and the worker at 0.09% with about 124 MiB of memory. The running worker reported PyTorch `2.7.1+cpu` and four Celery worker processes. These checks confirm the current worker is idle or nearly idle and uses a CPU-only PyTorch build. There is no comparable measurement from the earlier spike, so its exact cause remains unknown.

## What I would improve next

1. **Verify reproducible builds.** Run a clean build in CI from the four sibling checkouts and test the Platform browser API calls, all gateway routes, and the worker. A successful `docker compose config` only checks the configuration format.
2. **Measure before setting limits.** Run `docker stats` at idle and again during a representative task. Record which container rises, how long the task takes, and memory use. If CPU spikes only during builds, try building services one at a time. If the running worker saturates the machine, try Celery concurrency of 2 instead of its current 4 and compare task times. Limit numerical-library threads only if profiling shows nested parallelism. Lower concurrency can improve responsiveness and reduce throughput.
3. **Make rebuilds smaller and more repeatable.** Use npm lockfiles with `npm ci` where a lockfile exists, keep dependency layers cacheable, and test Next.js standalone output so runtime images carry fewer build-time files. These changes mainly help build time and image size.
4. **Improve readiness and resource controls.** Add HTTP readiness checks for APIs and UIs where startup matters. After measuring normal peaks, consider CPU and memory limits for task-heavy services. If the retained Redis still has no consumers, consider making it optional while preserving its external volume.

References

- [Docker runtime metrics](https://docs.docker.com/engine/containers/runmetrics/)
- [Docker build cache optimization](https://docs.docker.com/build/cache/optimize/)
- [Celery worker guide](https://docs.celeryq.dev/en/stable/userguide/workers.html)
