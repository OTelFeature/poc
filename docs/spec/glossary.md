# Glossary

One name per domain concept, used in [requirements.md](requirements.md), the
use cases, the test cases and the code. Words in **Avoid** are flagged by the
spec lint in the requirements, use cases and test cases. Flag keys, env vars and semconv attribute
names are defined in the [entity model](entity_model.md#reference-data), not
here.

| Term | Definition | Avoid |
|---|---|---|
| Operator | Whoever manages the flags for a service and runs the demo stack: an SRE, a platform engineer, or Simon or Juliano on stage. | Speaker |
| Adopter | Someone running the extensions or the demo after the talk. | |
| Maintainer | Someone who develops the extensions or the demo stack. | |
| Extension | One of the two OTelFeature packages, `otelfeature-instrument` (Python) or `otelfeature-java-extension` (Java agent), that let flags steer span creation. | |
| Application | The service's own code, as opposed to the extension that instruments it; it may evaluate its own flags (`weatherUpstreamFailure`; `geocodeUpstreamFailure` in the e2e suite). | |
| Service | One or more instances with the same `service.name` and `deployment.environment.name` that do the same job. The demo stack runs one instance of each until the agentic loop needs more (OQ-27). | |
| Flag | An OpenFeature flag served by flagd. Every flag has a key, a type and named variants. | toggle |
| Variant | One named value of a flag, such as `off` for `otelEnabled`. | |
| Targeting rule | The flagd JsonLogic expression of a flag that picks a variant from the evaluation context. A flag without one serves its default variant. | flag rule |
| Kill switch | A flag that turns span creation off and on in every service at runtime: `otelEnabled=false`, or `telemetryLevel=OFF`. Trace context keeps propagating. | |
| Flag preset | A named, complete flag file for one stage state, in `src/flagd/presets/`. Presets are cumulative: each keeps the rules of the one before it, except `01-otel-off`, which is the baseline with tracing off. | |
| Telemetry policy | The single value an enforcement point reads per span decision, resolved from every flag the extension reads (`TelemetryPolicy`). | |
| Evaluation context | What a targeting rule sees for one span decision: resource, instrumentation scope and span start attributes under their semconv names, the error rate, and the trace id as `targetingKey`. | |
| Context key | One key of the evaluation-context contract, nested by dot segment. | |
| Semantic conventions | The OpenTelemetry attribute names (semconv), such as `service.name` or `url.path`, that the evaluation context reuses as its keys. | |
| Instrumentation scope | The library that created a span, as `otel.scope.name`. A rule on it mutes one instrumentation. | |
| Span decision | The outcome for one span start: record, drop, suppress, or delegate. Taken once, at start. | |
| Enforcement point | Where an extension applies the telemetry policy to a span: in Java the sampler or the span processor, in Python the tracer wrapper, the per-tracer decision or the sampler. | |
| Enforcement mode | The Java choice between sampler and processor enforcement, set by `OTELFEATURE_ENFORCEMENT` (default `processor`). | |
| Root span | For drop rules: a span with no valid parent, or an incoming request span (`SERVER`/`CONSUMER`) with a remote parent; dropping it drops the whole request in that service. Not the same as a trace root (OQ-11). | |
| Trace root | The span that starts a trace: it has no parent at all, local or remote. Only trace roots evaluate the trace sample ratio (FR-009, UC-004 BR-002). | |
| Span kind | The OTel role of a span: `INTERNAL` (work inside one process) or one of the I/O kinds `SERVER`, `CLIENT`, `PRODUCER`, `CONSUMER`. `telemetryLevel=IO` keeps only the I/O kinds. | |
| I/O boundary | The spans where a request enters or leaves a process: every span that is not `INTERNAL`. A trace cut to the I/O boundary still shows every hop and every database call. | |
| Leaf span | A span with no children of its own, such as a DB client span. | |
| Drop | A span decision that leaves out the span and its whole subtree; downstream services receive `sampled=0`. | |
| Suppress | A span decision that leaves out only this span; its children attach to the real parent and the trace stays sampled. | |
| Trace sample ratio | The fraction of new traces that are sampled, from the `traceSampleRatio` flag (0.0 to 1.0). Only trace roots evaluate it; every span with a parent, local or remote, follows the parent's decision. | |
| Error rate | A service's current HTTP server error rate, computed in process from `http.server.request.duration` (stable HTTP conventions) and offered to rules as `otelfeature.http.server.error_rate`. | |
| Control loop | The error-driven targeting rule that raises a failing service's trace sample ratio to 1.0 and lowers it once errors stop. | |
| Hard floor | An env var setting no flag can override: `OTEL_SDK_DISABLED=true` and `OTEL_TRACES_SAMPLER=always_off`. Flags only reduce telemetry. | |
| Fail open | On any flag failure (provider not ready, flag missing, wrong type or value) the policy falls back to the startup env vars, that is stock OTel behaviour. | |
| Static-flag fast path | When every flag the policy reads resolves with reason `STATIC`, a span decision is one volatile read with no flag evaluation. | |
| Fault injection | Making a share of `/weather` requests fail on demand with the `weatherUpstreamFailure` flag, to cause an incident (in the e2e suite also `geocode`'s, with `geocodeUpstreamFailure`). | |
| Offline stage mode | The demo stack running with no network, external APIs replaced by stubs. | |
| Flagsmith mode | The demo stack with the flags authored in Flagsmith: the Flagsmith proxy translates the Flagsmith environment into a flagd flag set, and flagd syncs from the proxy instead of the flag file (FR-027). | |
| Flagsmith proxy | Flagsmith's Edge Proxy with a flagd endpoint added (`src/flagsmith-proxy`); the only component that reads Flagsmith in Flagsmith mode. | |
| Gated flag | In Flagsmith mode, a flag whose Flagsmith switch decides whether its rules reach flagd: switched off, the proxy serves it as in the baseline preset, without targeting (UC-008 BR-014). | |
| Script beat | One step of the talk script that a demo performs (Demo 1, Demo 2, Demo 3). | |
| End-to-end suite | The automated tests that run the script beats against the real stack in GitHub Actions (NFR-015). | |
| Agent | The AI agent that investigates incidents and proposes adjustments. It acts only through the observer. | |
| Observer | The component that receives the Collector's telemetry, derives indicators, detects incidents, gives the agent its tools and shows the operator what happens. | |
| Instance | One running process of a service, such as a pod, identified by its `service.instance.id`. | |
| Reflex | A standing targeting rule by which an instance raises its own telemetry. | |
| Window | The recent raw telemetry the observer holds in memory. | |
| Indicator | A value the observer derives from the window for one service, such as its error rate or telemetry rate. | |
| Signal | One of the OpenTelemetry signals: metrics, traces, logs. | |
| Ladder | The order metrics, lean spans, sampling, more spans, attributes and events, logs, in which detail and cost rise. | |
| Rung | One step of the ladder. | |
| Lean span | A span that identifies the call (route, status, service) and carries no further detail. | |
| Map | The lean spans of the demo stack together: what calls what and whether it worked. | |
| Event | A named log record correlated with a span that explains what happened there. Not a span event, whose API OpenTelemetry deprecated. | |
| Detailed sample | The small share of traces that carry events at all times. | |
| View | A visual the agent makes from indicators for the question at hand. | |
| Baseline | The flag definitions as the operator last set them, without adjustments, mitigations or failures. Not the flag preset `00-baseline`. | |
| Incident | The period in which an indicator of a service is outside its normal range by the detection rules. | |
| Adjustment | A temporary step down the ladder for a scope, with a reason and an expiry. | |
| Expiry | The time at which an adjustment stops applying by itself. | |
| Scope | Where an adjustment applies: all services, one service, one instance, a service with its parent, or one route. | |
| Personal attribute | An attribute that can identify a person, such as `user.name`. | |
| Parent service | The service that calls the affected one, taken from the map. | |
| Root cause | The failing component and the kind of failure behind an incident. | |
| Mitigation | Switching a mitigation flag so that the application works around the root cause. | |
| Mitigation flag | A flag of the application that changes its behaviour, such as bypassing the database. | |
| Limit | A bound on what a writer may change. The flag service enforces it. | |
| Request | An adjustment beyond the agent's own authority that waits for the operator. | |
| Failure | A problem the chaos switcher causes in the demo stack, such as a slow database connection. | |
| Failure catalog | The failures the demo can induce, each with its effect and how to undo it. | |
| Chaos switcher | The component that picks failures at random and switches them on and off. | Chaos monkey, Chaos tool |
| Failure flag | A flag that switches a genuine defect in a service on. It has an ordinary name, and its evaluation is on the spans like that of any flag. | |
| Bad release | A failure caused by an ordinary feature flag whose new behaviour is broken. The agent can see the flag. | |
| Flag service | The component that merges the changes of all writers and is flagd's only source. | |
| Writer | One party that changes flags: operator, agent or chaos switcher. Each has its own key and limits. | |
| Hiccup | A deviation that ends before an adjustment could take effect, whether or not an incident opened. | |
| Trap | An adjustment that waits: it applies only while an instance meets its condition, such as an error rate above a value. | |
| Finding | The agent's stated likely cause of an incident, with the evidence it rests on. | |
