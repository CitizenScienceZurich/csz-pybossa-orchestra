# config/env/

Environment files for the PyBossa services. Everything in this folder except this README and `.gitignore` is ignored by git. Create the files below by hand on each host.

| File | Loaded in | Content |
|---|---|---|
| `.env.secrets` | always ([`compose.yml`](../../compose.yml)) | Flask/crypto secrets, importer API keys |
| `.env.mail` | always | SMTP settings and notification addresses |
| `.env.dev` | dev ([`compose.override.yml`](../../compose.override.yml)) | DB connection and host name for local dev |
| `.env.deploy` | deploy ([`compose.deploy.yml`](../../compose.deploy.yml)) | DB connection and host name for servers |

Every variable listed here is read by [`settings_local.py`](../pybossa/settings_local.py) and is **required**. Variables marked *(unused)* are kept for completeness.

### .env.secrets
Generate a different random 32-character string for each key, e.g. with `openssl rand -hex 16`.
```
FLASK_SESSIONS_SECRET=<32-char-str>
FLASK_SESSIONS_SECRET_KEY=<32-char-str>
CRYPTOPAN_KEY=<32-char-str>
ITSDANGEROUSKEY=<32-char-str>
FLICKR_API_KEY=<flickr-api-key>
FLICKR_SHARED_SECRET=<flickr-shared-secret>
DROPBOX_APP_KEY=<dropbox-app-key>
TWITTER_CONSUMER_KEY=<twitter-consumer-key>
TWITTER_CONSUMER_SECRET=<twitter-consumer-secret>
```
The importer keys (Flickr, Dropbox, Twitter) can be dummy values if those task importers are not used. They must still be set.

### .env.mail
```
MAIL_PW=<mail-pw>
MAIL_SERVER=asmtp.mailstation.ch
MAIL_USERNAME=no-reply@citizenscience.ch
MAIL_PORT=465                      # SSL; MAIL_USE_SSL=True in settings_local.py
MAIL_DEFAULT_SENDER='CSZ Project Builder<no-reply@citizenscience.ch>'
INFO_EMAIL=info@citizenscience.ch  # receives project-publish approval requests
```

### .env.dev
DB running in the local `postgres` container (csz-pybossa-database), reached over `pybossa-postgres-network`.
```
POSTGRES_PASSWORD=<pybossa-db-user-pw>   # = config/secrets/pybossa_pw.txt of csz-pybossa-database
POSTGRES_HOST=postgres
POSTGRES_URL=postgresql://pybossa:${POSTGRES_PASSWORD}@${POSTGRES_HOST}/pybossa

HOST_NAME=localhost.localdomain          # public host name; becomes SERVER_NAME and nginx server_name
ADMIN_EMAIL=dev@citizenscience.ch        # Flask ADMINS + approval recipients
```

### .env.deploy
Same keys as `.env.dev`. The DB runs on another VM, resolved through csz-internal-dns.
```
POSTGRES_PASSWORD=<pybossa-db-user-pw>
POSTGRES_HOST=prod-db-primary.csz.internal   # testing: testing-db-primary.csz.internal
POSTGRES_URL=postgresql://pybossa:${POSTGRES_PASSWORD}@${POSTGRES_HOST}/pybossa

HOST_NAME=lab.citizenscience.ch
ADMIN_EMAIL=dev@citizenscience.ch
```
`POSTGRES_PASSWORD` is the password of the DB user `pybossa`, not of the `postgres` superuser.
