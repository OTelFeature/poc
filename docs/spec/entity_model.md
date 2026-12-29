# Entity Model

Elaboration artifact, derived from [requirements.md](requirements.md).

This is not a database schema. The entities are the things the specs talk
about: flags, the policy resolved from them, the evaluation context, and where
the decision is enforced. Attribute tables use AIUP's closed data-type and
validation vocabulary. Things AIUP's entity format has no place for are added
after the entities as **reference data**: the concrete flags, the hard
floors, the evaluation-context contract, the enforcement points, what the
extensions write onto spans, and their configuration. Those tables are the
contract the code is checked against.

## Entity Relationship Diagram

```mermaid
erDiagram
    FLAG ||--|{ FLAG_VARIANT : "offers"
    FLAG ||--o| TARGETING_RULE : "is targeted by"
    TARGETING_RULE }o--o{ CONTEXT_KEY : "reads"
    FLAG_PRESET ||--|{ FLAG : "sets"
    TELEMETRY_POLICY }o--|{ FLAG : "is resolved from"
    SERVICE ||--|| ENFORCEMENT_POINT : "is enforced by"
    SERVICE ||--o{ ERROR_RATE_SAMPLE : "measures"
    EVALUATION_CONTEXT }o--|{ CONTEXT_KEY : "contains"
    EVALUATION_CONTEXT }o--o| ERROR_RATE_SAMPLE : "includes"
    ENFORCEMENT_POINT ||--o{ SPAN_DECISION : "makes"
    SPAN_DECISION }o--|| EVALUATION_CONTEXT : "is evaluated with"
    SPAN_DECISION }o--|| TELEMETRY_POLICY : "applies"
    LOOP ||--|{ SERVICE : "observes"
    SERVICE ||--|{ INSTANCE : "runs as"
    INSTANCE ||--o{ HICCUP : "shows"
    INSTANCE ||--o{ INDICATOR : "is described by"
    SERVICE ||--o{ INCIDENT : "suffers"
    INCIDENT ||--o{ ADJUSTMENT : "motivates"
    SERVICE }|--o{ ADJUSTMENT : "is raised by"
    ADJUSTMENT ||--o| REQUEST : "may need"
    FINDING ||--o{ MITIGATION : "justifies"
    MITIGATION ||--|| REQUEST : "needs"
    FAILURE }o--o{ INCIDENT : "causes"
    INCIDENT ||--o{ FINDING : "is explained by"
```

### FLAG

An OpenFeature flag served by flagd from `src/flagd/flagd.json`.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| key | Flag key as used by the SDKs | String | 100 | Not Null, Unique |
| valueType | Type of the variant values | String | 10 | Not Null, Values: boolean, string, number |
| defaultVariant | Variant served when no targeting rule matches | String | 50 | Not Null |
| state | flagd flag state | String | 10 | Not Null, Values: ENABLED, DISABLED |
| description | One-line purpose | String | 500 | Optional |
| consumer | Who evaluates it | String | 20 | Not Null, Values: extension, application |

### FLAG_VARIANT

One named value of a flag.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| flagKey | Owning flag | String | 100 | Not Null, Foreign Key (FLAG.key) |
| name | Variant name in `flagd.json` | String | 50 | Not Null |
| value | Variant value, serialized | String | 100 | Not Null |

**Constraints:** (flagKey, name) unique.

### TARGETING_RULE

