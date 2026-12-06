# GenAI service

Executes the platform's AI provider calls durably, pays for each once, and returns what the provider answered.

[![X (formerly Twitter) Follow](https://img.shields.io/twitter/follow/agorastoryverse)](https://twitter.com/agorastoryverse)
[![Discord](https://img.shields.io/discord/1315240114691248138?logo=discord)](https://discord.gg/rp4Qr8cA)

<hr />

![GitHub go.mod Go version](https://img.shields.io/github/go-mod/go-version/a-novel/service-genai)
![GitHub repo file or directory count](https://img.shields.io/github/directory-file-count/a-novel/service-genai)
![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/a-novel/service-genai)
[![License: RPL-1.5](https://img.shields.io/badge/license-RPL--1.5-blue)](LICENSE)

![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/a-novel/service-genai/main.yaml)
[![codecov](https://codecov.io/gh/a-novel/service-genai/graph/badge.svg)](https://codecov.io/gh/a-novel/service-genai)

![Coverage graph](https://codecov.io/gh/a-novel/service-genai/graphs/sunburst.svg)

## Deploying

The service runs as published OCI images plus a PostgreSQL database. All state lives in Postgres, so the server scales to as many replicas as you need.

Deploy the images with any container orchestrator. The composition below shows which images to run, how they wire together, and the environment they expect.

| Image                           | Role                                                                        |
| ------------------------------- | --------------------------------------------------------------------------- |
| `service-genai/grpc`            | The generation API. Internal network only.                                  |
| `service-genai/sweep`           | Checks the generations nobody polled, on its own schedule. Private.         |
| `service-genai/jobs/migrations` | One-shot schema migration job; runs to completion before the server starts. |
| `service-genai/database`        | PostgreSQL with `pg_cron` and pgBackRest, or bring your own Postgres.       |
| `service-genai/standalone-grpc` | Server plus migrations in one image. Local development only.                |

Pin every image to the same release tag, from the [latest release](https://github.com/a-novel/service-genai/releases/latest). A production deployment starts `database` and runs the migrations job to completion. It then runs any number of `grpc` replicas and the `sweep` server. Provide the required [configuration](#configuration) through the orchestrator.

A caller controls the whole payload, including the model and the provider's built-in tools. Grant invocation to calling services only, and restrict the OpenAI key to the Responses endpoints.

The `grpc` server does its work inside a request, so it needs no CPU outside of one. The `sweep` server sweeps on its own schedule, so it needs its CPU between requests. Each needs outbound access to the provider's API. A check its caller abandons resumes only with the server's next request, and a streamed start waits for the provider to begin the call. Give a streamed generation's submit a deadline of at least 35 seconds. A submit also waits for its call's id to be recorded, up to two minutes while a migration holds a lock on the table.

```yaml
services:
  postgres-genai:
    image: ghcr.io/a-novel/service-genai/database:v0.13.0
    networks: [api]
    environment:
      POSTGRES_PASSWORD: "${POSTGRES_PASSWORD}"
      POSTGRES_USER: "${POSTGRES_USER}"
      POSTGRES_DB: "${POSTGRES_DATABASE}"
      POSTGRES_HOST_AUTH_METHOD: scram-sha-256
      POSTGRES_INITDB_ARGS: --auth=scram-sha-256
    volumes:
      - genai-postgres-data:/var/lib/postgresql/
    # Podman ignores the image's own check, so the dependents' wait needs this one.
    healthcheck:
      test: ["CMD", "pg_isready"]
      interval: 1s
      timeout: 5s
      retries: 10

  migrations-genai:
    image: ghcr.io/a-novel/service-genai/jobs/migrations:v0.13.0
    depends_on:
      postgres-genai: { condition: service_healthy }
    environment:
      POSTGRES_HOST: postgres-genai
      POSTGRES_PORT: "5432"
      POSTGRES_USER: "${POSTGRES_USER}"
      POSTGRES_PASSWORD: "${POSTGRES_PASSWORD}"
      POSTGRES_DATABASE: "${POSTGRES_DATABASE}"
      POSTGRES_TLS_ENABLED: "false"
    networks: [api]

  service-genai:
    image: ghcr.io/a-novel/service-genai/grpc:v0.13.0
    ports: ["${SERVICE_GENAI_GRPC_PORT}:8080"] # the container always listens on 8080
    depends_on:
      postgres-genai: { condition: service_healthy }
      migrations-genai: { condition: service_completed_successfully }
    environment:
      POSTGRES_HOST: postgres-genai
      POSTGRES_PORT: "5432"
      POSTGRES_USER: "${POSTGRES_USER}"
      POSTGRES_PASSWORD: "${POSTGRES_PASSWORD}"
      POSTGRES_DATABASE: "${POSTGRES_DATABASE}"
      POSTGRES_TLS_ENABLED: "false"
      OPENAI_API_KEY: "${OPENAI_API_KEY}"
    networks: [api]

  sweep-genai:
    image: ghcr.io/a-novel/service-genai/sweep:v0.13.0
    depends_on:
      postgres-genai: { condition: service_healthy }
      migrations-genai: { condition: service_completed_successfully }
    environment:
      POSTGRES_HOST: postgres-genai
      POSTGRES_PORT: "5432"
      POSTGRES_USER: "${POSTGRES_USER}"
      POSTGRES_PASSWORD: "${POSTGRES_PASSWORD}"
      POSTGRES_DATABASE: "${POSTGRES_DATABASE}"
      POSTGRES_TLS_ENABLED: "false"
      OPENAI_API_KEY: "${OPENAI_API_KEY}"
    networks: [api]

networks:
  api:

volumes:
  genai-postgres-data:
```

### The sweep

The `sweep` server checks the generations nobody polled, as [CONTRIBUTING](./CONTRIBUTING.md#the-sweep) explains. Run it privately: its server answers only the `/ping` and `/healthcheck` probes. It sweeps every `SWEEP_INTERVAL` on its own, so run it where it keeps its CPU between requests, as on Kubernetes. Any number of replicas is safe, since one run leads at a time. On SIGTERM, a run starts no new check and waits for those it started, a minute at most. Give the process at least 75 seconds between SIGTERM and SIGKILL. From `DOWNTIME_START` on, the server starts no run.

### Database image

The database image packages PostgreSQL, `pg_cron` and pgBackRest on Wolfi. apko assembles its [package manifest](./builds/database.apko.yaml) during the container build, pinned by its [lock file](./builds/database.apko.lock.json), so an unchanged image rebuilds to the same digest. Docker and Podman users need no additional host tools. PostgreSQL keeps its standard `POSTGRES_*` initialization variables and its volume at `/var/lib/postgresql`. On first start, it installs `pg_cron` in the `POSTGRES_DB` database, where the migrations job schedules the [retention purge](./CONTRIBUTING.md#retention-purge). Backup scheduling and repository credentials remain the operator's responsibility.

Wolfi's package repository rolls forward, so an old package manifest may stop rebuilding. Keep the published service images for recovery.

### Configuration

Every variable is read from the process environment. `SERVICE_GENAI_ENV_PREFIX` prefixes every name, which avoids collisions when another project embeds this service.

| Name                   | Description                                                                                                                   | Images      |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------- |
| `POSTGRES_HOST`        | PostgreSQL hostname or IP address. **Required.**                                                                              | all         |
| `POSTGRES_PORT`        | PostgreSQL port. Defaults to `5432`.                                                                                          | all         |
| `POSTGRES_USER`        | PostgreSQL login role. **Required.**                                                                                          | all         |
| `POSTGRES_PASSWORD`    | PostgreSQL login password. **Required; inject it as a secret.**                                                               | all         |
| `POSTGRES_DATABASE`    | PostgreSQL database name. **Required.**                                                                                       | all         |
| `POSTGRES_TLS_ENABLED` | Encrypt the PostgreSQL connection. Defaults to `true`; disable only when another trusted boundary protects the database link. | all         |
| `OPENAI_API_KEY`       | OpenAI credential. **Required; inject it as a secret.** The server refuses to start without it. No caller holds one.          | all servers |

<details>
<summary>Optional configuration</summary>

OpenAI connector (all servers). The endpoint must meet the [provider requirements](./docs/providers.md), which a conformance check verifies. The OpenAI SDK also reads `OPENAI_ORG_ID`, `OPENAI_PROJECT_ID` and `OPENAI_CUSTOM_HEADERS` from the environment, never prefixed. Leave them unset unless the account needs them.

| Name              | Description             | Default                      |
| ----------------- | ----------------------- | ---------------------------- |
| `OPENAI_BASE_URL` | Responses API endpoint. | `https://api.openai.com/v1/` |

Checks (all servers) and sweep (`sweep`). [Generation checks](./docs/operations/generation-checks.md) explains how they move a generation forward.

| Name               | Description                                                                                                            | Default |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------- | ------- |
| `SWEEP_INTERVAL`   | How often the sweep runs. Each run checks every unsettled generation. At most `5m`.                                    | `1m`    |
| `SWEEP_BATCH_SIZE` | Generations one batch of a sweep reads, from 1 to 100. A sweep reads another batch while each comes back full.         | `50`    |
| `RETENTION`        | How long a settled generation, its response and its request key survive before the purge deletes them. At least `15m`. | `6h`    |

gRPC server:

| Name                        | Description                                                                                                                                                                    | Default |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------- |
| `GRPC_PORT`                 | Port the server listens on. It serves TLS once `GRPC_TLS_CERT_FILE` and `GRPC_TLS_KEY_FILE` are set.                                                                           | `8080`  |
| `GRPC_TLS_CERT_FILE`        | PEM certificate chain the server presents, leaf first. The server loads it again at the first connection after the file changes, as when cert-manager renews a mounted Secret. |         |
| `GRPC_TLS_KEY_FILE`         | PEM private key of that certificate.                                                                                                                                           |         |
| `GRPC_PLAINTEXT_PORT`       | Also serve plaintext on this port beside the TLS one, while callers move to TLS. Unset serves none.                                                                            |         |
| `GRPC_TIMEOUT_SHUTDOWN`     | Graceful shutdown budget. With the 2-second telemetry flush after it, it fits Kubernetes' 30 seconds before `SIGKILL`.                                                         | `6s`    |
| `GRPC_MAX_CONCURRENT_CALLS` | Calls the server runs at once, the health service aside. It refuses one more with `UNAVAILABLE` before reading it, so the caller retries. `0` bounds nothing.                  | `20`    |
| `METRICS_PORT`              | Port that serves the calls in flight as the Prometheus gauge `grpc_server_calls_in_flight`, for an autoscaler. It stops with the server.                                       | `9090`  |

Service tokens (image `grpc`). The server refuses a call unless its `X-Service-Authorization` header carries a token from an allowed caller, and refuses to start without `SERVICE_TOKEN_ISSUER`. The gRPC health service stays open for probes:

| Name                      | Description                                                                                                                                                                                                                                                                 | Default |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| `SERVICE_TOKEN_ISSUER`    | Issuer of the service tokens the server accepts, such as a GKE cluster's `https://container.googleapis.com/v1/projects/<project>/locations/<location>/clusters/<cluster>`. The server reads its keys through its OpenID discovery document, so it needs egress to its host. |         |
| `SERVICE_TOKEN_AUDIENCE`  | Audience the server answers to. Each caller's projected token names it.                                                                                                                                                                                                     |         |
| `SERVICE_TOKEN_CALLERS`   | Service accounts allowed to call, comma-separated, each as `system:serviceaccount:<namespace>:<name>`. In production, the Narrative Engine's API and the GenAI smoke check.                                                                                                 |         |
| `SERVICE_ISSUER_OPTIONAL` | Start without `SERVICE_TOKEN_ISSUER`, and then take every call. For a local or test stack only: the `standalone-grpc` image sets it, and an issuer keeps the check on.                                                                                                      | `false` |

REST server (image `sweep`):

| Name                        | Description                                                                                                                           | Default                          |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| `REST_PORT`                 | Port the server listens on.                                                                                                           | `8080`                           |
| `REST_MAX_REQUEST_SIZE`     | Maximum request body size, in bytes.                                                                                                  | `16384` (16KiB)                  |
| `REST_CLIENT_IP_HEADER`     | Header a trusted proxy sets to the visitor IP. Set it only when every request comes through that proxy.                               | TCP peer                         |
| `REST_LIVENESS_PATH`        | Path that still answers during a planned downtime and skips the rate limit. The server answers its ping at `/ping`, so keep it there. | `/ping`                          |
| `REST_RATE_LIMITS_ENABLED`  | Rate-limit each visitor on every route but `/ping`. Turn off only in test stacks.                                                     | `true`                           |
| `REST_RATE_LIMIT`           | Requests each visitor sends to each route, as `<requests>/<window>`.                                                                  | `5/1s`                           |
| `REST_CORS_ALLOWED_METHODS` | CORS allowed methods, comma-separated.                                                                                                | `HEAD,GET,POST,PUT,PATCH,DELETE` |
| `REST_TIMEOUT_READ`         | Read timeout.                                                                                                                         | `15s`                            |
| `REST_TIMEOUT_READ_HEADER`  | Header read timeout.                                                                                                                  | `3s`                             |
| `REST_TIMEOUT_WRITE`        | Write timeout.                                                                                                                        | `30s`                            |
| `REST_TIMEOUT_IDLE`         | Idle keep-alive timeout.                                                                                                              | `60s`                            |
| `REST_TIMEOUT_REQUEST`      | Per-request timeout.                                                                                                                  | `1m`                             |
| `REST_TIMEOUT_SHUTDOWN`     | Graceful shutdown budget. With the 2-second telemetry flush after it, it fits Kubernetes' 30 seconds before `SIGKILL`.                | `6s`                             |

Memory (server images). A request holds a few copies of what it carries: a submit its payload, up to 16 MiB, and a read its responses, up to 24 MiB each. Twenty concurrent submits of the largest payloads peak near 1.6 GiB on one `grpc` instance. Give it 2 GiB with `GOMEMLIMIT` near `1600MiB`, or lower `GRPC_MAX_CONCURRENT_CALLS`.

Database connection pool (server images). The limits are **per process**. Keep `POSTGRES_MAX_OPEN_CONNS` × the maximum replica count × 2, which covers a rollout's overlap, plus the migration job, under the database's `max_connections`. The server's sessions also give up on the database side: a statement after 9 seconds, a lock wait after 5, and a transaction left idle after 30.

| Name                      | Description                               | Default |
| ------------------------- | ----------------------------------------- | ------- |
| `POSTGRES_MAX_OPEN_CONNS` | Maximum open connections to the database. | `20`    |
| `POSTGRES_MAX_IDLE_CONNS` | Maximum connections kept open while idle. | `20`    |

Planned downtime (server images):

| Name             | Description                                  | Default |
| ---------------- | -------------------------------------------- | ------- |
| `DOWNTIME_START` | When a planned downtime starts, in RFC 3339. |         |

From `DOWNTIME_START` until the variable is removed, even past the announced end, the servers answer `503` / `UNAVAILABLE`. Ping, gRPC health and echo still answer, and the servers start without the database. A request already running still finishes, a sweep up to `REST_TIMEOUT_REQUEST` later, so stop the database only once that has passed. Calls already sent keep running at the provider. OpenAI keeps a finished background response it does not store for about 10 minutes. A call that finishes more than 10 minutes before the downtime ends therefore settles failed, its result lost. Keep a downtime short while generations run.

Logs and tracing (all server images). OpenTelemetry exports to stdout, or over OTLP/HTTP once an endpoint is set.

| Name                             | Description                                                                                                      | Default         |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------- | --------------- |
| `OTEL`                           | Enable OTel tracing; the variables below pick the exporter.                                                      | `false`         |
| `OTEL_EXPORTER_OTLP_ENDPOINT`    | Base URL of the OTLP/HTTP backend. When set, traces and logs export there, and the servers write no request log. |                 |
| `OTEL_EXPORTER_OTLP_HEADERS`     | Headers each export sends, such as the backend's key. Inject it as a secret.                                     |                 |
| `OTEL_EXPORTER_OTLP_COMPRESSION` | `gzip` compresses each export.                                                                                   |                 |
| `OTEL_SERVICE_NAME`              | Service name every span and log record carries.                                                                  |                 |
| `APP_NAME`                       | Application name attached to traces and logs.                                                                    | `service-genai` |

</details>

## Using the client package

The Go client is what a consuming service imports. Its full surface is on [pkg.go.dev](https://pkg.go.dev/github.com/a-novel/service-genai), and the [API reference](https://a-novel.github.io/service-genai) documents the gRPC API it calls.

```bash
go get github.com/a-novel/service-genai
```

```go
package main

import (
	"context"
	"log"
	"os"

	"github.com/a-novel-kit/golib/grpcf"

	servicegenai "github.com/a-novel/service-genai/pkg/go"
)

func main() {
	ctx := context.Background()

	// LoadClientConfig reads SERVICE_GENAI_HOST, _PORT, _TLS and _TOKEN_PATH. In production, the
	// token path names the caller's projected service token, which the server requires. Without
	// it, the client dials a local standalone image in plaintext.
	target := grpcf.LoadClientConfig(os.Getenv, "SERVICE_GENAI", grpcf.ClientConfig{Host: "service-genai", Port: 8080})

	client, err := servicegenai.NewClient(target.Address(), target.DialOptions()...)
	if err != nil {
		log.Fatal(err)
	}
	defer client.Close()

	resp, err := client.Status(ctx, &servicegenai.StatusRequest{})
	if err != nil {
		log.Fatal(err)
	}

	log.Printf("postgres: %s", resp.GetPostgres().GetStatus())
}
```

## Running locally

The `standalone-grpc` image bundles the migration job with the server, so a single container brings the service up against an empty database. A production deployment runs migrations as their own job instead, so a failed migration stops the rollout rather than restarting a server. Nothing sweeps a local stack: polls settle its generations.

```bash
a-novel run start service-genai/grpc
eval "$(a-novel run env service-genai)"

grpcurl --plaintext "localhost:${SERVICE_GENAI_GRPC_PORT}" list
```

Without the CLI, the repository's compose file runs a target on its own. Enable the target's profile and set the host ports it publishes. The `sweep` target serves its probes on `SWEEP_PORT`.

```bash
POSTGRES_PORT=5432 GRPC_PORT=8080 METRICS_PORT=9090 podman compose -f builds/podman-compose.yaml --profile grpc up -d
```

## Contributing

Platform setup and the day-to-day commands live in the [developer guide](https://a-novel-kit.github.io/stack/). What is specific to this service is in [CONTRIBUTING.md](./CONTRIBUTING.md).
