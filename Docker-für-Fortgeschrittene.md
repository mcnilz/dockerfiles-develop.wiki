# Docker für Fortgeschrittene und Compose (docker-compose)

Mehrere Container und/oder komplexere Setups sollten mit einem Orchestrator verwaltet werden. Für die lokale Entwicklung
oder single Host Setups ist Compose ideal und wird häufig eingesetzt.

In Kombination mit Docker Swarm kann es auch für Multi Host Setups eingesetzt werden, hier ist aber Kubernetes/Helm
verbreiteter.

## Installation

Compose ist heutzutage schon mit docker selbst installiert oder kann als Plugin über den Paketmanager (Linux)
nachinstalliert werden.

Prüfen mit

```bash
docker compose version
```

Es sollte eine Version 2 sein. Man sollte auf keinen Fall mehr mit der alten Python basierten Version 1 arbeiten.

Hinweis vorweg: In den letzten Jahren hat Compose weiterentwickelt. In diesem Dokument verwende ich die aktuellen
Kommandos und Syntax. Es ist eine Vielzahl an neuen Commands und Features hinzugekommen, auf die ich hier nicht
eingehen kann. Die offizielle [Dokumentation](https://docs.docker.com/reference/cli/docker/compose/) ist sehr gut und
sollte bei speziellen Fragen konsultiert werden.

## Beispiel compose.yaml

aus

```bash
docker run --detach --volume "demo-mysql-data:/var/lib/mysql" \
    --publish "127.0.0.1:13306:3306" \
    --name demo-mysql docker.io/library/mysql:8.0 \
    mysqld --default-authentication-plugin=mysql_native_password
```

wird

```yaml
# compose.yaml
services:
  mysql:
    image: docker.io/library/mysql:8.0
    volumes:
      - mysql-data:/var/lib/mysql
    command:
      - "mysqld"
      - "--default-authentication-plugin=mysql_native_password"
    environment:
      - "MYSQL_ROOT_PASSWORD=root"
    ports:
      - "127.0.0.1:3306:3306"

volumes:
  mysql-data:
    name: demo-mysql
```

Hinweise:

- Man sieht ab und zu noch compose.yaml mit `version: x.x` am Anfang. Dies ist veraltet!
- Dateiname ist `compose.yaml`. `docker-compose.yml` ist veraltet!

```bash
docker compose up -d
```

(Aufräumen mit `docker compose down --volumes`)

## Die wichtigsten Kommandos

| Befehl                     | Beschreibung                                                                                    
|----------------------------|-------------------------------------------------------------------------------------------------
| `docker compose up`        | alle Services (Stack) starten und logs ausgeben. Achtung Ctrl-C beendet alle Container          
| `docker compose up -d`     | alle Services (Stack) als Daemon (-d) starten                                                   
| `docker compose ps`        | Status aller Services                                                                           
| `docker compose start ...` | Container starten                                                                               
| `docker compose stop ...`  | Container stoppen                                                                               
| `docker compose rm ...`    | Container entfernen                                                                             
| `docker compose down`      | Stack stoppen und entfernen                                                                     
| `docker compose run ...`   | einzelnen Service ausführen                                                                     
| `docker compose exec ...`  | einen Prozess innerhalb eines Services ausführen<br />z.B.  `docker compose exec mysql bash -l` 

## docker run und docker-compose Entsprechungen

| docker run           | docker compose |                                       |
|----------------------|----------------|---------------------------------------|
| `--name`             | `services:`    | Container bekommen Namen der Services |
| `--volume`           | `volumes:`     |
| `--publish`          | `ports:`       |
| `--environment`      | `environment:` |
| `IMAGE`              | `image:`       |
| `[COMMAND] [ARG...]` | `command:`     |
| `--entrypoint`       | `entrypoint:`  |
| `--network`          | `networks:`    |
| `--restart`          | `restart:`     |
| `--label`            | `labels:`      |

## Mehrere Services

```yaml
services:
  mysql:
    image: docker.io/library/mysql:8.0
    volumes:
      - ./mysql-data:/var/lib/mysql
    command:
      - "mysqld"
      - "--default-authentication-plugin=mysql_native_password"
    environment:
      - "MYSQL_ROOT_PASSWORD=root"
      - "MYSQL_USER=wordpress"
      - "MYSQL_PASSWORD=wordpress"
      - "MYSQL_DATABASE=wordpress"
    ports:
      - "127.0.0.1:3406:3306"

  wordpress:
    image: docker.io/library/wordpress
    volumes:
      - "./html:/var/www/html"
    environment:
      - "WORDPRESS_DB_HOST=mysql"
      - "WORDPRESS_DB_USER=wordpress"
      - "WORDPRESS_DB_PASSWORD=wordpress"
      - "WORDPRESS_DB_NAME=wordpress"
    ports:
      - "127.0.0.1:18080:80"
```

- MySQL Service
    - data volume jetzt mit relativem Path
    - leere default DB und user über Umgebungsvariablen
- Wordpress Service:
    - offizielles Image von [hub.docker.com](https://hub.docker.com/_/wordpress)
    - Datenbank Einstellungen über Umgebungsvariablen
    - Volume mit Webroot

## Container nicht als root laufen lassen

- Schon beim Build des Images festlegen
  ```Dockerfile
  USER 1000:1000
  ``
- Beim Start mit `docker run`
  ```bash
  docker run --user 1000:1000 ...
  ```
- compose.yaml
  ```yaml
  user: "1000:1000"
  ```

Man kann auch den Namen des Users angeben, dann muss der User aber schon im Image unter `/etc/passwd` existieren.

### Container mit gleichem User wie lokal laufen lassen (Linux)

```bash
docker run --user $(id -u):$(id -g) \
  --volume /etc/passwd:/etc/passwd:ro \
  --volume /etc/group:/etc/group:ro \
  --volume "$HOME:$HOME" -w "$(pwd)" --rm -ti debian bash -l
```

```yaml
# compose.yaml
volumes:
  - /etc/passwd:/etc/passwd:ro
  - /etc/group:/etc/group:ro
user: "1000:1000"
```

## `.env` file

Mit `.env` Dateien können variable Stellen in der `compose.yaml` konfigurierbar gemacht werden:

```yaml
services:
  mysql:
    image: ${MYSQL_IMAGE:-docker.io/library/mysql:8.0}
    volumes:
      - ./mysql-data:/var/lib/mysql
    command:
      - "mysqld"
      - "--default-authentication-plugin=mysql_native_password"
    environment:
      - "MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD:?Bitte MYSQL_ROOT_PASSWORD setzen}"
      - "MYSQL_USER=${MYSQL_USER:-wordpress}"
      - "MYSQL_PASSWORD=${MYSQL_PASSWORD:?Bitte MYSQL_PASSWORD setzen}"
      - "MYSQL_DATABASE=${MYSQL_DATABASE:-wordpress}"
    ports:
      - "127.0.0.1:3406:3306"

  wordpress:
    image: docker.io/library/wordpress
    volumes:
      - "./html:/var/www/html"
      - /etc/passwd:/etc/passwd:ro
      - /etc/group:/etc/group:ro
    environment:
      - "WORDPRESS_DB_HOST=mysql"
      - "WORDPRESS_DB_USER=${MYSQL_USER:-wordpress}"
      - "WORDPRESS_DB_PASSWORD=${MYSQL_PASSWORD:?Bitte MYSQL_PASSWORD setzen}"
      - "WORDPRESS_DB_NAME=${MYSQL_DATABASE:-wordpress}"
    ports:
      - "127.0.0.1:18080:80"
    user: "${USER_UID:?Bitte echo USER_UID=$(id -u) >> .env ausführen}:${USER_GID:?Bitte echo USER_GID=$(id -g) >> .env ausführen}"
    sysctls:
      - net.ipv4.ip_unprivileged_port_start=0
```

```
# .env
MYSQL_ROOT_PASSWORD=root
MYSQL_PASSWORD=wordpress
USER_UID=1000
USER_GID=1000
```

### [Substitutionsregeln](https://docs.docker.com/compose/compose-file/#variable-substitution)

- `${VARIABLE:-default}` default, wenn nicht gesetzt oder leer
- `${VARIABLE-default}` default, wenn nicht gesetzt
- `${VARIABLE:?err}` Fehler, wenn nicht gesetzt oder leer
- `${VARIABLE?err}` Fehler, wenn nicht gesetzt

## [Netzwerke](https://docs.docker.com/compose/networking/)

```bash
docker network ls
```

```bash
docker compose down
```

```yaml
# compose.mysql.yaml
services:
  mysql:
    image: ${MYSQL_IMAGE:-docker.io/library/mysql:8.0}
    volumes:
      - ./mysql-data:/var/lib/mysql
    command:
      - "mysqld"
      - "--default-authentication-plugin=mysql_native_password"
    environment:
      - "MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD:?Bitte MYSQL_ROOT_PASSWORD setzen}"
      - "MYSQL_USER=${MYSQL_USER:-wordpress}"
      - "MYSQL_PASSWORD=${MYSQL_PASSWORD:?Bitte MYSQL_PASSWORD setzen}"
      - "MYSQL_DATABASE=${MYSQL_DATABASE:-wordpress}"
    ports:
      - "127.0.0.1:3406:3306"
```

```bash
docker compose -f compose.mysql.yaml -p mysql up -d
docker network ls
```

```yaml
# compose.yaml
networks:
  mysql:
    name: mysql_default
    external: true

services:
  wordpress:
    image: docker.io/library/wordpress
    networks:
      - mysql
      - default
    volumes:
      - "./html:/var/www/html"
      - /etc/passwd:/etc/passwd:ro
      - /etc/group:/etc/group:ro
    environment:
      - "WORDPRESS_DB_HOST=mysql"
      - "WORDPRESS_DB_USER=${MYSQL_USER:-wordpress}"
      - "WORDPRESS_DB_PASSWORD=${MYSQL_PASSWORD:?Bitte MYSQL_PASSWORD setzen}"
      - "WORDPRESS_DB_NAME=${MYSQL_DATABASE:-wordpress}"
    ports:
      - "127.0.0.1:18080:80"
    user: "${USER_UID:?Bitte echo USER_UID=$(id -u) >> .env ausführen}:${USER_GID:?Bitte echo USER_GID=$(id -g) >> .env ausführen}"
    sysctls:
      - net.ipv4.ip_unprivileged_port_start=0
```

```bash
docker compose up -d
docker network ls
```

## "webvariants" dev stack

- https://hub.docker.com/r/webvariants/php (abandonware - nicht mehr gepflegt)

  Universelles Basis Image für PHP. Muss mit Umgebungsvariablen konfiguriert werden.

  ```yml
    networks:
    mysql:
      external:
        name: mysql_default

  services:
    wordpress:
      image: webvariants/php:7.3
      networks:
        - mysql
        - default
      volumes:
        - "./html:/app"
        - /etc/passwd:/etc/passwd:ro
        - /etc/group:/etc/group:ro
      environment:
        - "PHP_IMAGE_VERSION=2"
      ports:
        - "127.0.0.1:18080:80"
      user: "${USER_UID:?Bitte echo USER_UID=$(id -u) >> .env ausführen}:${USER_GID:?Bitte echo USER_GID=$(id -g) >> .env ausführen}"
      sysctls:
      - net.ipv4.ip_unprivileged_port_start=0
  ```

- https://github.com/mcnilz/dockerfiles-develop

  vollständiger Basis Stack mit

    - mysql 5.7 und 8.0
    - nginx load balancer (automatische Konfiguration)
    - maildev
    - phpmyadmin
    - portainer
    - xhgui
    - mkcert