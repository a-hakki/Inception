# Inception

A Docker-based system administration project developed as part of the 42 curriculum at 1337. It explores building and orchestrating a small web infrastructure from separate container images, with a focus on service isolation, persistent storage and network communication.

## Architecture

```mermaid
flowchart LR
    U[Browser] -->|HTTPS :443| N[NGINX]
    N -->|FastCGI :9000| W[WordPress / PHP-FPM]
    W -->|SQL| M[(MariaDB)]
    N --- WP[(WordPress files)]
    W --- WP
    M --- DB[(Database storage)]
```

| Service | Responsibility |
| --- | --- |
| NGINX | HTTPS entry point and FastCGI forwarding |
| WordPress / PHP-FPM | Web application, installation and PHP execution |
| MariaDB | Relational database and initialization |
| Docker Compose | Service orchestration, networking and persistent storage |

The services communicate on a dedicated Docker bridge network. WordPress files are shared with NGINX through a volume, while MariaDB uses a separate persistent data volume. The NGINX Dockerfile generates a self-signed certificate for local development.

## Repository structure

```text
Inception/
├── docker-compose.yml
├── Makefile
└── requirements/
    ├── mariadb/
    ├── nginx/
    └── wordpress/
```

Each service has its own Dockerfile and configuration. MariaDB and WordPress also include initialization scripts.

## Local development

Prerequisites: Docker Engine, Docker Compose v2, and access to a Linux development environment.

Before building, configure the environment for your own machine:

- Create a private local `.env` with database configuration (`MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD`), `DOMAIN_NAME`, and WordPress administrator/user settings. Use fresh development-only values; never commit credentials.
- Adapt the host data directory paths in the Compose file and create those directories.
- Review the NGINX domain and self-signed certificate configuration for your local hostname.
- The current Makefile references a different Compose location from the root-level `docker-compose.yml`; use the root Compose file directly after resolving the configuration.

From the repository root:

```sh
docker compose config --quiet
docker compose up -d --build
docker compose ps
docker compose logs
```

Visit your configured HTTPS hostname once the services are healthy. A locally generated self-signed certificate may trigger a trust warning; use a properly trusted certificate for production.

```sh
docker compose down
```

This stops and removes the containers without requesting volume removal. The current setup is an educational deployment and may require environment-specific adjustments; it is not a production-ready configuration.

**Key concepts:** Docker image creation, Compose orchestration, container networking, FastCGI, HTTPS, database initialization and persistent volumes.
