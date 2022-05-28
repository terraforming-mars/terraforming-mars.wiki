# Terraforming-mars Docker Installations

## Pre-built images

- [ltdstudio/terraforming-mars](https://hub.docker.com/r/ltdstudio/terraforming-mars) - as of the time of writing (Jan 2022) an older more stable release, but does not have the latest features and fixes
- [andrewsav/terraforming-mars](https://hub.docker.com/r/andrewsav/terraforming-mars) - bleeding edge image, that is, as of the time of writing is re-built from master several times a day. All new bugs included.

_Please note, that like the project itself the images are maintained by volounteers, which keeps happening while they remain interested. Because of this, the images can disappear or stop being updated without warning._

When you run the image with `docker run -p 8080:8080 -d <image-name>`. It will start the game server listening on the Host port of `8080`. 

## Build a docker image from source and run it

Be sure to navigate to the directory you cloned terraforming-mars to from GitHub.

On Linux:

```bash
docker build . -t terraforming-mars
docker run -d \
--name terraforming-mars \
-p 8080:8080 \
-v tm-db:/usr/src/app/db \
terraforming-mars
```

On Windows:

```pwsh
docker build . -t terraforming-mars
docker run -d `
--name terraforming-mars `
-p 8080:8080 `
-v tm-db:/usr/src/app/db `
terraforming-mars
```

This will start the game server listening on the default port of `8080`. If you then point a web browser to <http://localhost:8080> you will be on the game homepage.

## Simple docker-compose service

The file below is the standard compose file in the repository. For a simple installation, simply navigate to the directory you cloned terraforming-mars to from GitHub and you are ready to start the container. 

If you are adding the service to another compose file, be sure the build directory (`build: ./`) point to the directory containing the `Dockerfile` from the GitHub repository.

```yaml
version: "3.7"  
services:
  terraforming-mars:
    container_name: terraforming-mars
    build: ./
    restart: unless-stopped
    ports:
      - "8080:8080"
    security_opt:
      - no-new-privileges:true
    volumes:
      - tm-db:/usr/src/app/db
volumes:
  tm-db:
```

Start the service and run in the background

```bash
docker-compose up -d
```

## docker-compose with Traefik reverse proxy

Traefik labels formatted for Traefik v2. Build directory (`build: ./`) points to the directory containing the `Dockerfile` from the GitHub repository. 

Replace:

* `t2_proxy`: Your external network defined in Traefik docker-compose service
* `traefik` (depends_on) : name of your Traefik service
* `websecure`: name of desired Traefik entry point(s)
* `terraforming-mars.$DOMAINNAME`: desired host name for Traefik to forward to web app

```yaml
services:

######### Define Traefik service here ###########

  terraforming-mars:
    container_name: terraforming-mars
    build: ./
    restart: unless-stopped
    networks:
      - t2_proxy
    security_opt:
      - no-new-privileges:true
    depends_on:
      - "traefik"
    volumes:
      - tm-db:/usr/src/app/db
    labels:
      - "traefik.enable=true"
      - "traefik.docker.network=t2_proxy"
      - "traefik.http.routers.terraforming-mars.entrypoints=websecure"
      - "traefik.http.routers.terraforming-mars.rule=Host(`terraforming-mars.$DOMAINNAME`)"
      - "traefik.http.routers.terraforming-mars.service=terraforming-mars"
      - "traefik.http.routers.terraforming-mars.tls=true"
      # To use certs uncomment below and replace "letsencrypt" with the resolver name you configured on the traefik side
      #- "traefik.http.routers.terraforming-mars.tls.certresolver=letsencrypt"
      #- "traefik.http.routers.terraforming-mars.tls.domains[0].main=terraforming-mars.$DOMAINNAME"
      # If you configured traefik TLS options replace "default" with the options name and uncommend line below
      #- "traefik.http.routers.terraforming-mars.tls.options=default"
      - "traefik.http.services.terraforming-mars.loadbalancer.server.port=8080"
      - "traefik.http.services.terraforming-mars.loadbalancer.server.scheme=http"
volumes:
  tm-db:
```

Start the service and run in the background

```bash
docker-compose up -d
```

## Configuration

For more "production-like" usage consider the following:

- You can customise your instance with [environment variables](https://github.com/terraforming-mars/terraforming-mars/blob/main/.env.sample)
- For the database, you probably should not use sqlite or json files. Read more [here](https://github.com/terraforming-mars/terraforming-mars/wiki/Databases)
- To improve performance, you can run with environment variable `NODE_ENV` set to `production`
- Environment variables have to be defined in the docker-compose file. For example `POSTGRES_HOST=${POSTGRES_HOST}`. This forwards the `.env` variable to docker
