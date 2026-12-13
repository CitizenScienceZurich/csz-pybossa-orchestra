# csz-pybossa-orchestra

Docker Compose stack for the **PyBossa backend** of the CSZ Lab: the PyBossa web app (served through uWSGI), its background workers, and Redis.

## Platform overview

The CSZ Lab (`lab.citizenscience.ch`) is a citizen-science project builder: a Vue single-page app on top of a [PyBossa](https://github.com/Scifabric/pybossa) backend. Each role lives in its own repo and runs as its own Compose stack. In deploy, each stack runs on its own VM. In local dev, all stacks run side by side on one machine.

```
                         Internet (HTTPS)
                                │
                     csz-internal-proxy          nginx · TLS · Let's Encrypt
          ┌─────────────────────┼──────────────────────┐
          │ /                   │ /pybossa             │ /pgadmin4/
          ▼                     ▼                      ▼
  csz-lab-orchestra    csz-pybossa-orchestra ──► csz-pybossa-database
  nginx serving        nginx → uWSGI → PyBossa   PostgreSQL 16 + pgAdmin
  csz-lab-app (Vue)    rq worker · scheduler
                       Redis master/replica/sentinel

  VMs share the private network 192.168.0.0/24; hostnames *.csz.internal come from csz-internal-dns.
  The browser loads the SPA from / and calls the PyBossa API on the same origin under /pybossa, so there is no CORS.
```

| Repo | Role |
|---|---|
| [csz-internal-proxy](https://github.com/CitizenScienceCenter/csz-internal-proxy) | Public entry point: TLS termination and path routing |
| [csz-lab-orchestra](https://github.com/CitizenScienceCenter/csz-lab-orchestra) | Frontend stack that builds and serves `csz-lab-app` |
| [csz-lab-app](https://github.com/CitizenScienceCenter/csz-lab-app) | Vue 2 SPA, the project builder UI (submodule of csz-lab-orchestra) |
| **[csz-pybossa-orchestra](https://github.com/CitizenScienceCenter/csz-pybossa-orchestra)** | **Backend stack: PyBossa, workers, Redis (this repo)** |
| [pybossa-postgresql](https://github.com/CitizenScienceCenter/pybossa-postgresql) (`csz-pybossa-database`) | PostgreSQL + pgAdmin, backups |
| [c3s-internal-dns](https://github.com/CitizenScienceCenter/c3s-internal-dns) (`csz-internal-dns`) | bind9 DNS for `*.csz.internal` |
| [task-presenter-projects](https://github.com/CitizenScienceCenter/task-presenter-projects) | Task presenter code for individual citizen-science projects |
| [pybossa](https://github.com/CitizenScienceCenter/pybossa) | CSZ fork of PyBossa (branch `prod` is deployed here; branch `docker` has a single-host stack) |

Start order (dev and deploy): **database → pybossa-orchestra → lab-orchestra → proxy**.

## Services

| Service | Image / Dockerfile target | Role |
|---|---|---|
| `redis-master` | `redis:latest` | Cache and job queue (port 6379 published) |
| `redis-replica` | `docker/redis/Dockerfile` → `redis-replica` | Replica of `redis-master` |
| `redis-sentinel` | `docker/redis/Dockerfile` → `redis-sentinel` | Monitors master `mymaster`. PyBossa finds Redis through the sentinel (port 26379 published) |
| `pybossa-server` | `docker/pybossa/Dockerfile` → `pybossa-server` | Flask app under uWSGI, mounted at `/pybossa`, listening on a **unix socket** in the shared `uwsgi-socket` volume |
| `pybossa-worker` | → `pybossa-worker` | rq worker (queues `scheduled_jobs super high medium low email maintenance`). Its entrypoint **initialises the DB schema** on first start |
| `pybossa-scheduler` | → `pybossa-scheduler` | `rqscheduler` that enqueues periodic jobs every 60 s |
| `webserver` | `nginx:latest` | Passes `/pybossa` to the uWSGI socket and serves `/pybossa/static` from the shared `static-files` volume |

Request path: `proxy → webserver:80 → unix:/app/uwsgi/pybossa.sock → pybossa-server`. The unix socket is used instead of TCP for performance ([benchmark](https://blog.myhro.info/2017/01/benchmarking-ip-and-unix-domain-sockets-for-real)).

### Image build (`docker/pybossa/Dockerfile`)
`base` (python 3.8-slim, system libs, non-root user `pybossa`) → `dependencies` (venv, `docker/pybossa/requirements.txt`, **`git clone --branch prod` of [CitizenScienceCenter/pybossa](https://github.com/CitizenScienceCenter/pybossa)**, copies `config/pybossa/settings_local.py`) → one stage each for `pybossa-scheduler`, `pybossa-worker` and `pybossa-server`.

The PyBossa source comes from GitHub at build time, and Docker caches that layer. To pick up new commits on `prod`, rebuild without cache (see [Operations](#operations)).

## Repository layout

```
compose.yml            base stack (all services)
compose.override.yml   dev: .env.dev, joins external DB network, names web network
compose.deploy.yml     deploy: .env.deploy, publishes webserver on :80
docker/pybossa/        Dockerfile, requirements.txt, entrypoint.sh (DB init)
docker/redis/          Dockerfile for replica + sentinel
config/                runtime configuration, see config/README.md
uploads/               user uploads (avatars, project images), bind-mounted, gitignored
pybossa-prod/          submodule CitizenScienceCenter/pybossa@prod (reference only, not used by the build)
```

## Configuration

All configuration lives in [`config/`](config/README.md). Secrets and host-specific values go in `config/env/.env.*`. These files are gitignored, so create them first: see [`config/env/README.md`](config/env/README.md).

## Run locally (dev)

Prerequisites: [csz-pybossa-database](https://github.com/CitizenScienceCenter/pybossa-postgresql) is running. It creates the Docker network `pybossa-postgres-network`, which this stack joins as an external network.

```shell
docker compose up -d --build        # compose.yml + compose.override.yml
docker compose logs -f pybossa-worker   # first start: watch the schema initialisation
```

`webserver` publishes no port in dev. It joins `pybossa-web-network`, where the dev proxy reaches it as `webserver`. To see the whole platform, start csz-lab-orchestra and csz-internal-proxy, then open `http://localhost.localdomain/pybossa`. You may need `127.0.0.1 localhost.localdomain` in `/etc/hosts`.

This dev stack runs the same uWSGI image as production, without hot reload. To work on PyBossa's code itself, use the dev environment in the [pybossa fork](https://github.com/CitizenScienceCenter/pybossa) (branch `docker`).

## Deploy

Target: the `*-backend.csz.internal` VM. `.env.deploy` points `POSTGRES_HOST` to the DB VM, e.g. `prod-db-primary.csz.internal`.

1. **OpenStack only:** set the Docker MTU to the tenant network's MTU in `/etc/docker/daemon.json`, then restart Docker. Without this, containers lose connectivity ([details](https://platform9.com/kb/openstack/no-connectivity-to-docker-containers-within-instance)).
   ```json
   { "mtu": 1450 }
   ```
2. Create `config/env/.env.secrets`, `.env.mail` and `.env.deploy` ([reference](config/env/README.md)).
3. Start the stack:
   ```shell
   docker compose -f compose.yml -f compose.deploy.yml up -d --build
   ```
   `webserver` is then published on port 80. The proxy reaches it as `HOST_BACKEND`.

## Operations

| Task | Command / note |
|---|---|
| Logs | `docker compose logs -f <service>` |
| Deploy new PyBossa code (`prod` branch) | `docker compose -f compose.yml -f compose.deploy.yml build --no-cache pybossa-server pybossa-worker pybossa-scheduler && docker compose -f compose.yml -f compose.deploy.yml up -d` |
| First DB setup | Automatic: `docker/pybossa/entrypoint.sh` runs `cli.py db_create` if the `public` schema has no tables |
| Schema migrations | Manual: `docker compose exec pybossa-worker alembic upgrade head` (the entrypoint renders `alembic.ini` from the template) |
| Backups | `uploads/` holds user files and is not in the DB backup. Back it up separately. DB backups: see csz-pybossa-database |

## Known issues

- The `pybossa-prod` submodule is not used: the Dockerfile clones from GitHub (the `COPY pybossa-prod` line is commented out). Builds therefore need `--no-cache` to pick up new commits.
- `pybossa/` (untracked) is a leftover of an earlier submodule (its `.git` points to the missing `.git/modules/pybossa`). It is not used and can be deleted.
- `alembic upgrade head` is commented out in `entrypoint.sh`, so schema migrations are not applied automatically.
- `redis-master` (6379) and `redis-sentinel` (26379) are published on all host interfaces without authentication. Restrict them with a firewall or remove `ports:`.
- The maintenance switch in the nginx template checks `/app/pybossa/pybossa/503.html`. That path is not mounted in the `webserver` container, so the switch has no effect.
- `settings_local.py` builds `PLATFORM_URL`/`LAB_URL` with `https://`, so generated links (e.g. in e-mails) are https even in http-only local dev.
