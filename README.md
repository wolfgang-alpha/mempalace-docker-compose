# MemPalace Docker Compose

A docker-compose deployment of [MemPalace](https://github.com/MemPalace/mempalace)
that exposes the palace over a plain REST API, intended for use with
[Dify](https://dify.ai/) agents (or any HTTP client) on a trusted home network.

> **Relationship to upstream.** This deployment consumes a small fork:
> [wolfgang-alpha/mempalace](https://github.com/wolfgang-alpha/mempalace),
> which is a GitHub fork of [MemPalace/mempalace](https://github.com/MemPalace/mempalace)
> (MIT licensed). The fork's `docker-rest` branch adds:
>
> - `mempalace/chroma_client.py` — pluggable Chroma client (local
>   `PersistentClient` or remote `HttpClient`, switched by `CHROMA_HOST`)
> - `mempalace/rest_server.py` — FastAPI app, one endpoint per MemPalace tool
> - Switched all inline Chroma client constructions to use the helper
> - Added `[api]` extra in `pyproject.toml` (fastapi, uvicorn, pydantic)
>
> No PR is being sent upstream; the fork exists as attribution and as the
> source for this deployment.

## Architecture

```
        Dify (any host on your LAN)
                 │  HTTP
                 ▼
       ┌──────────────────────┐         ┌──────────────────────┐
       │  mempalace-api:8000  │ ──HTTP─▶│ chromadb/chroma:0.6.3│
       │  FastAPI + uvicorn   │         │  (vector store)      │
       └──────────────────────┘         └──────────────────────┘
                 │                                  │
                 └──────────┬───────────────────────┘
                            ▼
                     ./mempalace-data/
                       .mempalace/   (config, KG, identity)
                       chroma/       (vector data)
                       sources/      (your mining inputs)
```

No MCP, no nginx, no auth — keep this on a trusted LAN.

The Dockerfile clones the fork at build time (pinned to the `docker-rest`
branch by default), so you don't need to clone the fork yourself.

## Quick start

```bash
git clone https://github.com/wolfgang-alpha/mempalace-docker-compose.git
cd mempalace-docker-compose
docker compose up -d --build

# Sanity check
curl http://localhost:8000/health
# → {"status":"ok","version":"..."}

# Browse the API
open http://localhost:8000/docs           # Swagger UI
curl http://localhost:8000/openapi.json   # OpenAPI spec for Dify
```

## Initialize the palace

The stack is up but the palace is empty — `/status`, `/search`, `/drawers` and
the rest will return *"No palace found"* until you initialize it. Run this
once, after the first `docker compose up`:

```bash
docker compose exec mempalace-api mempalace init /data
docker compose restart mempalace-api

# Verify
curl -s http://localhost:8000/status | jq
```

This creates the palace state under `/data/.mempalace/` inside the container,
which is bind-mounted to `./mempalace-data/.mempalace/` on the host. The
restart clears any cached "no palace" state in the running api process.

## Host layout

Everything is bind-mounted under `./mempalace-data/` so it stays accessible
from the host:

```
./mempalace-data/
  .mempalace/             palace state — config, identity, KG sqlite, wing_config
  chroma/                 vector store data (owned by the chroma container)
  sources/                ← drop your own files here for `mempalace mine`
```

**All imported data must be mounted and always accessible from the host.** Drop
project directories, conversation exports, or any other mining inputs into
`./mempalace-data/sources/` (or a subfolder you create). The container sees the
same paths under `/data/`.

> Files inside `./mempalace-data/` are owned by `root` because the containers
> run as root. Reads work; writes/deletes from the host need `sudo` or
> `docker run --rm -v $PWD/mempalace-data:/d alpine rm ...`. To make
> everything host-user-owned, add `user: "1000:1000"` (your UID:GID) to the
> `mempalace-api` service in `docker-compose.yml`.

## Mining data

`mempalace mine` runs inside the api container against paths under `/data`:

```bash
# Mine a project you've copied to ./mempalace-data/sources/myproject
docker compose exec mempalace-api mempalace mine /data/sources/myproject

# Mine conversation exports
docker compose exec mempalace-api mempalace mine /data/sources/chats --mode convos
```

Vector data lands in the `chroma` container; everything else (KG, config,
identity) lands in `./mempalace-data/.mempalace/`.

## Dify custom tool — full setup

### 1. Make the API reachable from the Dify host

If Dify runs on the same machine as this stack, it can reach the api via
`host.docker.internal` (Docker Desktop) or the docker host's bridge IP
(`172.17.0.1` on Linux by default). If Dify runs on a different machine on the
same LAN, use this host's LAN IP, e.g. `http://192.168.1.42:8000`.

Find this host's LAN IP:

```bash
hostname -I | awk '{print $1}'
```

### 2. Get the OpenAPI spec

```bash
curl http://<this-host>:8000/openapi.json > mempalace-openapi.json
```

Or open `http://<this-host>:8000/openapi.json` in a browser and copy.

### 3. Create the custom tool in Dify

In Dify Studio:

1. **Tools** → **Custom** → **Create Custom Tool**
2. **Schema type:** OpenAPI
3. **Schema:** paste the contents of `mempalace-openapi.json`
4. Dify will parse the spec and list the operations it found.
5. **Authentication method:** None
6. Save

If Dify cannot reach the server, the spec needs an explicit `servers` block.
FastAPI does not emit one (it does not know its external URL), so add one to
the JSON before pasting:

```json
"servers": [
  { "url": "http://192.168.1.42:8000" }
],
```

### 4. Add the tool to your agent

In your agent config:

1. **Tools** → **Add** → **Custom** → pick `MemPalace REST API`
2. Enable the operations the agent needs. Useful starter set:
   - `search_search_post` — semantic recall
   - `add_drawer_drawers_post` — file new content
   - `list_wings_wings_get`, `list_rooms_rooms_get` — discovery
   - `kg_query_kg_query_get` — knowledge graph lookup
   - `kg_add_kg_facts_post` — record new facts
   - `diary_write_diary_post` / `diary_read_diary__agent_name__get` — agent
     journal

### 5. Teach the agent when to call which endpoint

Add something like this to the agent's system prompt:

```
You have access to a MemPalace memory system via the mempalace tool. Use it:

BEFORE responding about any person, project, or past event:
  call /search with the user's topic to recall verbatim context, OR
  call /kg/query with the entity name for typed facts.

WHEN you learn something the user might want remembered later:
  call /drawers with wing="user" or wing="<project>", an appropriate
  room name (e.g. "preferences", "decisions", "meetings"), and the
  verbatim content (do not summarize — store exact words).

WHEN a fact about an entity changes:
  call /kg/facts/invalidate on the old fact, then /kg/facts on the new one.

AFTER a substantial session, call /diary with your agent_name and a brief
entry summarizing what happened.
```

### 6. Test

Ask the agent *"Remember that I prefer dark roast coffee."* The agent should
call `POST /drawers`. Then ask *"What kind of coffee do I like?"* — it should
call `POST /search`, find the drawer, and answer.

## Versioning

- The `chromadb/chroma` image tag (currently `0.6.3`) and the Python `chromadb`
  lib version installed inside `mempalace-api` must stay compatible. Bump
  together.
- The fork is pinned via `MEMPALACE_REF` in the Dockerfile (currently
  `docker-rest`). To rebuild against a different commit or branch:

  ```bash
  docker compose build --build-arg MEMPALACE_REF=<sha-or-branch> mempalace-api
  ```

## License

Upstream MemPalace is MIT licensed. The deployment artifacts in this repo
(Dockerfile, docker-compose.yml, this README) are released under the same MIT
license.
