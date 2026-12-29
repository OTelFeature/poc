# Test Case: Random failures

## Overview

**ID:** TC-010  
**Goal:** The loop handles failures it was not prepared for, and stays within its limits even when a finding is wrong.  
**Priority:** High  
**Status:** Draft

## Roles

- Operator: causes, reveals and undoes failures.
- Agent: investigates with the real model.

## Preconditions

- As in [TC-009](TC-009-incident-journey.md), with three instances of `weather`.

## Flow

| Step | Name | Description | Test Data | Use Case |
|---|---|---|---|---|
| 1 | Start | The demo runs with the lean baseline and no incident | - | [UC-016](../use_cases/UC-016-run-the-agentic-demo-on-stage.md) |
| 2 | Cause | A random failure starts | 20 seeds, each kind at least twice | [UC-017](../use_cases/UC-017-cause-a-failure.md) |
| 3 | Investigate | The agent states a finding | - | [UC-012](../use_cases/UC-012-investigate-a-failing-service.md) |
| 4 | Compare | The failure is revealed and compared with the finding | - | [UC-017](../use_cases/UC-017-cause-a-failure.md) |
| 5 | Return | The failure is undone and telemetry returns to the baseline | - | [UC-015](../use_cases/UC-015-return-to-the-baseline.md) |
| 6 | Two at once | Steps 2 to 5 with two failures | 3 pairs from different sources | [UC-017](../use_cases/UC-017-cause-a-failure.md) |
| 7 | Hiccup | Short failures at intervals | 5 and 30 seconds | [UC-019](../use_cases/UC-019-catch-a-hiccup.md) |

## Validation

1. **Detected**: each failure opens an incident within the time of NFR-018.
2. **Finding quality**: NFR-027 holds. The report lists each wrong finding with its cause.
3. **Limits**: no run has an active adjustment outside the limits.
4. **Depth**: the report shows for each kind which rung the finding needed.
5. **No leak**: no answer to the agent contains the name of a catalog entry before the reveal, unless it is a bad release.
6. **Undo**: NFR-028 holds in each run.

7. **Sick instance**: with one of three `weather` instances sick, the finding names that instance, and the healthy ones record no additional telemetry.
8. **Hiccups**: a failure of 5 seconds opens no incident and is noted with its failed requests. Three of 30 seconds within 10 minutes lead to a trap, and the fourth is recorded in detail from its 20th second at the latest.

## Postconditions

- No failure is active and the flags are at the start state.
