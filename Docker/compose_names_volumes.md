# Docker Compose: names and volumes

A different example to make two easily-confused Compose concepts concrete.
The stack below is a tiny web app (`nginx`) sitting in front of a cache (`redis`).

```yaml
services:

  # -------- Service 1 --------
  cache:                        # <-- service name
    image: redis:7-alpine
    container_name: demo-cache  # <-- container name
    volumes:
      # A NAMED volume (no "./" in front), NOT a folder on your PC.
      - redis_data:/data
    networks: [demo]

  # -------- Service 2 --------
  web:                          # <-- service name
    image: nginx:1.27-alpine
    container_name: demo-web    # <-- container name
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      # A BIND mount ("./" in front), an EXISTING folder of this repo.
      - ./html:/usr/share/nginx/html:ro
    networks: [demo]

volumes:
  redis_data:

networks:
  demo:
```


# 1. Service names vs container names

Each block under `services:` has two different names, and they are used by different commands.

* The service name is the key in the YAML: here `cache` and `web`.
* The container name is whatever you set in `container_name:`: here `demo-cache` and `demo-web`.

The rule that trips people up:

- `docker <cmd>` takes the **container name.**
- `docker compose <cmd>` takes the **service name.**

So these two lines do the same thing, but each needs its own name:

```bash
docker logs -f demo-web          # container name
docker compose logs -f web       # service name
```

Mixing them up gives a "No such container" error.
If you run `docker logs -f web` against this stack, it fails, because `web` is a service name and `docker` has never heard of it.
That is also why, before you set `container_name:`, `docker logs -f web` fails while `docker compose logs -f web` works.

One more role for the service name, which is easy to miss:
**The service name is also the hostname that containers use to reach each other on the shared network.**
So the web container reaches the cache at `redis://cache:6379`, using the service name `cache`, not the container name `demo-cache`.
If you omit `container_name:` entirely, Compose makes one for you in the form `<project>-<service>-<index>`, for example `demo-cache-1`.
The project name is usually the folder the `docker-compose.yml` lives in.


# 2. Named volumes vs bind mounts

Both appear under a service's `volumes:` list, but they behave very differently.
You tell them apart by the left side of the colon.

## Named volume

**No `./` in front, and the name is also declared in the top-level `volumes:` block.**
In the example that is `redis_data:/data`.
Docker creates it on the first `up` and stores it inside Docker's own storage, which on Windows lives inside the Docker Desktop WSL2 VM.
So no folder for it appears in your repository.
Inspect it with:

```bash
docker volume ls                           # shows demo_redis_data
docker volume inspect demo_redis_data
```

Note the `demo_` prefix: Compose prepends the project name to the volume name, so the YAML key `redis_data` becomes `demo_redis_data` on disk.
A named volume survives `docker compose down` and container re-creation.
It is deleted only by `docker compose down -v` or an explicit `docker volume rm`, both of which wipe the data, so treat them with care.

## Bind mount

**A path with `./` or an absolute path in front, pointing at a real folder on your machine.**
In the example that is `./html:/usr/share/nginx/html:ro`.
The folder is shown live inside the container, so edits on the host appear immediately in the container.
The `:ro` suffix stands for "read-only" and means the container can read the folder but not write to it.
A bind mount is visible in your filesystem as an ordinary folder, unlike a named volume.

One sharp edge worth remembering: a bind mount always wins over whatever was already at the target path inside the image.
If `./html` is empty, it shadows the image's default web root, and nginx returns 403 because there is no `index.html` to serve.
Put at least an index file in the host folder before you rely on it.


# Quick reference

| Thing            | Used by                  | In the example           |
|------------------|--------------------------|--------------------------|
| Service name     | `docker compose <cmd>`   | `cache`, `web`           |
| Container name   | `docker <cmd>`           | `demo-cache`, `demo-web` |
| Network hostname | other containers         | `cache`, `web`           |
| Named volume     | Docker-managed storage   | `redis_data`             |
| Bind mount       | a folder in your repo    | `./html`                 |
