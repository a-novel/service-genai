# Contributing to service-genai

GenAI runs the platform's AI provider calls for other services. A provider call can take minutes, costs real money, and must be paid for once. The caller holds no connection while the provider works: it submits the call, then polls for the result. The call outlives the caller's request, a restart of either side, and a deploy.

The caller builds the provider's own request and caps each user's usage. This service runs the call without reading what it carries, and returns the provider's answer as sent. Resending the same request returns the same generation, so a caller that lost track of one recovers without paying twice. The service never sends a failed call again, and the generation's failure class tells the caller whether to resend. The [API reference](https://a-novel.github.io/service-genai) states each rule on the call it governs.

Callers are other services, which reach the generation API over **gRPC** on the internal network. The [purposes file](./internal/config/purposes.config.yaml) declares each purpose a caller may submit, and the service refuses any other. The file is built into the image, so every change to it is reviewed.

This document is about what is specific to the GenAI service. The [README](./README.md) covers deploying and calling it. [Services](https://a-novel-kit.github.io/stack/architecture/services) explains the layers every service shares, and the [developer guide](https://a-novel-kit.github.io/stack/) covers platform setup and the day-to-day commands.

---

## Shared practices

The service follows the practices every A-Novel service shares. Read the page for the part you change:

| You change                         | Read                                                                     |
| ---------------------------------- | ------------------------------------------------------------------------ |
| Go code in any layer               | [Go services](https://a-novel-kit.github.io/stack/practices/go-services) |
| Go tests                           | [Go testing](https://a-novel-kit.github.io/stack/practices/go-testing)   |
| A DAO query                        | [SQL](https://a-novel-kit.github.io/stack/practices/sql)                 |
| A migration or a `pg_cron` job     | [Migrations](https://a-novel-kit.github.io/stack/practices/migrations)   |
| A `.proto` file                    | [Protobuf](https://a-novel-kit.github.io/stack/practices/proto)          |
| A Dockerfile or the database image | [Containers](https://a-novel-kit.github.io/stack/practices/containers)   |
| A compose file in `builds/`        | [Compose](https://a-novel-kit.github.io/stack/practices/compose)         |

A change reaches `master` through a [pull request](https://a-novel-kit.github.io/stack/process/pull-requests).

---

## Quick local interactions

Start the service as the README's [Running locally](./README.md#running-locally) shows. The `a-novel` daemon allocates its gRPC port, and `eval "$(a-novel run env service-genai)"` loads it into your shell as `SERVICE_GENAI_GRPC_PORT`. The server registers gRPC reflection, so `grpcurl` needs no proto files. The contracts are documented in [`internal/models/proto/anovel/genai/v0/`](./internal/models/proto/anovel/genai/v0/).

### Health

```bash
# Liveness
grpcurl -plaintext "localhost:${SERVICE_GENAI_GRPC_PORT}" grpc.health.v1.Health/Check

# Dependency check (Postgres and queue inspection)
grpcurl -plaintext "localhost:${SERVICE_GENAI_GRPC_PORT}" anovel.genai.v0.StatusService/Status
```

To sweep a local stack, start the sweep server with the stack's environment. It sweeps every `SWEEP_INTERVAL` on its own:

```bash
eval "$(a-novel run env service-genai)"
REST_PORT=8090 go run ./cmd/sweep
```

### Generations

The payload and the response are `bytes` fields, so `grpcurl` takes and prints them base64-encoded. The local stack reads `OPENAI_API_KEY` from the environment it starts in, and falls back to a placeholder (see [`builds/podman-compose.yaml`](./builds/podman-compose.yaml)). OpenAI refuses every start made with the placeholder, so the generation fails at once, with the failure class `NOT_STARTED` and no response.

```bash
# Any UUID: the calling service supplies the owner, and this service trusts it.
OWNER_ID=$(uuidgen)

# The provider's own request, built by the caller.
PAYLOAD=$(printf '%s' '{"model":"<model>","input":"Say hello.","store":false}' | base64 | tr -d '\n')

# The purpose must be declared in internal/config/purposes.config.yaml.
GENERATION_ID=$(
  grpcurl -plaintext \
    -d "{\"owner_id\":\"$OWNER_ID\",\"purpose\":\"studio.generation\",\"provider\":\"openai\",\"payload\":\"$PAYLOAD\"}" \
    "localhost:${SERVICE_GENAI_GRPC_PORT}" \
    anovel.genai.v0.GenerationSubmitService/GenerationSubmit |
    jq -r '.generation.id'
)
```

```bash
# Poll until the status settles.
grpcurl -plaintext -d "{\"id\":\"$GENERATION_ID\",\"owner_id\":\"$OWNER_ID\"}" \
  "localhost:${SERVICE_GENAI_GRPC_PORT}" \
  anovel.genai.v0.GenerationGetService/GenerationGet

# Decode the response once the generation has settled.
grpcurl -plaintext -d "{\"id\":\"$GENERATION_ID\",\"owner_id\":\"$OWNER_ID\"}" \
  "localhost:${SERVICE_GENAI_GRPC_PORT}" \
  anovel.genai.v0.GenerationGetService/GenerationGet |
  jq -r '.generation.response' | base64 -d | jq

# Stop it.
grpcurl -plaintext -d "{\"id\":\"$GENERATION_ID\",\"owner_id\":\"$OWNER_ID\"}" \
  "localhost:${SERVICE_GENAI_GRPC_PORT}" \
  anovel.genai.v0.GenerationCancelService/GenerationCancel
```

---

## Service-specific concepts

### The boundary

**This service never learns a caller's domain.** It executes an opaque provider payload for an owner and a purpose, under the caps its caller sends. It keeps the provider's raw answers and the usage read off them. Building the request and reading the output belong to the caller. A concept like a story, a step or an engine appearing anywhere in this repository means the boundary has moved.

### The execution contract

Six rules shape what a caller can rely on. The proto doc comments state each one on the call it governs, and [generation checks](./docs/operations/generation-checks.md) details how a generation moves forward.

**The caller builds the request.** A submission names its `purpose`, in the caller's own vocabulary, and a provider, `openai` today. Its payload is the provider's own request body, as raw JSON. The caller owns the model, the prompt, the output schema, the limits and the privacy fields such as `store`. The provider's connector writes only the fields the execution mode needs, and authenticates with the platform's only provider credential. Calls run in the Async mode: the provider runs the call on its side while the caller polls. A submission can also ask to `stream`. `GenerationStream` then forwards the provider's events as they come, for the first 5 minutes of the call, while polls and checks work on it as on any other.

**A resend is a replay.** The service derives each generation's key from its owner, purpose, provider, `stream` flag, payload and `variant`. A caller that lost its connection or crashed sends the same request again and gets the same generation back, running or finished. The caller keeps no key of its own. Formatting and the order of top-level fields leave the key unchanged. Nested fields keep their order in the key, since a provider can read meaning into it, such as a schema's property order. A failed or cancelled generation is not served again: resending its request runs it from scratch. To ask for another result of a request that succeeded, send it with the next `variant`.

**A crash re-attaches instead of paying again.** The submit records the generation with its start, then sends the call, holding the payload in memory: the service never stores it. It records the provider's identifier for the call the moment the provider accepts it, and every later check reads it back. After its insert, a run writes its row twice, for that identifier and for the settle, whatever the polls. No process holds a generation, and replicas coordinate through conditional writes on each generation row, so a restart or a deploy loses nothing. The next poll or sweep picks up the call already paid for. Every accepted call is followed until it settles, whether anyone polls it or not.

**A failed call settles on its first outcome.** The service sends one call per generation and never sends it again. A failed generation carries a `failure_class`: `REJECTED` (the same request fails again), `PROVIDER_FAILED`, `NOT_STARTED` (nothing ran) or `OUTCOME_UNKNOWN` (the provider may still run it). The caller reads the class and decides whether to resend.

**The provider's answer comes back as sent.** Each generation returns the answer its call reached, a cancelled call's included, as the provider's raw response. That response holds the output and the usage. A request the provider rejected comes back with the provider's error body. A generation that holds no finished response says why in the service's own words. The [retention purge](#retention-purge) deletes a generation and its responses after `RETENTION`. A permanent Usage Record of every answered call stays: who it ran for, what ran, what it consumed and when, with no content.

**The caller caps each user's usage.** A submit carries `caps` for its user on its purpose: how many generations may run at once, and token limits over rolling windows. The caller owns every limit. The service counts usage per user and purpose, refuses a submit past the caps, and adds no limit of its own, so a submit without caps, or with empty caps, is not limited. A refusal answers `RESOURCE_EXHAUSTED`, naming the limit, with a `google.rpc.QuotaFailure` and, when the window frees usage at a known time, a `google.rpc.RetryInfo`. `UsageSummary` reports a user's generations in flight and the tokens used in the windows a caller names, so it can show the room left. An admitted call always finishes, even past its cap, and a resend of a running generation always attaches to it.

### The sweep

A poll checks the generation it reads, so a poll made after the provider finished returns the settled generation. The caller bounds how often it polls. The `sweep` server checks the generations nobody polled. It captures a result before the provider discards it, stops a stuck call, and frees a user's concurrency slot. A check writes nothing until a call ends. [Generation checks](./docs/operations/generation-checks.md#what-triggers-a-check) covers how one run leads across every replica and reads the unsettled generations in batches.

The sweep checks as many generations at once as its connection pool has connections, less the one its lock holds, eight at most, so no check waits for a connection. [`internal/config/app.config.default.go`](./internal/config/app.config.default.go) sets the bound.

### Provider connectors

[`internal/lib/connectors`](./internal/lib/connectors/) is the one place that talks to a provider, and the [provider requirements](./docs/providers.md) say what a provider must offer. A connector offers a mode by implementing the mode's interface, so the package declares the mode interfaces and the registry that resolves a provider's connector in each mode, and core takes the registry. Every other dependency of core sits behind an interface its consumer declares, as [Go services](https://a-novel-kit.github.io/stack/practices/go-services) describes. Keep the exception to the connectors.

### Retention purge

The [retention](./README.md#configuration) purge is the `purge_settled_generations()` function. A migration defines it. The migrations job schedules it as a `pg_cron` job wherever the extension is installed, as the `database` image does. Every 10 seconds, the job deletes up to 1,000 settled generations whose `expires_at` has passed, with their responses. It stops once their responses store 64 MiB. The job keeps up with 100 generations settling a second, and drains a backlog of large ones in transactions shorter than a migration's lock wait. `pg_cron` records every run and deletes none, so a second job deletes the service's runs older than a week, once a day. The Usage Records stay: they hold no content and no key to the purged rows. A change to the purge is a migration that replaces the function, and its tests run it.

Both jobs live in [`jobs.sql`](./internal/models/migrations/cron/jobs.sql), which the migrations job runs after the migrations, every time. A database import keeps the migration history but leaves the jobs out, and the next run schedules them again. A change to a job's schedule or command goes in that file. A job another role owns keeps its owner, such as the role a database host hands the jobs to. [Migrations](https://a-novel-kit.github.io/stack/practices/migrations) holds the rules every `pg_cron` job follows.

The migrations job skips the jobs where `pg_cron` is missing, as in the databases `postgrestest.RunDBTest` clones. **A bring-your-own-Postgres deployment that ran the migrations without `pg_cron` runs the migrations job again once `pg_cron` is installed.** Preload `pg_cron`, point `cron.database_name` at the service's database, and set `cron.use_background_workers = on`, as the image does. Under SCRAM authentication, a job that opens its own connection fails without a password.

### Migrations on live tables

After its insert, a run writes its `generations` row twice: the provider's call id once the provider accepts the call, and the settle. Polls and the sweep write nothing until a call ends.

The call-id write is patient. A write that waits out the server's `lock_timeout`, five seconds, is sent again after a pause that doubles from 250 milliseconds up to 5 seconds, until two minutes after the start. A check settles a start still without an id as unknown only three minutes after it. A migration holding a lock on `generations` therefore costs a run latency, not the call. A settle that gives up on its lock is redone by the next poll or sweep, since the provider keeps the answer.

A migration's work has up to 40 minutes in production, but its lock wait stays short: a DDL statement waiting for its lock queues every later query on the table behind it. The migrations job gives up a lock wait after three seconds and runs the file again a moment later. To keep a write-blocking lock off a large table, follow the live-table techniques of [Migrations](https://a-novel-kit.github.io/stack/practices/migrations), such as building an index concurrently or running a backfill in batches outside the migration.

### Provider retention

`store` asks the provider to keep the response after the call ends. OpenAI holds a stored response for about thirty days. It can be read back with `GET /v1/responses/{id}`, and a later request can reference it through `previous_response_id` to continue a conversation without resending its history. The field belongs to the caller's payload, [like the rest of the request](#the-execution-contract). With `store: false`, the answers a caller needs are kept only here, in `generation_attempts`, for the retention window.

Re-attaching does not depend on `store`. A finished background response stays retrievable for a while either way, about ten minutes as OpenAI documents it. The sweep reaches it well inside that window, as the [provider requirements](./docs/providers.md#async-mode-requirements) detail. A re-attach failing with a not-found on an operation that should still be running means that window has shrunk. A 404 settles the generation as failed, so a wrong bound costs one result.

### Transactions

A check settles a generation, and records the provider's answer and its Usage Record, in one transaction. Its provider calls run outside any transaction, as the [`transaction.Transactor` contract](https://pkg.go.dev/github.com/a-novel-kit/golib/transaction#Transactor) requires.

---

## Code license

The copyrightable source code that the Licensor owns in this repository is released under [RPL-1.5](LICENSE). [NOTICE.md](NOTICE.md) names the Licensor and holds the License Notice and the licensing history.

## Contributor agreement

Before submitting a contribution for inclusion in an official A-Novel repository, review the [Contributor License Agreement](CLA.md). The Project Owner may require a signed individual or corporate agreement before accepting the contribution. A pull request, a checkbox or a signed-off commit does not replace that signature.

If you developed the contribution for an employer or a client, or it includes third-party material, make sure you may grant the rights in the agreement, and disclose any third-party license terms.

The agreement gives the Project Owner additional rights over accepted contributions, including proprietary relicensing where lawful. It changes neither the RPL-1.5 license of public releases nor anything for the maintainers of independent forks who have not signed it.

## Submitting changes

1. Open an issue or pull request describing the proposed change.
2. Identify any incorporated third-party material and its license notices.
3. When asked, sign the agreement and identify your GitHub account, the repository and the pull request or commit it covers.
4. Keep existing copyright and license notices intact.

The Project Owner records signatures and matches them to accepted pull requests or commits. GitHub neither executes nor validates the agreement.

---

## Questions?

[Open an issue](https://github.com/a-novel/service-genai/issues): include logs and environment details.
