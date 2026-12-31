# Ingloriom

HTTP API to track captured monsters for the Dofus Ocre quest, written in Blood.

## Status

- Available: read-only soul stone, object, object type and monster catalogues. Monsters (`MonsterEntity`) are of type `archmonster` or `boss`.
- Available: player list and creation.
- Modelled, not exposed yet: monster zones (`ZoneEntity`).
- Planned: capture tracking and wanted criminals.

The API reads its catalogues from PostgreSQL and stores its players there. Migrations create and seed `soul_stones`, and create `objects`, `object_types`, `zones`, `monsters` and `players` empty. A player's `name` is its primary key, compared ignoring case.

## Run

```bash
blood run
```

The server listens on <http://localhost:8080> by default. It needs a migrated PostgreSQL database, see [Database](#database).

On `SIGTERM` or `SIGINT` (Ctrl+C), it stops accepting requests and gives those in progress up to 5 seconds to finish.

## Settings

Settings come from the process environment, then from an optional `.env` file in the working directory:

```bash
cp .env.example .env
```

| Variable | Used by | Default |
| --- | --- | --- |
| `HOST` | Server | `127.0.0.1` |
| `PORT` | Server | `8080` |
| `DATABASE_URL` | Server, migrations | None, required |
| `API_KEY` | Server | None, required |

`HOST` is the IPv4 address to listen on. The default only accepts local connections; use `0.0.0.0` in a container or behind a reverse proxy. The server speaks plain HTTP, so put a proxy that handles HTTPS in front of it before exposing it: the API key travels in a header.

Use a long random `API_KEY`, for example from `openssl rand -hex 32`.

## API

Every request needs the `API_KEY` value in an `X-API-Key` header. Without it, any path answers `401`.

| Method | Path | Response |
| --- | --- | --- |
| `GET` | `/soul-stones` | All soul stones, by ascending max level |
| `GET` | `/soul-stones/{id}` | One soul stone; `id` is `small`, `medium`, `large` or `huge` |
| `GET` | `/objects` | All objects, by ascending id |
| `GET` | `/objects/{id}` | One object; `id` is a number |
| `GET` | `/object-types` | All object types, by ascending id |
| `GET` | `/object-types/{id}` | One object type; `id` is a number |
| `GET` | `/monsters` | All monsters, by ascending step, then name |
| `GET` | `/monsters/{id}` | One monster; `id` is text |
| `GET` | `/players` | All players, by ascending creation date |
| `POST` | `/players` | `201` and the new player; the JSON body has `name` and `breedId` |

```bash
curl -H "X-API-Key: $API_KEY" http://localhost:8080/soul-stones/large
```

```json
{"id":"large","name":"Grande pierre d'âme","maxLevel":150}
```

`bruno-collection/` holds these requests as an [OpenCollection](https://www.opencollection.com): open the folder in [Bruno](https://www.usebruno.com), select the `Local` environment and set its `apiKey` secret.

Missing or wrong API keys, unknown paths, unknown ids and unsupported methods answer with RFC 7807 problem details.
`POST /players` answers `409` when the name is already in use, ignoring case, and `422` for a malformed body, a blank name, a name of 255 characters or more, or a `breedId` outside 1 to 20. The name is trimmed first.
Database failures answer `500`.

## Database

Start PostgreSQL, then apply the migrations (`DATABASE_URL` must be set, see [Settings](#settings)):

```bash
docker compose up -d
blood run ingloriom.migrate.main
```

Run only one migrator at a time: migrations take no lock.

Compose creates a database named `ingloriom`. To use another name, set `POSTGRES_DB` before the first start and use the same name in `DATABASE_URL`.

## Development

```bash
blood check
blood lint
blood test
```

Agent skills are declared in `apm.yml`, with local ones in `skills/`. Install them into `.claude/` (gitignored) with [APM](https://github.com/microsoft/apm):

```bash
apm install
```
