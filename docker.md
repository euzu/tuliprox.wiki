## Dockerize

The relaese docker image can be found under `ghcr.io/euzu/m3u-filter:latest`

If you want to build your own docker image you can use this files:

Dockerfile
```dockerfile
FROM gcr.io/distroless/base-debian12 as build


FROM scratch
WORKDIR /

COPY --from=build /usr/share/zoneinfo /usr/share/zoneinfo
COPY --from=build /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/

COPY ./m3u-filter /
COPY ./web /web

CMD ["./m3u-filter", "-s", "-p", "/config"]
```
Image
```sh
> docker build -t m3u-filter .
```
docker-compose.yml
```dockerfile
version: '3'
services:
  m3u-filter:
    container_name: m3u-filter
    # image: ghcr.io/euzu/m3u-filter:latest
    image: m3u-filter:latest
    working_dir: /
    volumes:
      - ./data:/data
      - ./config:/config
      - ./backup:/backup
      - ./downloads:/downloads
    ports:
      - "8901:8901"
    environment:
      - TZ=Europe/Paris
    restart: unless-stopped
```

The image should be around 24MB.
```sh
m3u-filter$ docker images
REPOSITORY                             TAG       IMAGE ID       CREATED        SIZE
m3u-filter                             latest    c59e1edb9e56   1 day ago     23.4MB
```
