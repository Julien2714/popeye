---
subtitle:   Poll application
author:     Victor TRENCIC
version:    0.2.0
---

A small web poll application: users vote on one page and watch the results update live on another. It is made of three services, backed by Redis and PostgreSQL.

## Architecture

```
poll --(RPUSH votes)--> Redis --(BLPOP votes)--> worker --(UPSERT)--> PostgreSQL <--(SELECT)-- result
```

Each service is described in its own README: [poll](poll/README.md), [worker](worker/README.md), [result](result/README.md).

`schema.sql`, at the root of this directory, must be applied to the PostgreSQL database before the worker or the result service can do anything useful: it creates the `votes` table they both depend on.

## Environment variables

### poll

| Env var | Required | Default |
|---|---|---|
| `REDIS_HOST` | yes | - |
| `REDIS_PASSWORD` | no | none (no auth) |
| `OPTION_A` | no | `Ansible` |
| `OPTION_B` | no | `Chef` |
| `OPTION_C` | no | `Puppet` |
| `OPTION_D` | no | `SaltStack` |

### worker

| Env var | Required | Default |
|---|---|---|
| `REDIS_HOST` | yes | - |
| `REDIS_PASSWORD` | no | none (no auth) |
| `POSTGRES_HOST` | yes | - |
| `POSTGRES_PORT` | yes | - |
| `POSTGRES_DB` | yes | - |
| `POSTGRES_USER` | yes | - |
| `POSTGRES_PASSWORD` | yes | - |

### result

| Env var | Required | Default |
|---|---|---|
| `POSTGRES_HOST` | yes | - |
| `POSTGRES_PORT` | yes | - |
| `POSTGRES_DB` | yes | - |
| `POSTGRES_USER` | yes | - |
| `POSTGRES_PASSWORD` | yes | - |

## Backing services

This application expects:

- **Redis 8.x**, listening on port 6379. It may be protected with a password (`requirepass`); if so, set `REDIS_PASSWORD` above.
- **PostgreSQL 18**, with `schema.sql` applied to the target database beforehand.
