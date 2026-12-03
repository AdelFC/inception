# inception

School 42 project · Docker · 2026

A small web infrastructure built with Docker Compose: NGINX, WordPress and MariaDB, each in its own container built from a custom image.

![inception architecture](docs/architecture.svg)

## What it does

- Builds three images from Debian instead of pulling ready-made ones, and runs them on a private Docker network.
- Exposes a single entry point: NGINX on port 443, with a self-signed certificate and TLS 1.3 only.
- Keeps the website files and the database in two volumes, so data survives a restart.
- Reads passwords from Docker secrets, never from the images or the repository.

## Run it

Requires Linux, Docker, `docker-compose` and `make`. The setup is written for a 42 virtual machine: volumes are bound to `/home/afodil-c/data` and the site is served at `afodil-c.42.fr`, so change the `LOGIN` variable in the `Makefile` and the paths in `srcs/docker-compose.yml` to run it elsewhere.

    make

The first run asks for the database and WordPress passwords, then builds and starts the containers. `make down` stops them and `make fclean` removes everything.

More detail in [USER_DOC.md](USER_DOC.md) and [DEV_DOC.md](DEV_DOC.md).
