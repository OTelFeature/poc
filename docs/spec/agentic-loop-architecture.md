# Architecture of the agentic loop

```mermaid
flowchart LR
    subgraph poc["demo stack"]
        load["load generator"] --> geocode & weather
        geocode & weather --> toxi["Toxiproxy"] --> db[("Postgres")] & up["upstream stubs"]
        geocode --> weather
        geocode & weather -- OTLP --> col["Collector"]
        flagd -- "gRPC sync" --> geocode & weather
    end
    subgraph loop["added: the agentic loop"]
        observer["observer:<br/>window, indicators,<br/>incidents, requests"] <--> agent["agent"]
        observer <--> op["operator's view"]
    end
    col -- "OTLP/HTTP" --> observer
    col -- "OTLP" --> dash0["Dash0 (stage)<br/>Aspire (always)"]
    observer -- "its own trace" --> col
    observer -- "adjustments, mitigations" --> fs["flag service"]
    chaos["chaos switcher"] -- "failure flags, bad releases" --> fs
    chaos -- "connection failures" --> toxi
    base["baseline flag file"] --> fs
    fs -- "gRPC sync, one merged configuration" --> flagd
```

## Components

| Component | Responsibility | Where |
|---|---|---|
| Observer | Receives telemetry, derives indicators, detects incidents, gives the agent its tools, asks the operator | `src/observer`, new |
| Flag service | Merges baseline and changes, checks writers and limits, records each change, serves flagd | `src/flag-service`, new |
| Chaos switcher | Picks and switches failures, keeps the truth until it is revealed | `src/chaos`, new |
| Toxiproxy, flagd, Collector | Unmodified | released images |
| `geocode`, `weather` | Events, mitigation flags, failure flags, bad releases | this repository, extended |
| Both extensions | Detail gate | their own repositories, extended |

## Who decides what

Not each reaction needs a flag change, and not each needs an agent. A targeting rule can already react inside a process: the extensions put the process's own error rate into the evaluation context. That is quick and works without the agent, but the process sees only itself.

| Layer | Decides | Sees | Good for | Blind to |
|---|---|---|---|---|
| Reflex: a standing targeting rule in the baseline | each instance for itself, within one or two intervals | its own error rate and attributes | an instance that clearly fails raises its own sampling at once | rare failures, slowness, other instances, the parent service, causes |
| Agent: temporary flag changes | the loop | all services and instances, over time | comparing instances, rare failures, narrowing down, naming a cause | what no telemetry shows |
| Operator: approvals | a person | the finding and its evidence | personal data, wide changes, workarounds | - |

**Why the reflex is not enough.** A service runs as several instances, and often only one is sick. A rule on `service.name` raises all of them. A rule on the error rate raises the right one, but it cannot say that the others are healthy, and that comparison is the information: one sick instance points to its node, its version or its connections, all sick instances point to the code or a dependency. More instances also mean fewer requests for each, and below 10 requests per interval the extension reports no error rate at all.

**Why the agent is not enough.** It needs seconds to minutes. The reflex collects evidence in the meantime, and it still works when the observer or the model is unavailable.

So the reflex stays in the baseline, and the agent works on top of it.

## Why gRPC sync

flagd can read a source over HTTP or gRPC. Over gRPC the flag service pushes a change when it happens. Over HTTP flagd asks at an interval, which adds up to that interval to each flip.

## When something stops

| Stopped | Effect |
|---|---|
| Agent or its model | No investigation. Active adjustments end at their expiry. |
| Observer | As above. The Collector drops what is meant for it. |
| Flag service | flagd and the services keep the last configuration, and expiries still apply because they are part of the rules. flagd cannot start without it, so it starts after the flag service and restarts with it. |
| flagd | The services keep the last configuration. |
| Chaos switcher | Active failures stay until the operator resets the demo. |

The row on the flag service is not measured yet. What was measured is that flagd does not start while an HTTP source is unreachable. WP-3 confirms the row for gRPC.

## Evidence

Measured on 2026-12-29 against OTelFeature/poc `d1a8e97` (flagd v0.18.0, Collector v0.164.0) with a throwaway receiver in place of the observer. Spans received per 15 s:

| State | `weather` | `geocode` |
|---|---|---|
| `03a-weather-boost` with the fault | 22 to 33 | 2 to 4 |
| `weather` raised (sampling, `INTERNAL` and database spans) | 134 | 3 |
| after the expiry, nothing written | 25 | 4 |
| `geocode` raised | 24 | 202 |

- The Collector delivers traces and metrics as OTLP/JSON to a process on the host.
- A targeting rule with an expiry on `$flagd.timestamp` ends on its own in both languages. flagd kept serving it correctly after a restart with no other component of the loop running.
- These runs prove the rung `spans` with the scope of one service, and the expiry. Attributes, events, logs, routes and mitigation flags are not proven, because no component supports them yet.
- Rejected: a second flagd source next to the file. Removing an override deleted the flag instead of restoring the file's version. Hence one source with a complete configuration (C-020).
- flagd exits at startup when an HTTP source is unreachable. Hence the start order in [agentic-loop-architecture.md](agentic-loop-architecture.md).
- The services export metrics every 60 s by default, too slow for this loop (C-022).
