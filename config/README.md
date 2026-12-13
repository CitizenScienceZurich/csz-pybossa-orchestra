# config/

Runtime configuration for the services in [`../compose.yml`](../compose.yml). The files are either bind-mounted (nginx) or copied into images at build time (everything else). After changing a copied file, rebuild the affected image.

| Path | Used by | How | Purpose |
|---|---|---|---|
| [`env/`](env/README.md) | all PyBossa services, webserver | `env_file:` | Secrets, mail, DB URL, host name. **Gitignored.** Create them from the reference. |
| `pybossa/settings_local.py` | server, worker, scheduler | copied into image | PyBossa (Flask) settings. Reads its values from env vars (see below) |
| `uwsgi/pybossa.ini` | `pybossa-server` | copied into image | uWSGI: mounts `run:app` at `/pybossa` and listens on socket `/tmp/pybossa.sock`, which the webserver mounts as `/app/uwsgi/pybossa.sock`. Runs 4 processes × 2 threads |
| `alembic/templates/alembic.ini.template` | `pybossa-worker` | copied, then rendered by `envsubst` in `docker/pybossa/entrypoint.sh` | Alembic DB-migration config, with `sqlalchemy.url = ${POSTGRES_URL}` |
| `nginx/nginx.conf` | `webserver` | bind-mounted | Global nginx settings. Includes `conf.d/*nginx.conf` |
| `nginx/templates/pybossa.nginx.conf.template` | `webserver` | bind-mounted. The nginx image renders `${HOST_NAME}` into `conf.d/` on start | Virtual host: `/pybossa` → uWSGI, `/pybossa/static` → `static-files` volume, legacy `/app` → `/project` redirects, 5 MB upload limit |
| `redis-replica/replica.conf` | `redis-replica` | copied into image | Full redis.conf with `replicaof redis-master 6379` |
| `redis-sentinel/sentinel.conf` | `redis-sentinel` | copied into image | `sentinel monitor mymaster redis-master 6379 2` |

## settings_local.py at a glance

- `SQLALCHEMY_DATABASE_URI` ← `POSTGRES_URL`
- `SERVER_NAME` ← `HOST_NAME`. `PLATFORM_URL = https://$HOST_NAME/pybossa` and `LAB_URL = https://$HOST_NAME` are CSZ additions, used for links to the SPA
- `PUBLISH_APPROVALS_RECIEPIENTS` ← `INFO_EMAIL`, `ADMIN_EMAIL` (CSZ project-approval workflow)
- Redis through the sentinel: `REDIS_SENTINEL = [('redis-sentinel', 26379)]`, `REDIS_MASTER = 'mymaster'`
- Uploads stored locally in `/app/uploads`, which is bind-mounted from `../uploads`
- `ACCOUNT_CONFIRMATION_DISABLED = True`. API rate limit: 600 requests / 5 min
- Mail, Flask secrets, and Flickr/Dropbox/Twitter importer keys come from env vars

Every `env['…']` lookup is mandatory: PyBossa fails to start if a variable is missing. The full list is in [`env/README.md`](env/README.md).

## Notes

- `replica.conf` keeps the redis.conf default `bind 127.0.0.1 -::1`. The sentinel can therefore not reach the replica over the Docker network, so automatic failover will not work. Change it to `bind 0.0.0.0` (plus `protected-mode no` or a password) if failover is needed.
