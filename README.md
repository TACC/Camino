# Camino

Dependencies:
- [Docker](https://docs.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Docker Hub](https://hub.docker.com/orgs/taccwma/repositories)
- [GNU Make](https://www.gnu.org/software/make/)

### Camino directs and tracks container-based deployments across various environments

A compose file exists for each environment to orchestrate deployments. Each application/service in a compose file can be locked to a specific tag. An image digest can be used to guarantee the correct/expected image is always referenced.

Setup:
Clone the Camino repo to the path `/opt/portal`

At the root of the cloned project create the env file `.env` and add the environment variables
that indicate which docker-compose files should be used. With the env file set, Make will 
load the environment variables and pass them to the compose file.

The .env file can be used to [populate values in the compose file](https://docs.docker.com/compose/environment-variables/)
and in conjunction with the Makefile helps create custom service sets.

### Quick-Start Example

1. Clone this repo
2. Create a `.env` file and populate with:
```
BASE_COMPOSE_FILE=docker-compose.nginx.yml
COMPOSE_FILE=
CAMINO_HOME=${PWD}
```
3. Run `make up`
4. Navigate to `localhost`

Services can be customized without modifying base
compose files by creating overrides files in `conf/camino/`

##### To override the version of nginx image used in the previous example

1. Create file `docker-compose.nginx.overrides.yml` In `conf/camino` and paste in:
```
services:
  nginx:
    image: nginx:stable
```
2. In the .env file add entry, `COMPOSE_FILE=docker-compose.nginx.overrides.yml`
3. run make up
4. Note that the nginx image with tag `stable` is being pulled down
5. Navigating to `localhost` now displays the default page for the new image

To facilitate continuous integration without updating the Camino repo, 
a service in a compose file can be tagged with `:latest`. New images built and published with the tag `:latest` can then be deployed without requiring updates to Camino.


Deploying with Jenkins:

1. Build and publish the image [Build/Publish Core Portal](https://jenkins01.tacc.utexas.edu/view/Frontera%20Web/job/Frontera_Portal/) [Build/Publish CMS](https://jenkins01.tacc.utexas.edu/view/Frontera%20Web/job/Frontera_CMS/)
2. If required, update the service's image reference in the appropriate compose file as described above
3. Go to [Frontera_Deployments](https://jenkins01.tacc.utexas.edu/view/Frontera%20Web/job/Frontera_Deploy/) in Jenkins and start a build, selecting environment and component/service

A Makefile is included to facilitate manual deployment.

Steps for manually deploying service:

1. Update the Camino compose file with image reference as needed
2. Switch to user portal with `sudo su - portal` 
3. Navigate to the Camino repo `cd /opt/portal/camino/`
4. Run the appropriate `make` command 
    *cms: `make deploy-cms`
    *core portal: `make deploy-core`
    *user guide: `make deploy-docs`
    *all services: : `make deploy-all`


### Configuration reference

Set these in `.env` (see `conf/camino/sample.env`):

| Variable | Purpose |
|---|---|
| `BASE_COMPOSE_FILE` | Base compose file in `conf/compose/` (used by SAD CMS deployments) |
| `COMPOSE_FILE` | Override file(s) in `conf/camino/` |
| `POST_DEPLOY_SCRIPT` | Script (path relative to `conf/camino/`) run after `make deploy-service` / `deploy-all`; receives the service name; see `conf/scripts/post-deploy.sh` |
| `NGINX_SERVER_NAME` | Host name nginx serves and redirects to |
| `NGINX_STATUS_BIND` | Host interface for the nginx status port 8081 (default `127.0.0.1`) |
| `ZABBIX_SERVER_IP` | Extra address allowed to read the nginx status page (default `127.0.0.1`) |

Compose files no longer carry the obsolete `version:` key; Docker Compose v2 is required.

### Validating configuration

`conf/scripts/validate.sh` (run by `.github/workflows/validate.yml` on pull requests and pushes to `main`) checks that
every compose file renders with `docker compose config`, that the uwsgi ini files have no trailing `#` pseudo-comments
(use `;` on its own line), and that the nginx templates pass `nginx -t` in the `nginx:stable` image. Run it locally
with Docker available: `conf/scripts/validate.sh`.

### nginx

- HTTP redirects to HTTPS, and requests for other host names get a `301` to `NGINX_SERVER_NAME`.
- `server_tokens` is off and TLS session tickets are disabled (`conf/nginx/nginx.conf`).
- `client_max_body_size` is set at the top of each template. File uploads now go straight from the browser to Tapis,
  so this can be lowered if nothing else posts large bodies through nginx.

#### Monitoring nginx with Zabbix

nginx serves `stub_status` at `http://<host>:8081/basic_status`, restricted by `allow`/`deny`
(`conf/nginx/templates/status.server.conf.template`). It allows `127.0.0.1`, Docker bridge networks (`172.16.0.0/12`,
so an agent on the VM can read it through the published loopback port) and `ZABBIX_SERVER_IP`.

- `NGINX_STATUS_BIND`: host interface for port 8081. Default `127.0.0.1`. Use `0.0.0.0` only for an external Zabbix
  server, and then firewall 8081 to its IP using the `DOCKER-USER` chain (Docker bypasses UFW).

Preferred setup is Zabbix agent 2 on the VM with the *Nginx by Zabbix agent* template and the macros
`{$NGINX.STUB_STATUS.HOST}=127.0.0.1`, `{$NGINX.STUB_STATUS.PORT}=8081`, `{$NGINX.STUB_STATUS.PATH}=basic_status`
(or *Nginx by HTTP* if the Zabbix server polls directly). Verify with `curl http://127.0.0.1:8081/basic_status`.

### uWSGI

Settings are in `conf/uwsgi/uwsgi_core.ini` (portal) and `conf/uwsgi/uwsgi_cms.ini` (CMS); they stay separate because
the apps, ports and concurrency models differ. Both are sized for 4 vCPU / 8 GB hosts and are starting points to tune under load.

| | core | CMS |
|---|---|---|
| Concurrency | 4 processes x 100 gevent | 4 processes x 20 threads |
| Socket / stats port | `:6000` / `:1717` | `:8000` / `:1718` |
| Worker limits | `harakiri = 60`, `max-requests = 2000`, `reload-on-rss = 512` | same |

Shared settings: `listen = 1024` (needs `net.core.somaxconn >= 1024`; check with
`docker run --rm alpine sysctl net.core.somaxconn`), `die-on-term`, `need-app` and `strict`.

Logging: per-request logs are off (nginx already logs every request). 4xx and 5xx responses and requests slower than
1000 ms (`log-slow`) are still logged, along with worker events (harakiri, respawns, reloads).

#### Monitoring uWSGI with Zabbix

Each ini enables the stats server (`stats-http`). The compose files publish it to the VM's loopback only
(`127.0.0.1:1717` for core, `127.0.0.1:1718` for the CMS; `workers` resets the inherited port). Copy
`conf/uwsgi/sample.zabbix_agent2.uwsgi.conf` to `/etc/zabbix/zabbix_agent2.d/` on the VM (needs `curl` and `jq`) for
UserParameters covering listen queue, busy workers, requests, exceptions, harakiri kills, respawns and worker RSS.
Test with `curl -s http://127.0.0.1:1717 | jq .listen_queue`.

### PgBouncer (optional)

PgBouncer runs on the database VM next to PostgreSQL, not from Camino. `conf/pgbouncer/sample.pgbouncer.ini` and
`sample.userlist.txt` are reference configs for `/etc/pgbouncer/` on that VM (SCRAM verifiers from `pg_authid`, pool
sizes for an 8 vCPU / 16 GB Postgres host). Keep (databases x `default_pool_size`) below Postgres `max_connections`,
and set `LimitNOFILE` high enough for `max_client_conn`.

To use it, point the portal/CMS database `HOST` at the VM and `PORT` at `6432`. With transaction pooling set
`DISABLE_SERVER_SIDE_CURSORS = True` and keep `CONN_MAX_AGE` at 0 (the CMS sample does; the portal's `DATABASES` lives in
the Core-Portal repo and must do the same). Then restart `core`, `workers`, `websockets` and `cms`, and open TCP 6432
from the portal hosts on the VM firewall.

#### Migrations

Transaction pooling does not support session state, so `make migrate service=<service>` and the core migration in
`conf/scripts/post-deploy.sh` run `manage.py migrate` with `DJANGO_DB_PORT=5432`, bypassing PgBouncer. This only works if
the settings read that variable (for example `os.environ.get("DJANGO_DB_PORT", ...)`), and port 5432 must be reachable
from the portal host. The CMS migration in `post-deploy.sh` does not set the variable and runs over the normal
connection; the CMS secrets sample hardcodes its port, so `make migrate service=cms` has the same limitation until the
CMS settings read `DJANGO_DB_PORT`.

#### Monitoring PgBouncer with Zabbix

`conf/pgbouncer/sample.zabbix_agent2.pgbouncer.conf` has `UserParameter`s for the DB VM's Zabbix agent 2 that read
`SHOW POOLS/STATS/LISTS` through a read-only `stats_users` account (needs `psql` and a `.pgpass` for the zabbix user).
The file lists the items and suggested triggers (queued clients, max wait, client connections vs `max_client_conn`).

### RabbitMQ

The container sets `hostname: portal_rabbitmq` so the node name matches the mounted data directory and data survives
container recreation. Change the default credentials in `conf/rabbitmq/rabbitmq.env` (the sample uses `CHANGE_ME`).

_por necesidad o aventura, todo descubrimiento nace con el inicio de un viaje sin fin, el camino hacia la frontera_
