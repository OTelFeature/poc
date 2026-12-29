# Vision: Agentic Self-Tuning Telemetry

Inception artifact, derived from the talk's abstract. The second talk of this project, after [OpenFeature as a Control Plane for OpenTelemetry](vision.md), on 16 March 2027. It builds on the same demo stack and both extensions.

## Problem

Most telemetry is configured once and then left alone: too much data while everything is fine, too little when something breaks. OTelFeature made instrumentation changeable at runtime with flags. Somebody still has to notice the problem, know which flag helps, and remember to turn it back.

## Principle: metrics detect, spans map, events explain

The loop follows the signal hierarchy from [Metrics Detect, Spans Map, Events Explain](https://schrottner.at/2026/11/22/metrics-detect-spans-map-events-explain.html). Each rung adds detail and cost, and is needed only when the rung above points there.

| Rung | Job | When |
|---|---|---|
| Metrics | Detect: something is wrong, and roughly where | always on, independent of trace sampling |
| Lean spans | Map: what calls what, and whether it worked. Route, status and service identity stay on, errors too | always on |
| Sampling | Collect enough affected traces to compare | a small share always, all on demand |
| More spans | Locate: where in the system the problem begins | on demand |
| Attributes and events | Explain: the detail of the affected calls | on demand, once located |
| Logs | The deepest detail, once it is known where to look | on demand, last |

Three consequences shape this system:

- **Wide and shallow, then narrow and deep.** The agent first raises spans for the affected service, or for all services when it cannot tell which. Once the problem is located, it goes deeper in one service, in its parent service, or on one route, and lets go of the rest.
- **The map stays.** Adjustments add traces and spans and never remove any, so the incident and a normal day compare on the same terms.
- **Minimum viable context.** The agent gets the smallest set of information first and climbs down one rung at a time. Handing it all telemetry would make it reason over noise.

A small, always-on sample of fully detailed traces gives the detailed rungs a baseline of their own.

## What is added to the demo stack

| Added | To |
|---|---|
| Observer, flag service, chaos switcher, Toxiproxy | the stack, as new containers |
| An export to the observer | the Collector's configuration |
| Events, users with names, mitigation flags, failure flags, bad releases | `geocode`, `weather` and the load generator |
| A flag for detail (`detailLevel`), the instance as context key | both extensions |
| Two more instances | `weather` |

Everything else stays: flagd, the existing flags, Postgres, Aspire, the opt-in Dash0 export, and the demo of the first talk.

## Solution

An autonomous feedback loop:

1. **Observe.** The demo stack's Collector also sends its telemetry to a new component, the observer. The observer keeps a short window in memory, derives indicators from it and discards the raw data. No telemetry backend is involved.
2. **Detect.** The observer opens an incident when a service returns more errors, gets slower or uneven, or handles unexpectedly many or few requests. This is plain arithmetic, not a model's opinion.
3. **Locate.** An agent reads metrics and the map, and raises sampling and spans through flagd where it needs a closer look.
4. **Explain.** It narrows down to one service, its parent or a route, turns on attributes and events there, and names the likely root cause.
5. **Fix.** The spans show which feature flags a failing request used. When one of them is the cause, the agent switches it back by itself. When only a workaround helps, it proposes one and the operator approves. The metrics show whether it worked.
6. **Return.** Telemetry goes back to the baseline when the incident subsides, and at a fixed expiry in any case.

## Why it can be trusted

- **Scoped:** an adjustment names services and a rung. The wider it is, the shallower it has to be.
- **Within limits:** the flag service enforces the limits, not the agent. The agent's instructions are not a safeguard.
- **Reversible without anyone alive:** each adjustment carries its expiry inside the targeting rule. It ends even if the agent and the observer are gone.
- **A person where it matters:** on its own the agent changes telemetry, and switches a flag back that it saw on failing requests. Personal data, workarounds and wide changes wait for the operator.

## Stakeholders

| Stakeholder | Need |
|---|---|
| Whoever is on call | Find the data about the problem already there, and start with the problem instead of the search |
| Talk audience | See a service break and the loop react live; take away an approach that needs no specific vendor |
| Operator (Simon on stage) | Watch, ask, approve, and stop the loop at any time |
| Adopters | Clone this repository and run the loop with Docker, as with the first talk's demo |

## Goals

1. Break the system live, first in one instance and then for a few users only, and watch the agent locate the problem, explain it, mitigate it with a flag and return to the baseline.
2. The operator can ask about the running system in plain language and gets answers based on current telemetry.
3. The agent builds the views the situation needs from the derived indicators.
4. No observability vendor is needed.

## Later steps, before the talk

- Flags changed through Flagsmith and shown in its UI.

## Non-goals

- A product that connects to any system. The loop belongs to this demo stack.
- Storing telemetry, or replacing a backend for history and search.
- Building a general chaos engineering tool. The chaos switcher serves this demo.
- Building a general flag management product. The flag service holds what this loop needs.
- Repairing the root cause. A mitigation works around it with a flag that the application already offers.
- Reducing telemetry below the baseline.
- Business analytics on telemetry.
- Running unattended in production.

## Failures are real and random

A chaos switcher picks one or more failures at random and switches them. The agent does not know which, nor that a switcher exists. There are three sources:

- **Connections**, broken from outside with [Toxiproxy](https://github.com/Shopify/toxiproxy): slow, cut or unreachable.
- **Failure flags** in the services. Each one causes a genuine defect, such as a connection that is never returned or a query on a missing column. None throws an "injected failure" that names itself, and each is named like an ordinary feature.
- **Bad releases**: a new feature behind a flag that does not work for everybody.

The demo stack makes this interesting without any change: `weather` catches database errors, falls back to the upstream API and still answers 200. The error rate stays flat and only the latency rises. Metrics detect it, the map shows an unusual path, and only an event names the database error that the service swallowed.

The master story of the demo is a bad release that fails for one kind of person: whoever has an umlaut in their name. See [agentic-loop-demo.md](agentic-loop-demo.md).

The services record on their spans which flags they evaluated, as in the first talk (UC-007). The agent can therefore find a failure flag or a bad release from the traces, and switch it back. Nobody tells it which flag is the bad one.

## Dash0 shows it

The demo stack already sends its telemetry to Dash0 when a machine opts in (C-016). On stage, Dash0 is the screen the audience looks at. It shows the actual problem, from the same data the agent works with.

The agent's own work appears there too, because it is telemetry as well:

- **A trace of its own** for each investigation: one span for each step, with what the agent did and why, linked to the failing traces.
- **A span in the failing trace** with the finding, so that whoever opens that trace sees the explanation next to the error.

Without Dash0 the same traces appear in Aspire. The loop itself reads from neither.

## Hiccups

A failure of a few seconds is over before the agent can act, and detail that was not switched on cannot be had afterwards. The loop answers this in three steps, and the talk names the rest as a limit:

1. **Notice.** Metrics count each request, so a hiccup leaves a trace in them. The observer notes it even when no incident opens.
2. **Set a trap.** When hiccups recur, the agent prepares detail that an instance switches on by itself the next time. That takes 10 to 20 seconds instead of up to a minute, so it helps with longer hiccups only.
3. **Remember.** What the services do not send, nobody can look up. Keeping the last details in the process and sending them only when a request fails would close the gap, but needs a new ability in the extensions (OQ-28).

A hiccup that happens once stays partly unexplained: that it happened, where and how badly is known, but often not why.

## One flag service in the middle

The agent, the operator and the chaos switcher all change flags. A flag service takes their changes, checks each writer's limits, merges everything and serves the result to flagd as its only source. The loop's safety therefore does not rest on the agent behaving well. See [agentic-loop-architecture.md](agentic-loop-architecture.md).

## Relation to the demo stack's control loop

UC-005 raises trace sampling with a standing targeting rule inside each process. It stays as the first, reflex-like reaction. The agent adds what a process cannot know about itself: how it compares with its siblings, where the problem begins, and why. See [agentic-loop-architecture.md](agentic-loop-architecture.md#who-decides-what).

## Decisions

Numbered on from D1 to D6 in [vision.md](vision.md#decisions-taken-in-inception). D5 (the control loop is a targeting rule, no outside script) still holds for UC-005 and stays as the reflex. For this talk an agent acts on top of it.

| ID | Decision |
|---|---|
| D7 | This is about the PoC demo and what is added to it: the same services, flags and extensions, plus the components of the loop (Simon, 2026-12-29). |
| D8 | Telemetry goes from the Collector directly to the observer, and changes go to flagd. No backend in between; raw data is dropped after use (Simon, 2026-12-29). |
| D9 | The talk runs online. The agent's model and Dash0 need the network anyway (Simon, 2026-12-29). A recorded run stays as the fallback (UC-016 A2). |
| D10 | Signals are structured as in [Metrics Detect, Spans Map, Events Explain](https://schrottner.at/2026/11/22/metrics-detect-spans-map-events-explain.html): metrics and lean spans always on, detail on demand (Simon, 2026-12-29). |
| D11 | Failures are random and of several kinds: Toxiproxy for connections, and several failure flags in the services, switched by a chaos switcher (Simon, 2026-12-29). |
| D12 | The agent goes from metrics to more spans in all or the affected services, then deeper into a route, a service or its parent with more attributes, and finally mitigates the root cause with a feature flag (Simon, 2026-12-29). |
| D13 | A flag service in the middle takes all flag changes and feeds flagd (Simon, 2026-12-29). gRPC sync rather than HTTP: see [agentic-loop-architecture.md](agentic-loop-architecture.md#why-grpc-sync). |
| D14 | The master story is a person whose name contains an umlaut. Sampling changes are part of the loop (Simon, 2026-12-29). See [agentic-loop-demo.md](agentic-loop-demo.md). |
| D15 | The semantic conventions are used for scopes and for testing (Simon, 2026-12-29). |
| D16 | The spec is finished and reviewed before any implementation or further experiment (Simon, 2026-12-29). |
| D17 | The talk builds up in iterations. The first shows one instance only, and Juliano steps in to ask about the others of the service (Simon, 2026-12-29). |
| D18 | Hiccups are a known problem of the approach and are covered as far as possible: noted, trapped, and named as a limit (raised by Simon, 2026-12-29). |
| D19 | One spec for the whole project, in this repository (Simon, 2026-12-29). |
| D20 | The demo is about the agent. That plain targeting rules can be enough for known problems is a discussion point of the talk, not a component to build (Simon, 2026-12-29). |
| D21 | The agent may fix malicious feature flags by itself. The spans show which flags were used, and that is how it finds them. The agent is not stopped on stage (Simon, 2026-12-29). |
| D22 | Dash0 shows the actual problem on stage. The agent adds a span to the failing trace, or a trace of its own (Simon, 2026-12-29). |
