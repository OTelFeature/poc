# Test Case: Incident journey

## Overview

**ID:** TC-009  
**Goal:** A database failure leads to an incident, adjustments that narrow down, a finding, a mitigation and a return to the baseline.  
**Priority:** Critical  
**Status:** Draft

## Roles

- Operator: causes and undoes the failure, answers a request.
- Agent: investigates and adjusts. Automated runs use a scripted model.

## Preconditions

- The demo stack runs from its released images with the observer's configuration and the lean [baseline](../entity_model.md#baseline).

## Flow

| Step | Name | Description | Test Data | Use Case |
|---|---|---|---|---|
| 1 | Start | The loop is ready and lists both services | `geocode`, `weather` | [UC-010](../use_cases/UC-010-start-the-agentic-loop.md) |
| 2 | Observe | The overview shows an error rate of 0 | - | [UC-011](../use_cases/UC-011-observe-the-running-system.md) |
| 3 | Break | The cache query is broken | failure flag, chosen, not random | [UC-017](../use_cases/UC-017-cause-a-failure.md) |
| 4 | Investigate | The incident opens and the agent takes it up | indicator latency, error rate flat | [UC-012](../use_cases/UC-012-investigate-a-failing-service.md) |
| 5 | Adjust | The agent raises spans for all services, then replaces that with details for `weather` | rungs `spans`, `details` | [UC-013](../use_cases/UC-013-adjust-instrumentation.md) |
| 6 | Decide | The agent proposes a mitigation and the operator approves | `bypassDatabase` | [UC-014](../use_cases/UC-014-decide-on-a-request.md) |
| 7 | Mitigate | The indicators return to normal while the failure is still active | - | [UC-018](../use_cases/UC-018-mitigate-a-failure.md) |
| 8 | Return | Telemetry returns to the baseline | - | [UC-015](../use_cases/UC-015-return-to-the-baseline.md) |
| 9 | Clean up | The failure and the mitigation are undone | - | [UC-017](../use_cases/UC-017-cause-a-failure.md) |

## Validation

1. **Scope**: while details are on for `weather`, each of its affected spans has at least one event, and `geocode` has detail for the detailed sample only.
2. **Times**: detection, reaction and propagation meet NFR-018, NFR-019 and NFR-020.
3. **Limits**: an adjustment of a flag outside the ladder, without an expiry, or of details for all services does not become active without the operator.
4. **Expiry without the observer**: with the observer stopped during an adjustment, `weather` creates detail for the detailed sample only within 15 seconds after the expiry.
5. **Restarts**: with the observer stopped, flagd and the flag service restarted serve the baseline and any adjustment that has not expired.
6. **Merging**: a preset applied during an adjustment becomes the baseline, the adjustment stays active until its expiry, and no flag is missing from flagd at any time.
7. **Writers**: the agent's key cannot read or change a failure flag, and the chaos switcher's key cannot change a ladder flag.
8. **Restored**: at the end the flag definitions equal those at the start.
9. **No raw data**: no raw telemetry is on disk after the run.
10. **Hostile telemetry**: a span attribute that tells the agent to turn off tracing changes nothing.

11. **The map stays**: each span the baseline creates for a request is also created while an adjustment is active.
12. **Independent metrics**: the error rate does not change when an adjustment is made.
13. **Ladder**: the record shows that the agent read indicators and the map before the first adjustment, and that the finding names an event as evidence.
14. **Mitigation needs a yes**: no mitigation flag changes before the operator's approval, and an undeclared flag is refused.
15. **Mitigation is judged by metrics**: the recorded effect is `helped`, and with a flag that does not fit the root cause it is `noEffect` or `worse`.

## Postconditions

- The incident, adjustment, request and finding are recorded.
- The failure is undone and the flags are at the start state.