The flagd JsonLogic `targeting` block of a flag. Its presence switches the
extensions from the static fast path to per-span evaluation (NFR-003), or in
Python to a per-tracer decision when the rule is tracer-scoped.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| flagKey | Flag the rule belongs to | String | 100 | Not Null, Foreign Key (FLAG.key) |
| expression | JsonLogic expression returning a variant name | String | 4000 | Not Null |
| tracerScoped | Every key the rule can read is present on the tracer (resource and scope keys), so Python decides once per tracer (OTelFeature/poc#12). Keys named in `missing`/`missing_some` count as read. `false` when the rule reads span keys, `targetingKey` (also implicit in `fractional`), `otelfeature.*`, a computed `var` path, or the provider's rules can't be read; also forced `false` while an OpenFeature global or transaction context, or API-level hooks, are set | Boolean | 1 | Not Null |

### FLAG_PRESET

A named, complete `flagd.json` for one stage state (OTelFeature/poc#26).

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| name | Preset name, also the file name in `src/flagd/presets/` | String | 50 | Not Null, Unique |
| scriptBeat | Talk beat the preset belongs to | String | 100 | Not Null |
| schemaValid | Validates against `https://flagd.dev/schema/v0/flags.json` | Boolean | 1 | Not Null |
| metadata.preset | The preset's own name in the flag-set `metadata`; flagd merges it into the metadata of every OFREP answer, so a flip can be confirmed without an extra flag (OTelFeature/poc#91) | String | 50 | Not Null, equals `name` |

**Presets are cumulative** (Simon, 2026-10-16, OTelFeature/poc#26, PR
OTelFeature/poc#41). Each Demo 2 and Demo 3 preset keeps the rules of the
preset before it, so a later beat never brings back what an earlier beat
dropped: `03-semconv-rules`, `03a-weather-boost` and `03b-incident` keep
`02-quiet-noise`'s `telemetryLevel=IO`, and `03a-weather-boost` and
`03b-incident` keep `03-semconv-rules`'s `recordSpan` rules (Demo 2 cuts by
span kind, Demo 3 by semconv rules: Simon, 2026-11-03, OTelFeature/poc#110,
UC-002 BR-009). Stage order: `00-baseline` →
`01-otel-off` → `02-quiet-noise` → `03-semconv-rules` → `03a-weather-boost`
→ `03b-incident`. `01-otel-off` is the exception: it is the baseline with
`otelEnabled` off. `00-baseline` is identical to `flagd.json`. See UC-008
BR-006.

| Preset | Adds to the previous preset | Script beat |
|---|---|---|
| `00-baseline` | nothing; no targeting, stock OTel behaviour | reset |
| `01-otel-off` | `otelEnabled` → `off` (on top of the baseline) | Demo 1 |
| `02-quiet-noise` | `telemetryLevel` → `io`: no `INTERNAL` spans, children re-attach to the real parent; `recordSpan` stays `on` without targeting (OTelFeature/poc#110) | Demo 2, UC-002 steps 1 to 4 |
| `03-semconv-rules` | `recordSpan` off for `geocode` `SERVER` spans on `url.path=/health` and for `weather` spans with `otel.scope.name=io.opentelemetry.jdbc` (in `02-quiet-noise` until OTelFeature/poc#110); `traceSampleRatio` 0.1 for production, 1.0 otherwise | Demo 3, UC-002 steps 5 and 6, UC-004 step 6 |
| `03a-weather-boost` | `traceSampleRatio` 0.5 for `weather` in production (the rest stays 0.1) | Demo 3, UC-004 step 7 |
| `03b-incident` | `weatherUpstreamFailure` → `incident` (OTelFeature/poc#28, PR OTelFeature/poc#42), and the control-loop rule first in `traceSampleRatio`: 1.0 when `otelfeature.http.server.error_rate` > 0.05, else `03a-weather-boost`'s rules (UC-005, OTelFeature/poc#29, PR OTelFeature/poc#56). Decided by Simon, 2026-10-16: the rule is in this preset only; going back to `03a-weather-boost` removes the fault and the rule, so `weather` is back at 0.5 at once (OQ-14) | Demo 3 incident; going back to `03a-weather-boost` ends it |

### TELEMETRY_POLICY

The single value an enforcement point reads per decision (OTelFeature/poc#9).
Every field defaults to the value derived from the startup env vars, so a
missing or broken flag means stock OTel behaviour (NFR-001). Env-var hard
floors (C-011) cap every field: a flag can only reduce telemetry.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| enabled | Spans are created at all. `false` when `OTEL_SDK_DISABLED=true` (hard floor), `otelEnabled=false` or `telemetryLevel=OFF` (D2) | Boolean | 1 | Not Null |
| suppressInternal | `INTERNAL` spans are dropped. `true` when `telemetryLevel=IO` | Boolean | 1 | Not Null |
| recordSpan | This span is recorded. From the per-span flag `recordSpan`; not evaluated while `enabled=false` | Boolean | 1 | Not Null |
| sampleRatio | Trace-root sample ratio from `traceSampleRatio`; read for trace roots only | Decimal | 5,4 | Not Null, Min: 0.0, Max: 1.0 |
| static | All flags read resolved with reason `STATIC` (or are missing), so the policy is cached for the process | Boolean | 1 | Not Null |

### SERVICE

One or more instances of an instrumented application, identified by their OTel resource. Each instance is one INSTANCE.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| serviceName | `service.name` | String | 100 | Not Null |
| serviceNamespace | `service.namespace` | String | 100 | Optional |
| serviceVersion | `service.version` | String | 50 | Optional |
| deploymentEnvironment | `deployment.environment.name`, set by the service, not the collector (OTelFeature/poc#25) | String | 20 | Optional, Values: production, staging |
| language | `telemetry.sdk.language` | String | 10 | Not Null, Values: python, java |

**Constraints:** (serviceName, deploymentEnvironment) unique.

**Request paths in the demo stack.** The load generator calls `POST /geocode`
and `POST /weather` directly, so each service is the entry point (trace root)
of those traces and decides their sampling itself. The cross-service path
(FR-026, OTelFeature/poc#59) is `geocode`'s `POST /forecast` (same body as
`POST /geocode`): it resolves the coordinates, then calls `weather`'s
`POST /weather` over HTTP with the trace context propagated, and answers
with both results (404 for an unknown location, like `/geocode`). There `geocode` is the entry point and `weather` follows
the parent's decision (UC-004 BR-003). A failing or unreachable `weather` call makes
the `/forecast` request fail too (HTTP 502), so it counts as a `geocode` error.
The load generator calls `/forecast` once every 15 s per k6 instance
(`FORECAST_INTERVAL_SECONDS`), so any 10 s error-rate interval holds at most
one of them, among about 36 `geocode` requests: even when it fails,
`geocode`'s error rate stays near 3%, under the 5% threshold (UC-005 A7). A
10 s period could, with latency jitter, put two into one interval (2 of 37 is
5.4%). Each `geocode` instance
calls its own environment's `weather` (`WEATHER_URL`).

### ENFORCEMENT_POINT

Where a service applies the policy to a span. See the reference table below.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| name | Enforcement point name | String | 50 | Not Null, Unique |
| language | Extension language | String | 10 | Not Null, Values: python, java |
| decidesAt | When the decision is taken | String | 20 | Not Null, Values: before-create, on-start |
| savesServiceCpu | Dropped spans are never created or populated | Boolean | 1 | Not Null |
| mode | Value of `OTELFEATURE_ENFORCEMENT` that selects it (Java only) | String | 10 | Optional, Values: sampler, processor |

### EVALUATION_CONTEXT

What a targeting rule sees for one decision. Built only when the policy is not
static (NFR-003). Resource keys and the error rate form a pre-built base
context; scope and span keys are merged per span.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| targetingKey | Trace id, hex, so `fractional` buckets a trace the same in every service | String | 32 | Not Null, Format: 32 lower-case hex characters |
| shape | How dotted semconv names are represented (OQ-2, OTelFeature/poc#22) | String | 10 | Not Null, Values: nested (decided, OTelFeature/poc#22) |

### CONTEXT_KEY

One key of the evaluation-context contract.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| name | Semconv attribute name | String | 100 | Not Null, Unique |
| source | Where the value comes from | String | 20 | Not Null, Values: resource, scope, span-start, metric, trace |
| dataType | Value type | String | 10 | Not Null, Values: string, number |
| knownAtStart | Available when the span starts (C-003) | Boolean | 1 | Not Null |

### ERROR_RATE_SAMPLE

One collection of the in-process delta metric reader (FR-011, decision D5).

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| serviceName | Service that recorded the metric | String | 100 | Not Null |
| collectedAt | Collection time | DateTime | | Not Null |
| totalCount | Sum of `http.server.request.duration` point counts in the interval | Long | 19 | Not Null, Min: 0, Max: 9223372036854775807 |
| errorCount | Sum of counts of points with `error.type` set (Python fallback without the stable opt-in: `http.status_code >= 500`; with `http/dup` only the stable metric counts) | Long | 19 | Not Null, Min: 0, Max: 9223372036854775807 |
| errorRate | errorCount / totalCount; absent when totalCount is below `OTELFEATURE_ERROR_RATE_MIN_REQUESTS` (default 10), even when every request failed | Decimal | 5,4 | Optional, Min: 0.0, Max: 1.0 |

### SPAN_DECISION

The outcome for one span start.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| outcome | What happens to the span. DROP: not sampled, takes the subtree, downstream gets `sampled=0`. SUPPRESS: only this span is left out; children attach to the real parent and the trace stays sampled | String | 10 | Not Null, Values: RECORD, DROP, SUPPRESS, DELEGATE |
| spanKind | Kind of the span asked about | String | 10 | Not Null, Values: server, client, producer, consumer, internal |
| isRoot | Span has no valid parent, **or** it is an incoming request span (`SERVER`/`CONSUMER`) whose parent is remote | Boolean | 1 | Not Null |

Nothing about the decision is written onto the span (FR-014).

### LOOP

The agentic loop of the running demo stack. There is one.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| enabled | Whether the agent may adjust; false after the operator stopped the loop | Boolean | 1 | Not Null |

### INSTANCE

One running process of a service.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| instanceId | `service.instance.id` | String | 200 | Not Null, Unique |
| version | `service.version` | String | 50 | Optional |
| lastSeen | When its telemetry last arrived | DateTime | - | Not Null |

### INDICATOR

One derived value for an instance over 10 seconds. The value for a service is computed from the requests of all its instances, never as an average of their rates.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| kind | What is measured | String | 20 | Not Null, Values: requestRate, errorRate, latencyP95, telemetryRate |
| value | The value | Decimal | 12,4 | Not Null, Min: 0 |
| periodEnd | End of the 10 seconds | DateTime | - | Not Null |

### INCIDENT

A period in which a service behaves outside its normal range.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| openedAt | When it was detected | DateTime | - | Not Null |
| subsidedAt | When all indicators had been normal long enough | DateTime | - | Optional |
| indicator | The indicator that opened it | String | 20 | Not Null, Values: requestRate, errorRate, latencyP95 |
| peak | The value furthest from normal | Decimal | 12,4 | Not Null, Min: 0 |

### HICCUP

A deviation that ended before an adjustment could take effect.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| at | When it was seen | DateTime | - | Not Null |
| indicator | What deviated | String | 20 | Not Null, Values: requestRate, errorRate, latencyP95 |
| size | The value furthest from normal | Decimal | 12,4 | Not Null, Min: 0 |
| failedRequests | How many requests failed | Integer | 10 | Not Null, Min: 0 |

### ADJUSTMENT

A temporary step down the ladder for a scope.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| rung | How far down the ladder | String | 20 | Not Null, Values: sampling, spans, details, logs |
| scope | Where it applies | String | 20 | Not Null, Values: all, service, instance, serviceAndParent, route |
| route | The route, for that scope only | String | 200 | Optional |
| reason | Why, in the agent's words | String | 500 | Not Null |
| condition | For a trap: what an instance has to meet | String | 200 | Optional |
| startsAt | When it was written | DateTime | - | Not Null |
| expiresAt | When it ends by itself | DateTime | - | Not Null |
| state | Where it stands | String | 20 | Not Null, Values: active, waiting, removed, replaced, expired, refused |

### REQUEST

An adjustment or a mitigation that waits for the operator.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| exceeds | The limit that made it a request; empty for a mitigation | String | 50 | Optional |
| answer | The operator's answer | String | 10 | Optional, Values: approved, declined, lapsed |

### MITIGATION

A flag switched to end a failure: a flag switched back by the agent, or a mitigation flag approved by the operator.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| flagKey | The mitigation flag | String | 100 | Not Null |
| variant | The variant it serves while active | String | 50 | Not Null |
| appliedAt | When it was switched | DateTime | - | Not Null |
| effect | What the indicators showed afterwards | String | 20 | Not Null, Values: pending, helped, noEffect, worse |
| endedAt | When it was undone | DateTime | - | Optional |

### FAILURE

A problem in the demo stack. The chaos switcher knows it, and the observer learns it only when the operator reveals it.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| kind | Entry of the [failure catalog](#failure-catalog) | String | 50 | Not Null |
| source | How it is caused | String | 20 | Not Null, Values: connection, failureFlag, badRelease |
| startedAt | When it was induced | DateTime | - | Not Null |
| endedAt | When it was undone | DateTime | - | Optional |
| seed | Makes a random choice repeatable in rehearsal | Integer | 10 | Not Null |

### FINDING

What the agent concludes about an incident.

| Attribute | Description | Data Type | Length/Precision | Validation Rules |
|---|---|---|---|---|
| cause | The likely cause, or that none was found | String | 1000 | Not Null |
| evidence | The indicators, spans and events it rests on | String | 10000 | Not Null |
| rung | The deepest rung that was needed | String | 20 | Not Null, Values: metrics, lean, sampling, spans, details, logs |
| neededAdjustment | Whether the evidence was visible only because of an adjustment | Boolean | 1 | Not Null |

## Reference data

### Flags

| Key | Type | Variants | Default | Consumer | Status | Issue |
|---|---|---|---|---|---|---|
| `otelEnabled` | boolean | `on`=true, `off`=false | `on` | extension | released (otelfeature-instrument v0.3.0, otelfeature-java-extension v0.4.0): Python OTelFeature/otelfeature-instrument#10, Java OTelFeature/otelfeature-java-extension#24; in `flagd.json` since PR OTelFeature/poc#41 (merged) | OTelFeature/poc#8 |
| `telemetryLevel` | string | `full`=FULL, `io`=IO, `off`=OFF | `full` | extension | FULL/IO/OFF released (OFF since otelfeature-instrument v0.3.0, otelfeature-java-extension v0.4.0: Python #10, Java #24); `io` is Demo 2 (`02-quiet-noise`, OTelFeature/poc#110) | OTelFeature/poc#8 |
| `recordSpan` | boolean | `on`=true, `off`=false | `on` | extension | released (v0.3.0 / v0.4.0): Python OTelFeature/otelfeature-instrument#18, Java OTelFeature/otelfeature-java-extension#29 (landed via #33); carries the drop rules, Demo 3 since OTelFeature/poc#110 (OQ-8) | OTelFeature/otelfeature-instrument#14, OTelFeature/otelfeature-java-extension#27 |
| `traceSampleRatio` | number | `all`=1.0, `half`=0.5 (PR OTelFeature/poc#56, merged), `tenth`=0.1, `none`=0.0 | `all` | extension | released (v0.3.0 / v0.4.0): Python OTelFeature/otelfeature-instrument#13, Java OTelFeature/otelfeature-java-extension#30 (landed via #33); in `flagd.json` since PR OTelFeature/poc#41 (merged) | OTelFeature/poc#10 |
| `weatherUpstreamFailure` | number | `none`=0.0, `incident`=0.5 (UC-006 BR-003), `outage`=1.0 (e2e) | `none` | application (`weather`) | merged (OTelFeature/poc#42) | OTelFeature/poc#28 |
| `geocodeUpstreamFailure` | number | e2e only: `none`=0.0, `outage`=1.0 | `none` (not in the stage presets; missing resolves to 0.0) | application (`geocode`) | OTelFeature/poc#80 | OTelFeature/poc#80 |
| `signalsEnabled` | object | per signal | all on | extension | deferred, out of scope (OTelFeature/poc#11 closed as not planned) | OTelFeature/poc#11 |

The variant names in this table are the ones `src/flagd/flagd.json` and the
presets use (PR OTelFeature/poc#41, `weatherUpstreamFailure` in PR
OTelFeature/poc#42, both merged).

Flag keys can be overridden by env var; see [Configuration](#configuration).

### Flag file reload

flagd (v0.17, `--uri file:`, polling `fileinfo` watcher) and the Python
provider's file watcher reload a flag file **only when its mtime strictly
increases**. Linux file timestamps are coarse, so a rewrite within the same
tick keeps the old mtime and is silently ignored for good. Measured on PR
OTelFeature/poc#41: two plain `cp`s in a row lost the second flip.

Every writer of a watched flag file therefore:

1. **Bumps the mtime.** It leaves the file with an mtime strictly newer than
   before. Stage tooling (`make flag`, `make demo-reset` and the `flag`
   compose service, `docker compose run --rm flag <preset>`) goes through
   `src/flagd/apply-preset.sh`: write a temp file, set its mtime to
   `max(old, now) + 1 s`, rename it over the target (atomic, so no reader
   sees a half-written file). Test helpers do the same in their language; the
   Python fix: if the mtime did not increase after the write, `os.utime` it
   to the old mtime + 10 ms.
2. **Confirms the new value** before it counts spans: it polls flagd over
   OFREP (port 8016) until flagd serves the new value (the e2e suite adds a
   per-write revision flag for this), with a timeout that fails the run. OFREP
   only verifies the served value; the services evaluate in process (C-002).
   The `flag` compose service confirms a preset by its own name: it polls
   OFREP until the answer's metadata carries `preset` = the preset it wrote
   (FLAG_PRESET `metadata.preset`), and exits non-zero after
   `FLAG_CONFIRM_TIMEOUT` seconds. `make flag` only writes; it counts no
   spans and does not confirm.

This applies to the preset scripts, `make demo-reset`, the extension tests
that rewrite flag files, and the e2e flag-flip helper (NFR-004, TC-006).

### Flagsmith mode

Opt-in (FR-027, UC-008 A4, Simon, 2026-11-03). The flags are authored in one
Flagsmith environment; the Flagsmith proxy (`src/flagsmith-proxy`, Flagsmith's
Edge Proxy with a flagd endpoint added) translates its environment document
into a flagd flag set; flagd polls the proxy instead of reading
`flagd.json`, and both services still sync from flagd (C-002). The preset
files stay the source of the demo states (UC-008 BR-010):
`src/flagsmith-proxy/demo.json` maps them onto Flagsmith.

```text
Flagsmith CLI ──writes──> Flagsmith ──real-time event──> Flagsmith proxy ──HTTP, 1 s──> flagd ──gRPC sync──> services
                              ▲                               │
                              └──── environment document ─────┘  (once per event; fallback poll 60 s)
```

**Features.** One Flagsmith feature per flag, same key. Every flag's
variants, metadata and `state` come from `00-baseline.json`; Flagsmith
supplies only which variant is served, and for a gated flag whether its
rules apply (UC-008 BR-014, Simon, 2026-11-04).

| Flag | Gated | Switch (the feature's enabled state) | Value in Flagsmith | Seeded as |
|---|---|---|---|---|
| `otelEnabled` | no | the variant: on = `on`, off = `off` | none | on |
| `telemetryLevel` | no | on; off serves `state: DISABLED` | `FULL`, `IO` or `OFF` | on, `FULL` |
| `recordSpan` | yes | the gate: off = as in `00-baseline.json` (`on`, no targeting); on = `on` with its switched-on overrides | none | off |
| `traceSampleRatio` | yes | the gate: off = as in `00-baseline.json` (`all`, no targeting); on = its value with its switched-on overrides | a decimal string (`1.0`), one of the variant values | off, `1.0` |
| `weatherUpstreamFailure` | yes | the gate: off = as in `00-baseline.json` (`none`); on = its value | a decimal string (`0.5`), one of the variant values | off, `0.5` (so switching it on is the incident) |

A non-boolean feature that is not gated and is switched off is served with
`state: DISABLED`, so the services fall back to their defaults (NFR-001).
Features that are no flag of the presets (such as `demoPreset`, which
earlier versions wrote) are not translated and never cause a rejection. A
flag missing in Flagsmith is served as in `00-baseline.json`.

**Preset name.** The flag set's `metadata.preset` is the name of the preset
file whose flags it equals (they all differ), checked in stage order, and
`custom` when it equals none (UC-008 BR-010).

This is not how Flagsmith itself evaluates the environment: there, an
override applies even when it or the environment default is switched off,
and a boolean override serves its own switch.
The Flagsmith UI's own evaluation (an identity's flags) can therefore
disagree with flagd; what flagd serves is the translation's (UC-008
BR-014).

**Segments** (created once by the seed command). Each is feature-specific:
it belongs to the one flag whose overrides use it (`segment create
--feature`), so the Flagsmith UI shows it only on that flag, and no other
feature can override it (UC-008 BR-014, Simon, 2026-11-04). Each is a
Flagsmith rule tree of one `ALL` rule with one condition per sub-rule, the
shape the Flagsmith UI builds:

| Segment | Feature | Conditions (all must hold) |
|---|---|---|
| `skip-geocode-health` | `recordSpan` | `service.name` = `geocode`, `span.kind` = `server`, `url.path` = `/health` |
| `skip-weather-jdbc` | `recordSpan` | `service.name` = `weather`, `otel.scope.name` = `io.opentelemetry.jdbc` |
| `high-error-rate` | `traceSampleRatio` | `otelfeature.http.server.error_rate` > `0.05` |
| `production-weather` | `traceSampleRatio` | `deployment.environment.name` = `production`, `service.name` = `weather` |
| `production` | `traceSampleRatio` | `deployment.environment.name` = `production` |

The two `recordSpan` segments are named after what their override does
there, `skip-`, since they belong to that flag only (Simon, 2026-11-04); a
project seeded with the earlier names `geocode-health` and `weather-jdbc`
renames them in the Flagsmith UI, which keeps their overrides.

A project-wide segment of the same name (from an earlier seed) is not
converted: the seed command stops and names it, and the operator deletes it
in the Flagsmith UI before seeding again.

**Segment overrides** in priority order (first match wins). The seed command
creates all of them, switched off, and they stay (UC-008 BR-014). An
override applies only while it is switched on; switched off, flagd does not
get its rule. A boolean flag's override (`recordSpan`) then serves the
flag's other variant than the default it serves (`off` for `recordSpan`), a non-boolean flag's
(`traceSampleRatio`) its value. A preset command sets
each switch and value; it creates or deletes an override only to repair
the environment: it recreates a missing one, restores the order, and
deletes overrides of a demo flag that are not in this table (added by hand
in the Flagsmith UI). It counts as applied only once the proxy's flag
set equals the preset file and flagd serves it; if the environment document
it diffed against was stale, it writes every value again (UC-008 BR-011).

| Flag | Priority | Segment | Serves | Applies in |
|---|---|---|---|---|
| `recordSpan` | 0 | `skip-geocode-health` | `off` | `03-semconv-rules`, `03a-weather-boost`, `03b-incident` (`recordSpan` on) |
| `recordSpan` | 1 | `skip-weather-jdbc` | `off` | `03-semconv-rules`, `03a-weather-boost`, `03b-incident` (`recordSpan` on) |
| `traceSampleRatio` | 0 | `high-error-rate` | `all` (1.0) | `03b-incident` |
| `traceSampleRatio` | 1 | `production-weather` | `half` (0.5) | `03a-weather-boost`, `03b-incident` |
| `traceSampleRatio` | 2 | `production` | `tenth` (0.1) | `03-semconv-rules`, `03a-weather-boost`, `03b-incident` |

**Beats as switches** (UC-008 A4 step 3), from the state before:

| Preset | Switch in the Flagsmith UI |
|---|---|
| `00-baseline` | everything as seeded |
| `01-otel-off` | `otelEnabled` off |
| `02-quiet-noise` | `otelEnabled` on, `telemetryLevel` = `IO` |
| `03-semconv-rules` | `recordSpan` on with its `skip-geocode-health` and `skip-weather-jdbc` overrides on, `traceSampleRatio` on with its `production` override on |
| `03a-weather-boost` | the `production-weather` override on |
| `03b-incident` | the `high-error-rate` override on, `weatherUpstreamFailure` on |
| back to `03a-weather-boost` | the `high-error-rate` override off, `weatherUpstreamFailure` off |

**Translation** (UC-008 BR-010). A gated flag that is switched off is the
baseline flag; otherwise a flag's applying overrides become one flagd
`if` chain in priority order, ending in the default variant; consecutive
overrides that serve the same variant are joined with `or`. A segment's
rules become JsonLogic: `ALL` → `and`, `ANY` → `or`, `NONE` → `!` of `or`,
an `and` or `or` of one element is that element, and nested ones of the
same kind are flattened. Conditions: `EQUAL` → `==` and `NOT_EQUAL` → `!=`
with the value as a string (Flagsmith casts the value to the attribute's type, JsonLogic does not, so an `EQUAL` on a boolean or number attribute does not match; the presets compare strings only); `GREATER_THAN`, `GREATER_THAN_INCLUSIVE`,
`LESS_THAN`, `LESS_THAN_INCLUSIVE` → `>`, `>=`, `<`, `<=` with the value as a
number. The property is the JsonLogic `var`, so dotted semconv keys resolve
as in the flag files (FR-005). An environment with any other operator, a
value that is not a variant of its flag, or a percentage split
(multivariate feature state) is rejected as a whole: the proxy logs why
and keeps the last flag set it translated (UC-008 A5). A switched-off
override is no rejection; it just does not apply.

**Configuration** (`compose.flagsmith.yaml`):

| Variable | Default | Meaning |
|---|---|---|
| `FLAGSMITH_SERVER_KEY` | none, required | Server-side environment key (`ser.…`). Only the proxy and the preset command use it, to fetch the environment document; it never appears in flagd's configuration |
| `FLAGSMITH_CLIENT_KEY` | none, required | Client-side key of the same environment: names its real-time stream, is the CLI's `FLAGSMITH_ENVIRONMENT`, and is the bearer token flagd presents to the proxy (it is in flagd's command line, so it must be a key that may be seen) |
| `FLAGSMITH_API_KEY` | none, for the preset command | Flagsmith Admin API key the CLI writes with |
| `FLAGSMITH_PROJECT` | none, for the preset command | Flagsmith project, by id or name |
| `FLAGSMITH_EDGE_API_URL` | `https://edge.api.flagsmith.com/api/v1` | Where the proxy and the preset command fetch the environment document (the Edge Proxy's `API_URL`). Not `FLAGSMITH_API_URL`: the CLI reads that as its Admin API URL |
| `FLAGSMITH_REALTIME_URL` | `https://realtime.flagsmith.com/` | Flagsmith's real-time stream; empty switches the stream off and leaves only the poll |
| `FLAGSMITH_POLL_SECONDS` | `60` | The proxy's fallback poll of the environment document |
| `FLAG_CONFIRM_TIMEOUT` | `10` | Seconds the preset command waits for flagd to serve the preset |

### Policy field resolution

| Field | From flags | Startup default (flag missing or broken) |
|---|---|---|
| `enabled` | `otelEnabled != false` and `telemetryLevel != OFF`, unless the hard floor applies | `true`; `false` when `OTEL_SDK_DISABLED=true`, and then no flag can make it `true` |
| `suppressInternal` | `telemetryLevel == IO` | `false` |
| `recordSpan` | `recordSpan` flag, per span; only read while `enabled` | `true` |
| `sampleRatio` | `traceSampleRatio`; above 1.0 clamped to 1.0; negative, NaN, infinity or non-numeric falls back, logged once per state change (NFR-001); trace roots only | From `OTEL_TRACES_SAMPLER` / `OTEL_TRACES_SAMPLER_ARG`, parsed like the SDK: the ratio for `traceidratio`/`parentbased_traceidratio`, 0.0 for `always_off`/`parentbased_always_off`, else 1.0. Python: an unknown name falls back to 1.0 with a warning (C-012) |

Precedence: hard floors > `otelEnabled`/`telemetryLevel=OFF` > `recordSpan` >
`traceSampleRatio`. A lower level never re-enables what a higher one turned
off. Unknown `telemetryLevel` values resolve to `FULL` (existing behaviour,
kept).

### Hard floors

Flags only reduce telemetry. They never enable what an env var switched off
(C-011).

| Env var | Effect | Can a flag override it? | Can a sampled parent override it? |
|---|---|---|---|
| `OTEL_SDK_DISABLED=true` | No spans. Java: autoconfigure still calls the customizer, which installs nothing (no sampler, no processor, no flagd connection). Python: the policy is fixed at `enabled=false` | no | no |
| `OTEL_TRACES_SAMPLER=always_off` | Nothing is sampled; `traceSampleRatio=1.0` has no effect | no | no |
| `OTEL_TRACES_SAMPLER=parentbased_always_off` | Standard meaning: no trace starts sampled in this service; sampled parents are followed | no (for roots) | yes, as the standard sampler does |

### Evaluation-context contract

Shape: **nested by dot segment**, `service.name` → `{"service": {"name": ...}}`.
Flat dotted keys never match in any of flagd's evaluators (OTelFeature/poc#22,
OQ-2 resolved). Collision rules:

- **Leaf/prefix collision** (`db.system` and `db.system.name`): the namespace
  wins, the leaf value is left out.
- **Extension-provided keys win** over a clashing span start attribute:
  resource keys, `span.kind`, `otel.scope.*`.
- **`otelfeature.*` is reserved.** Span attributes in that namespace are
  ignored, so a span cannot fake the error rate.
- **`targetingKey`** is the trace id.

| Key | Source | Type | Known at start | Notes |
|---|---|---|---|---|
| `targetingKey` | trace | string | yes | Trace id (hex). Python roots: the id must exist before evaluation and be kept by the span. `fractional` on it is the only bucketing that agrees across languages; the plain ratio uses each SDK's own formula (UC-004 BR-008) |
| `service.name` | resource | string | yes | |
| `service.namespace` | resource | string | yes | |
| `service.version` | resource | string | yes | |
| `deployment.environment.name` | resource | string | yes | Must be set by the service (OTelFeature/poc#25) |
| `telemetry.sdk.language` | resource | string | yes | |
| `otel.scope.name` | scope | string | yes | Python: `instrumenting_module_name`; Java: `InstrumentationScopeInfo` name |
| `otel.scope.version` | scope | string | yes | |
| `span.kind` | span-start | string | yes | Lower-case semconv value |
| `span.name` | span-start | string | yes | |
| `url.path` | span-start | string | if set | Use instead of `http.route` (D6) |
| `http.request.method` | span-start | string | if set | |
| `server.address` | span-start | string | if set | |
| `db.system.name` | span-start | string | if set | Marks DB client leaf spans |
| `db.operation.name` | span-start | string | if set | |
| `rpc.service` | span-start | string | if set | |
| `otelfeature.http.server.error_rate` | metric | number | yes | Extension-owned. Absent when the last interval had fewer than `OTELFEATURE_ERROR_RATE_MIN_REQUESTS` requests (FR-011), and always absent with `OTEL_METRICS_EXPORTER=none` (FR-024); lags one to two intervals (NFR-014) |
| `http.route` | span-end | - | **no** | Not available; do not write rules on it |
| `http.response.status_code` | span-end | - | **no** | Not available; do not write rules on it |

### Enforcement points

| Name | Language | Decides at | Saves service CPU | Can drop | State |
|---|---|---|---|---|---|
| Tracer wrapper (`_VerbosityAwareTracer`) | python | before-create | yes | Non-root: suppresses just this span, children attach to the real parent. Root (incl. remote-parent `SERVER`/`CONSUMER`): returns a non-recording span with a valid, non-sampled context, so the request is dropped in this service and downstream gets `sampled=0` | INTERNAL under `IO`, `OFF` and `recordSpan` released (v0.3.0 / v0.4.0) |
| Per-tracer decision (`_VerbosityAwareTracerProvider.get_tracer`) | python | before-create, once per tracer | yes | everything from one scope, when the rule is tracer-scoped (see TARGETING_RULE) | released in v0.3.0 (OTelFeature/otelfeature-instrument#17, OTelFeature/poc#12) |
| Python sampler (`ParentBased(root=flag ratio)`) | python | before-create | yes | trace roots by ratio; children parent-based | released in v0.3.0 (OTelFeature/otelfeature-instrument#13, OTelFeature/poc#10) |
| `FilteringSpanProcessor` + `ReparentingSpanExporter` | java | on-start (span already created) | no (saves batching, serialization, export) | any kind, suppressed at `onStart`; children re-parented | INTERNAL under `IO`, `OFF` and `recordSpan` released (v0.3.0 / v0.4.0) |
| `FlagAwareSampler` | java | before-create | yes | `DROP` for roots (incl. remote-parent entry spans) and non-propagating leaves (DB client spans, `db.system.name`); ratio on trace roots | released in v0.4.0, via landing PR OTelFeature/otelfeature-java-extension#33 (#26 for java#21, #29 for java#27, #30 for the ratio, OTelFeature/poc#10) |

Java mode is chosen with `OTELFEATURE_ENFORCEMENT=processor|sampler`, default
`processor`, which is also the mode for the talk (D3, decided 2026-10-16 from the OTelFeature/poc#27 measurements, OQ-1). In sampler mode, the
processor still enforces mid-trace `INTERNAL` suppression (`IO`), `recordSpan`
for spans that propagate mid-trace, and rules the sampler can't see (a
`Sampler` is not told the instrumentation scope, so a rule on
`otel.scope.name` is enforced by the processor). The sampler is installed in
both modes because only a sampler can apply `traceSampleRatio`; in processor
mode it applies only the ratio.

Known Java edge, documented, not fixed: with a non-parent-based sampler (for
example `OTEL_TRACES_SAMPLER=always_on`), children of a root dropped by
`recordSpan` are sampled as orphans (OTelFeature/otelfeature-java-extension#27).

### What the extensions write onto spans

Nothing (FR-014). Recording flag evaluations is the OpenFeature OpenTelemetry
hook's job, registered by whoever wants it, typically the application for its
own flags (OTelFeature/poc#30).

| Item | Written by the extension? |
|---|---|
| `feature_flag.*` attributes or events | no; only via the opt-in hook below |
| `otelfeature.sample_ratio` | no |
| tracestate `ot=th` (sampling threshold) | no |
| Hook events for the extension's own evaluations | only with `OTELFEATURE_OPENFEATURE_TRACING_HOOK=true` (never default); evaluation exceptions are excluded. Python: `feature_flag.evaluation` (current names); Java (OTelFeature/otelfeature-java-extension#39, released in v0.5.0): event `feature_flag` with the semconv 1.28 names (UC-007 BR-004) |

Caveat of the opt-in hook: it writes to the span that is current on the
thread at evaluation time, usually the **parent** of the span being decided.
So decisions for new roots started with no span current (including every
`traceSampleRatio` decision for an incoming request) and for dropped spans
record nothing (UC-007 BR-003).

### Configuration

| Env var | Default | Language | Meaning |
|---|---|---|---|
| `OTELFEATURE_ENFORCEMENT` | `processor` | java | `processor` or `sampler`; the talk uses `processor` (FR-008, D3, OQ-1) |
| `OTELFEATURE_FLAG_NAME` | `telemetryLevel` | java | Key of the level flag |
| `OTELFEATURE_ENABLED_FLAG_NAME` | `otelEnabled` | java | Key of the kill-switch flag |
| `OTELFEATURE_RECORD_SPAN_FLAG_NAME` | `recordSpan` | both | Key of the per-span drop flag |
| `OTELFEATURE_SAMPLE_RATIO_FLAG_NAME` | `traceSampleRatio` | java | Key of the ratio flag |
| `OTELFEATURE_ERROR_RATE_INTERVAL` | `10` | both | Seconds between error-rate collections |
| `OTELFEATURE_ERROR_RATE_MIN_REQUESTS` | `10` | both | Minimum requests per interval before a rate is published |
| `OTELFEATURE_OPENFEATURE_TRACING_HOOK` | `false` | both | `true` (case and surrounding whitespace ignored; anything else is off) records the extension's own evaluations through the OpenFeature OTel hook, attached only to the extension's own client. Java: OTelFeature/otelfeature-java-extension#39, released in v0.5.0 |
| `OTELFEATURE_FLAG_PROVIDER` | `flagd` | python | `none` lets the application manage OpenFeature (NFR-009) |
| `OTEL_SEMCONV_STABILITY_OPT_IN` | unset | python | Documented, not set by the extension (C-005) |
| `OTEL_METRICS_EXPORTER` | `otlp` | both | Honoured like the SDK (FR-024). `none`: no metrics SDK, so the error-rate reader is not registered, `otelfeature.http.server.error_rate` is absent and error-rate rules never match. Java: OTelFeature/otelfeature-java-extension#31; Python: OTelFeature/otelfeature-instrument#15 |
| `OTEL_TRACES_EXPORTER` | `otlp` | both | Honoured like the SDK (FR-025). `none`: nothing is exported; the tracer, the flag policy and context propagation keep working and the recording CPU cost remains. Java: SDK autoconfigure; Python: OTelFeature/otelfeature-instrument#19 |

Measurement harness (`make bench`, UC-003, TC-003):

| Variable | Default | Meaning |
|---|---|---|
| `BENCH_WARMUP` | `120` | Seconds of traffic before each measured window, after the run recreated `geocode`, `weather` and the load generator |
| `BENCH_SECONDS` | `240` | Length of each measured window |
| `BENCH_RATE` | `1` | Multiplies the load generator's business requests (`POST /geocode`, `POST /weather`) and health checks (`1` = the stage load); the `/forecast` path stays at one per 15 s. Demo 2 savings are quoted at `1`, because the share of health checks decides them |

Exporter values: only an exact `none` switches export off (case and
surrounding whitespace ignored). `none` mixed with other values logs a warning
and keeps exporting. Python exports any other value over OTLP/HTTP.

Python's other flag keys (`telemetryLevel`, `otelEnabled`,
`traceSampleRatio`) are fixed.

Java's error-rate settings follow the Python names
(OTelFeature/otelfeature-java-extension#22, released in v0.4.0 via
OTelFeature/otelfeature-java-extension#31 and landing PR #33). Java's tracing-hook
setting follows the Python name and semantics (OTelFeature/otelfeature-java-extension#39; released in v0.5.0).
It adds `dev.openfeature.contrib.hooks:otel` to the client of the extension's
isolated OpenFeature API, never to the application's. The extension still
writes nothing onto spans itself (FR-014;
OTelFeature/otelfeature-java-extension#23 was closed as not planned).

Demo stack (`compose.yaml`, NFR-017, OTelFeature/poc#91):

| Variable | Default | Meaning |
|---|---|---|
| `POC_IMAGE_TAG` | `main` | Tag of the prebuilt `geocode`, `weather` and `stub-apis` images that `docker compose pull` and `up` use: `main`, or a `sha-<short commit>` to pin exactly the images of one commit (for example the rehearsed ones). Ignored by the e2e suite, which builds its own images |
| `FLAG_CONFIRM_TIMEOUT` | `10` | Seconds the `flag` compose service waits for flagd to serve the preset it wrote before it fails |
| `OTEL_INSTRUMENTATION_COMMON_EXPERIMENTAL_CONTROLLER_TELEMETRY_ENABLED` | `true` (set for `weather` in `compose.yaml`; the Java agent's own default is `false`, and the setting is experimental) | Makes the Java agent create Spring MVC controller spans (`INTERNAL`), so `weather` has `INTERNAL` spans for `telemetryLevel=IO` to suppress in Demo 2 (C-015, UC-002 BR-010, A9; Simon, 2026-11-03) |
| `FLAGD_OFREP_URL` | `http://flagd:8016` | flagd's OFREP endpoint that the `flag` service and the e2e flag helper confirm a write against |
| `COMPOSE_FILE` | unset (`compose.yaml`) | Docker Compose's own setting. In a laptop's git-ignored `.env`, `compose.yaml:compose.dash0.yaml` turns on Dash0 for every `docker compose` command on that laptop (C-016). Commands that pass `-f` (the e2e suite, `make bench`) ignore it. `COMPOSE_PATH_SEPARATOR=:` keeps the `:` valid on native Windows |
| `DASH0_ENDPOINT` | none, required with `compose.dash0.yaml` | Dash0's OTLP/gRPC ingress, `ingress.<region>.aws.dash0.com:4317` |
| `DASH0_AUTHORIZATION_TOKEN` | none, required with `compose.dash0.yaml` | Dash0 auth token, sent as `Authorization: Bearer …`; only in the `.env`. It reaches the collector as the compose secret `dash0_token`, so `docker compose config` and `docker inspect` don't show it |
| `DASH0_DATASET` | `default` | Dash0 dataset the telemetry goes to |

### Prebuilt images

Published by `.github/workflows/images.yml` on every push to `main` and on
manual runs; pull requests build them for both platforms without pushing
(NFR-017, OTelFeature/poc#91).

| Image | Built from | Platforms | Tags | Pinned versions in the labels |
|---|---|---|---|---|
| `ghcr.io/otelfeature/poc-geocode` | `src/geocode` | `linux/amd64`, `linux/arm64` | `main`, `sha-<short>` | `io.github.otelfeature.instrument.version`: the `otelfeature-instrument` tag in `uv.lock` (C-006) |
| `ghcr.io/otelfeature/poc-weather` | `src/weather` | `linux/amd64`, `linux/arm64` | `main`, `sha-<short>` | `io.github.otelfeature.java-extension.version`: `OTELFEATURE_EXTENSION_VERSION` (C-006); `io.opentelemetry.javaagent.version`: `OTEL_AGENT_VERSION` |
| `ghcr.io/otelfeature/poc-stub-apis` | `src/stub-apis` | `linux/amd64`, `linux/arm64` | `main`, `sha-<short>` | none |
| `ghcr.io/otelfeature/poc-flagsmith-proxy` | `src/flagsmith-proxy/Dockerfile`, context `src` (it bakes in `src/flagd/presets`) | `linux/amd64`, `linux/arm64` | `main`, `sha-<short>` | `io.github.otelfeature.edge-proxy.version`, `io.github.otelfeature.flagsmith-cli.version`: the base image tags in the Dockerfile. Flagsmith mode only (FR-027, UC-008 A4) |

Every image also carries `org.opencontainers.image.source` (the repository),
`org.opencontainers.image.revision` (the full commit) and
`org.opencontainers.image.created`. A manual run on a branch other than
`main` pushes only `sha-<short>`. Images are always built from the pinned
releases; a git-ref build (C-013) is for the e2e suite only and is never
published.

### `OTEL_*` env vars and live flags

Which standard `OTEL_*` env vars have a live flag, which can't have one, and
why (FR-021, UC-009 BR-003). From OTelFeature/poc#14, with the audit
correction of 2026-10-16: the `*_EXPORTER=none` values are honoured only as
startup env vars.

**Governing rule: the env var is the default, the flag is the live
override.** Every policy field starts from the value its startup env vars
give, read the way the stock SDK or agent reads them
([policy field resolution](#policy-field-resolution)). A flag changes the
field while the process runs, and when the flag can't be evaluated the field
falls back to the env var value (NFR-001). The two exceptions are the
[hard floors](#hard-floors) (C-011): `OTEL_SDK_DISABLED=true` and
`OTEL_TRACES_SAMPLER=always_off`. There the env var wins and no flag
overrides it: flags never re-enable what a hard floor switched off.

| Tier | Env var | Live flag | Why |
|---|---|---|---|
| Live flag | `OTEL_SDK_DISABLED` | `otelEnabled=false`, `telemetryLevel=OFF` | The SDK reads the env var once, at startup. The flags suppress spans instead of disabling the SDK (FR-001, FR-002). `true` is a hard floor |
| Live flag | `OTEL_TRACES_SAMPLER`, `OTEL_TRACES_SAMPLER_ARG` | `traceSampleRatio`, for trace roots | The env vars give the fallback ratio (FR-009). `always_off` is a hard floor; `parentbased_always_off` keeps its standard meaning |
| Live flag, approximated | `OTEL_INSTRUMENTATION_<name>_ENABLED` (Java agent; for Python see `OTEL_PYTHON_DISABLED_INSTRUMENTATIONS`) | A `telemetryLevel` targeting rule on `otel.scope.name` | Scope filtering, not the same thing: the instrumentation stays installed and still runs its hooks; only its spans are left out, and their children attach to the parent. A `recordSpan` rule on the scope (FR-023) goes further: a root or entry span from that scope drops its whole local trace and sends `sampled=0` downstream, which disabling the instrumentation would not do. In Java sampler mode the processor enforces a scope rule (C-004) |
| Startup only, honoured | `OTEL_TRACES_EXPORTER=none` | none | Honoured at startup like the SDK (FR-025). A live per-signal switch, `signalsEnabled`, is deferred: OTelFeature/poc#11 closed as not planned (FR-022) |
| Startup only, honoured | `OTEL_METRICS_EXPORTER=none` | none | Honoured at startup like the SDK (FR-024); no error rate then. Same deferral as above |
| Startup only | `OTEL_LOGS_EXPORTER` | none | Java: the agent reads it at startup. Python: otelfeature-instrument sets up no logs pipeline, so it has no effect. Logs are out of scope (C-001) |
| Feasible, deferred | `OTEL_SPAN_ATTRIBUTE_VALUE_LENGTH_LIMIT`, `OTEL_ATTRIBUTE_COUNT_LIMIT` | none | Fixed in the span limits when the tracer provider is built. An exporter-side truncating wrapper could approximate them, as a "we're leaking large payloads or blowing up cardinality, clamp it now" lever, but its semantics differ from the real limits |
| Feasible, deferred | `OTEL_BSP_SCHEDULE_DELAY`, `OTEL_METRIC_EXPORT_INTERVAL` | none | Read when the span processor or metric reader is built. Changing them live means rebuilding it mid-flight, with a flush: fiddly, for a small payoff |
| Feasible, deferred | `OTEL_PROPAGATORS` | none | The easiest of this tier (a delegating propagator), but no incident is known where flipping propagators live is the answer |
| Excluded: security | `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_HEADERS` (and their per-signal variants) | none, by decision | Feasible (rebuild the exporter, flush), but must not ship. A flag that redirects a fleet's telemetry to an arbitrary endpoint is a data-exfiltration primitive, and flagd rulesets usually have weaker access control than deployment config; the headers carry credentials. If it is ever built, it may only choose from an allowlist of endpoints fixed at startup |
| Cannot be a flag | `OTEL_SERVICE_NAME`, `OTEL_RESOURCE_ATTRIBUTES` | none | The resource is fixed when the providers are built, and every span and the evaluation context's resource keys come from it |
| Cannot be a flag | `OTEL_EXPORTER_OTLP_PROTOCOL` | none | Chooses the exporter implementation at startup |
| Cannot be a flag | `OTEL_JAVAAGENT_ENABLED` | none | Decides whether the Java agent loads at all; without the agent there is no extension to read a flag |
| Cannot be a flag | `OTEL_PYTHON_DISABLED_INSTRUMENTATIONS` | none | Decides at launch which instrumentors patch the libraries; nothing re-reads it. The live approximation is the scope rule above |
| Cannot be a flag | `OTEL_SEMCONV_STABILITY_OPT_IN` | none | Each instrumentation picks its attribute and metric names when it is installed (C-005) |

The env vars in the last tier are consumed once, before there is anything to re-evaluate,
and have no read point at runtime to intercept. A flag for one of them would
only take effect at the next restart, and at a restart the env var already
does the job.

An `OTEL_*` env var not in this table has no live flag. A proposal for one
names its tier first.

**Out of scope: startup-time flags.** Reading configuration from flagd at
bootstrap would give central configuration without a redeploy per service,
though not without a restart. It is a different product line, and this
project does not pursue it.

## Reference data: agentic loop

From [agentic-loop-vision.md](agentic-loop-vision.md). Nothing in this section is built yet, except where it says so.

### Ladder

| Rung | What the agent reads | Flags | Exists today |
|---|---|---|---|
| Metrics | indicators | always on | yes |
| Lean spans | affected calls, routes, status, the map | always on | yes |
| `sampling` | enough affected traces | `traceSampleRatio` = 1.0 | yes, see [Evidence](agentic-loop-architecture.md#evidence) |
| `spans` | internal and suppressed spans | `telemetryLevel` = `FULL`, `recordSpan` = `true` | yes, see [Evidence](agentic-loop-architecture.md#evidence) |
| `details` | more attributes on the spans, and their events | `detailLevel` = `details` (name proposed) | no, OQ-20 |
| `logs` | log records of the affected traces | `detailLevel` = `logs` | no, OQ-20 |

Each rung includes the ones before it. Which attributes are lean and which are detail follows the requirement levels of the semantic conventions: required and recommended ones stay on, opt-in ones step up. In the registry v1.46.0 the opt-in ones include HTTP headers and body sizes. Personal attributes such as `user.name` are detail in any case, and each needs the operator's approval.

### Scope

An adjustment is one condition placed before the baseline's own rule in each flag of its rung: the scope matches **and** `$flagd.timestamp` is before the expiry. When the condition ends, the baseline applies again.

| Scope | Condition | Exists today |
|---|---|---|
| all services | none besides the expiry | yes |
| one service | `service.name` is the service | yes |
| one instance | `service.instance.id` is the instance | to confirm: the demo stack sets the attribute, but the extensions' documented context keys do not list it |
| service and parent | `service.name` is one of the two | yes |
| one route, rung `sampling` | `url.path` of the trace's first span | to confirm: the ratio is decided there and the calls below follow it |
| one route, deeper rungs | the request entered through the route | no: `url.path` is known on the entry span only, not on the calls below it. OTelFeature/poc#129 passes the mark down |
| any other attribute of the semantic conventions | known when the span starts, such as `service.version` or `db.system.name` | as far as the extensions offer it as a context key |

### Writers

Flags are grouped in flag sets. A writer's key opens its own sets only.

| Writer | May change | May read | Condition |
|---|---|---|---|
| Operator | everything, and the baseline | everything | - |
| Agent | the [ladder](#ladder) flags | telemetry and application sets | within the agent's limits; each change has an expiry |
| Agent, switching back | a flag of the services that was evaluated on failing requests, to its default value only | telemetry and application sets | see [Limits](#limits) |
| Agent with the operator's approval | the same with wider limits; mitigation flags | telemetry and application sets | the operator's approval is a separate key the agent never holds |
| Chaos switcher | failure flags and bad releases | the same | none in the telemetry set |

**Merging.** The configuration for flagd is the baseline with each active change placed in front of the flag's own rule. Each flag of the baseline is in it at all times. Removing a change restores the flag, never deletes it.

### Trap

A trap adds a condition to the adjustment that each instance checks by itself: its own error rate, `otelfeature.http.server.error_rate`, is above a value. It costs nothing while it waits.

Two gaps remain. The extension computes the error rate over 10 seconds, so a trap acts 10 to 20 seconds after a hiccup begins. It catches hiccups that last longer than that, which the agent alone would miss because it needs up to a minute. Shorter ones slip through. And it reacts to errors, not to slowness, because no latency is among the context keys.

### Mitigation flags

*Proposed first set. None exists in the demo stack yet.*

| Flag | Effect | Works around |
|---|---|---|
| `bypassDatabase` | services ask the upstream API without trying the database | database slow, unreachable or rejecting queries |
| `cacheOnly` | services answer from the database and never call the upstream API; unknown places get a clear error at once | upstream slow or unreachable |
| `forecastWithoutWeather` | `geocode` answers `/forecast` with coordinates only | `weather` frozen |

### Baseline

| Aspect | Value | Flag |
|---|---|---|
| Metrics | every request | - |
| Traces | 1 in 10 | `traceSampleRatio` = 0.1 |
| Reflex | all traces of an instance whose own error rate is above 5 % | `traceSampleRatio` rule on `otelfeature.http.server.error_rate` |
| Spans of a recorded trace | the I/O boundary | `telemetryLevel` = `IO` |
| Attributes, events and logs beyond that | off | `detailLevel` = `lean` |
| Detailed sample | 5 % of traces, chosen by trace id (*proposed*) | `detailLevel` rule |

The ratio is decided when a trace starts, before anyone knows whether it will fail. Failing traces are therefore as rare in the sample as the others, and raising the ratio is the agent's first lever.

### Limits

*Proposed (OQ-18).* The rule behind them: wide is allowed when shallow, deep is allowed when narrow.

| Limit | Agent alone | With the operator's approval | Never |
|---|---|---|---|
| Flags | those of the [ladder](#ladder); switching back a flag seen on failing requests | [mitigation flags](#mitigation-flags) | all others, among them `otelEnabled` |
| Switching back | to the default value, one flag at a time, undone when it does not help | - | to any other value |
| Rung `sampling` | all services, 5 minutes | 30 minutes | no expiry |
| Rung `spans` | all services, 2 minutes; one instance, one service or service and parent, 5 minutes | all services, 30 minutes | no expiry |
| Rung `details` | one instance, one service, service and parent, or one route, 5 minutes | all services, 30 minutes | no expiry |
| Rung `logs` | one service or one route, 5 minutes, after `details` did not explain it | wider, longer or sooner, 30 minutes | no expiry |
| Personal attributes | none | one attribute on one route, 5 minutes | in a finding, a record or a view as single values |
| Trap | rungs `sampling` to `details`, one instance or service, waiting for 30 minutes | 24 hours | no expiry |
| Active adjustments | 1; it covers its rung and those above, and a narrower one replaces a wider one; plus 1 trap | - | - |
| Extensions per incident | 1 | each further one | - |
| Telemetry rate (spans and log records) | 10 times the rate before the incident | 50 times | - |
| Direction | down the ladder, or return to the baseline | the same | below the baseline |

### Detection

*Proposed, to be tuned with the failure catalog.* Periods are 10 seconds long. *Normal* is the service's median over the last 5 minutes without an incident.

| Indicator | Opens an incident after two consecutive periods with |
|---|---|
| Error rate | more than 5 % errors among at least 10 requests |
| New errors | at least 5 errors on one route within 60 seconds, where normal is none (this one needs no second period) |
| Latency | a 95th percentile above 3 times normal and above 200 ms |
| Uneven load times | a 95th percentile far above the median, where normally it is not (limit set in rehearsal) |
| Request rate | less than half of normal, more than twice normal, or no metrics at all |

**Hiccups.** A single period outside the range opens no incident and is noted as a hiccup. An incident that subsides before an adjustment took effect is noted as one too. Three hiccups of the same indicator and service within 10 minutes make the agent investigate. Services export metrics at least every 5 seconds, so a shorter hiccup is noted by its count of failed requests, but its duration is not known.

**Per instance.** The rules are applied to each service and to each of its instances. When only some instances are outside their normal range, the incident names them. An instance is also compared with its siblings: a value above 3 times the median of the others counts as outside, even without a known normal.

An incident subsides after three consecutive periods in which none of these holds. While no normal is known, only the error rate counts. These indicators come from `http.server.request.duration`, because sampling removes spans but not metric points (UC-005 BR-001).

### Failure catalog

*First set, from reading the demo stack's code. Each effect is confirmed before the failure joins the random choice.*

| Kind | Source | What really happens | Expected effect | Mitigation |
|---|---|---|---|---|
| Database slow | connection | latency on the way to Postgres | both services slower, no errors | `bypassDatabase` |
| Database unreachable | connection | connections refused or reset | slower, errors swallowed, answers from the upstream API | `bypassDatabase` |
| Upstream slow | connection | latency on the way to the upstream APIs | slow only for requests that miss the cache | `cacheOnly` |
| Upstream unreachable | connection | connections cut | 502 only for requests that miss the cache | `cacheOnly` |
| Connection leak | failure flag | database connections are not returned to the pool | slower and slower until requests time out | switch the flag back; until then `bypassDatabase` |
| Broken query | failure flag | the cache query names a missing column | swallowed errors, more upstream calls | switch the flag back; until then `bypassDatabase` |
| Slow query | failure flag | the cache query locks or scans far more than needed | slower, only on one route | switch the flag back; until then `bypassDatabase` |
| Unreadable answer | failure flag | an upstream answer is parsed with the wrong format | 502 for a share of the requests | switch the flag back; until then `cacheOnly` |
| Personal forecast | bad release | `personalForecast` passes the user's name in an HTTP header, which fails for characters outside ASCII | errors for few users on one route of `geocode` | switch the release back |
| Sick instance | failure flag | one of the defects above, targeted at a single `service.instance.id` | one instance slow or failing, its siblings healthy | switch the flag back |
| Bad cache release | bad release | a new cache key format never matches | no cache hits, upstream load rises | switch the release back |
| Bad client release | bad release | a new client retries without a limit | request rate to the upstream multiplies, latency rises | switch the release back |

The demo stack caches each city without an expiry and the load repeats a few cities, so upstream failures show no effect until the cache is cleared. Switching them on includes clearing it.
