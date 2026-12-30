# Ingloriom

HTTP API to track captured monsters for the Dofus Ocre quest. See `README.md` for status, routes and setup.

This is a Blood workspace (`workspace.blood`) with one package, `ingloriom`, at the root (`package.blood`). Capability `grants` for transitive dependencies go in `workspace.blood`.
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

## Layout

- `src/main.blood`: server entry, wires the layers.
- `src/api.blood`: one mount per resource, and `ApiStack`, the group of layers behind the API.
- `src/settings.blood`: server settings from `.env` and the environment. Add new variables here and in `.env.example`.
- `src/common/`: `ingloriom.common` namespace, code shared across the package. Write `common.Timestamp` from `ingloriom`, `ingloriom.common.Timestamp` from sibling namespaces such as `ingloriom.migrate`.
- `src/common/settings.blood`: `load_env_over_dotenv`, shared by the server and migration settings.
- `src/common/database.blood`: `load_pool_config`, PostgreSQL pool configuration from `DATABASE_URL`, shared by the server and migrations.
- `src/common/api_key.blood`: `App.ProblemsBehindApiKey`, answers `401` to requests without the `API_KEY` value in `X-API-Key`, then does what `App.Problems` does. The server provides it instead of `App.Problems`.
- `src/common/problems.blood`: routing errors as RFC 7807 problem details.
- `src/common/rest_error.blood`: `RestError`, every way a request can fail, one variant per HTTP answer. Routes declare `fails { common.RestError }`. Add new request errors as variants, with their `http.Status` and `http.Problem` arms; `log_and_fail_database` logs a `sql.Error` and fails with its answer.
- `src/common/error_kind.blood`: `ErrorKind`, the origin of a `RestError.Unavailable` or `RestError.Broken`. Only `Database` for now.
- `src/common/auditable.blood`: `Auditable` trait and `Timestamp` type.
- `src/domain/`: one folder per domain, see [Structure](#structure).
- `src/migrate/`: migration entry, settings and list. Append only: never edit an applied migration.
- `bruno-collection/`: OpenCollection requests for Bruno, one folder per mount and one file per route. Keep it in sync with the routes.
- `apm.yml`, `skills/`: agent skill dependencies and local skills. Edit skills in `skills/`, never the installed copies in `.claude/`.

## Structure

Place code by domain first, then by role. A domain folder is singular `snake_case` (`src/domain/soul_stone/`) and holds closely related resources together: `object/` has both objects and object types.

| File | Holds |
| --- | --- |
| `model.blood` | Enums and value types the entities use, and `<Name>` structs: the JSON representation of an entity, without its audit columns, built with `<Name>.from_entity` |
| `entity.blood` | `<Name>Entity` structs, their `Auditable` impls, and the SQL conversions of the model types |
| `api.blood` | `@derive(http.Api)` services: routes and signatures only |
| `repository.blood` | Database queries: one `<Name>Repository` service per entity and its `<Name>Repository.Live` layer, whose `list` and `find` return entities, and log and map `sql.Error` to `RestError` with `common.log_and_fail_database` |
| `service.blood` | `<Service>.Live` layers: need the repository service, never `sql.Db`; call it, map entities to models and absent rows to `RestError.Missing`; no queries |
| `<file>_tests.blood` | Tests, beside the file they cover, only when there is logic to test (see [Tests](#tests)); `api_tests.blood` covers the service layer through HTTP |

- Create only the files the domain needs.
- Domain files all declare `namespace ingloriom`: folders add no segment, so names must be unique across domains.
- Name the entity struct in the singular with an `Entity` suffix (`SoulStoneEntity`), its service in the plural (`SoulStones`), its table in plural `snake_case` (`soul_stones`) and its mount in plural `kebab-case` (`/soul-stones`).
- Code goes in `src/common/` once it is independent of any domain and used across the package. Dependencies point from domains to `common`.
- Tests that span domains sit at the root of `src/`: `app_tests.blood` for routing.

### Tests

Write a test only when it covers real logic: a hand-written conversion, a branch, a rule, an error mapping, or a response format clients depend on.

- Skip derived code (`std.Json`, `sql.Table`, `http.Api`), field copies, getters, default values and anything the compiler already checks.
- Test shared behavior once, not once per resource: `soul_stone/api_tests.blood` covers database errors for every service.
- A resource that only repeats an existing pattern needs no tests.

### Add a resource

1. Append a migration in `src/migrate/migrations.blood` that creates the table, with `created_at` and `updated_at`.
2. Add the domain files above. Every `sql.Table` struct has both audit columns and implements `Auditable`.
3. Mount the service in `src/api.blood`: route, `needs` entry and handler.
4. Add `<Name>Repository.Live` and `<Service>.Live` to `ApiStack` in `src/api.blood`. The server and the tests provide it.
5. Test the logic the resource adds, if any (see [Tests](#tests)).
6. Add a folder to `bruno-collection/` with a `folder.yml` and one request file per route, modelled on `bruno-collection/soul-stones/`.
7. Update the status, routes and migration summary in `README.md`.

Done when `blood check` and `blood test` pass.
