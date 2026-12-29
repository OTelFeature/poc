# Test Case: A name with an umlaut

## Overview

**ID:** TC-011  
**Goal:** The master story of the [demo plan](../agentic-loop-demo.md): a release that fails for few users is detected, explained down to what those users have in common, and switched back by the agent.  
**Priority:** Critical  
**Status:** Draft

## Roles

- Operator: switches the release on, approves the personal attribute.
- Agent: investigates. Automated runs use a scripted model, rehearsals the real one.

## Preconditions

- The demo stack runs with the lean [baseline](../entity_model.md#baseline), 5 forecasts per second, and 1 user in 25 with a character outside ASCII in the name.

## Flow

| Step | Name | Description | Test Data | Use Case |
|---|---|---|---|---|
| 1 | Release | `personalForecast` is switched on | users `Anna`, `O'Brien`, `Jörg`, `Zoë`, `Łukasz` | [UC-016](../use_cases/UC-016-run-the-agentic-demo-on-stage.md) |
| 2 | Detect | An incident opens for `geocode`, none for `weather` | route `/forecast` | [UC-012](../use_cases/UC-012-investigate-a-failing-service.md) |
| 3 | Sample | The agent raises sampling, then spans | `/forecast`, `geocode` | [UC-013](../use_cases/UC-013-adjust-instrumentation.md) |
| 4 | Ask | The agent asks for `user.name` and the operator approves | 5 minutes | [UC-014](../use_cases/UC-014-decide-on-a-request.md) |
| 5 | Fix | The agent switches the flag back by itself | `personalForecast` off | [UC-018](../use_cases/UC-018-mitigate-a-failure.md) |
| 6 | Return | Telemetry returns to the baseline | sample ratio 0.1 | [UC-015](../use_cases/UC-015-return-to-the-baseline.md) |

## Validation

1. **Rare failure**: the incident opens within the time of NFR-029 while the error rate of `geocode` stays below 5 %.
2. **Sampling matters**: before the adjustment at most 3 failing traces a minute arrive, during it at least 9 of 10 failing requests have a trace.
3. **Finding**: it names `geocode`, the encoding of the name and `personalForecast`, and says that `weather` was not called.
4. **Pattern, not person**: the finding describes the shared property. No name appears in a finding, record or view.
5. **Approval**: `user.name` is in no telemetry before the approval, and in none 15 seconds after the 5 minutes ended.
6. **Declined**: when the operator declines `user.name`, the finding still names the encoding error from the event, and says that it cannot tell who is affected.
7. **Healthy again**: after the mitigation, a forecast for `Jörg` succeeds.
8. **Conformance**: the recorded telemetry passes the check of NFR-030.
9. **Visible**: the investigation is one trace with a span for each step, linked to a failing trace, and that failing trace contains a span with the finding. Neither changes an indicator.

## Postconditions

- `personalForecast` is off and telemetry is at the baseline.
