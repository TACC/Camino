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


#### Monitoring nginx with Zabbix

nginx serves `stub_status` at `http://<host>:8081/basic_status`, restricted by `allow`/`deny`
(`conf/nginx/templates/status.server.conf.template`). It allows `127.0.0.1`, Docker bridge networks (`172.16.0.0/12`) and `$ZABBIX_SERVER_IP`.

- `NGINX_STATUS_BIND`: host interface for port 8081. Default `127.0.0.1`. Use `0.0.0.0` only for an external Zabbix
  server, and then open firewall port 8081 to its IP

Preferred setup is Zabbix agent on the VM with the *Nginx by Zabbix agent* template and the macros
`{$NGINX.STUB_STATUS.HOST}=127.0.0.1`, `{$NGINX.STUB_STATUS.PORT}=8081`, `{$NGINX.STUB_STATUS.PATH}=basic_status`
(or *Nginx by HTTP* if the Zabbix server polls directly). Verify with `curl http://127.0.0.1:8081/basic_status`.
