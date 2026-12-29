# Use Case: Mitigate a failure

## Overview

**Use Case ID:** UC-018  
**Use Case Name:** Mitigate a failure  
**Primary Actor:** Agent, Operator  
**Secondary Actors:** Flag service  
**Goal:** Users are served again before the root cause is repaired, by switching a flag that the application offers.  
**Trigger:** The agent has a finding, or the operator picks a mitigation flag.  
**Status:** Draft  
**Requirements:** FR-040, FR-043, FR-055, FR-056, FR-058, NFR-020, C-025, C-029  
**Work Items:** none yet  
**Test Cases:** TC-009, TC-011  
**Script Beat:** agentic loop: Jörg: switching the release back  

## Preconditions

- An incident is open.
- The operator declared at least one mitigation flag for the demo stack.

## Main Success Scenario

1. The agent compares the root cause with the declared [mitigation flags](../entity_model.md#mitigation-flags).
2. The agent proposes one, with its effect, its downside and the finding behind it.
3. The operator approves (UC-014).
4. The flag service switches the flag and flagd serves it.
5. The observer compares the indicators before and after, and records the effect.
6. The agent reports whether the mitigation helped.
7. The operator repairs the root cause.
8. The operator undoes the mitigation.
9. The observer confirms that the indicators stay normal.

## Alternative Flows

### A1: The root cause is a bad release

**Trigger:** The finding names a feature flag that changed shortly before the incident (step 1)  
**Flow:**

1. The agent proposes to switch that flag back.
2. Use case continues at step 3. After step 6 the use case ends, because switching back removes the root cause.

### A2: Operator declines

**Trigger:** The operator declines or does not answer (step 3)  
**Flow:**

1. No flag changes and the agent goes on observing.
2. Use case ends.

### A3: It does not help

**Trigger:** The indicators are not back in their normal range after 60 seconds (step 5)  
**Flow:**

1. The observer records that it had no effect, or made things worse.
2. The flag service restores the flag's previous value.
3. The agent treats its finding as unconfirmed and continues the investigation (UC-012).
4. Use case ends.

### A4: The root cause is still there

**Trigger:** The indicators leave their normal range after the mitigation was undone (step 9)  
**Flow:**

1. The observer offers the operator to switch the mitigation on again.
2. Use case continues at step 7 when the operator accepts. Otherwise the use case ends.

## Postconditions

### Success Postconditions

- The indicators are in their normal range.
- Each workaround is undone. A bad release stays switched back.

### Failure Postconditions

- No mitigation flag changed without the operator's approval.
- An active mitigation is visible in the overview with its age.

## Business Rules

### BR-001: Behaviour needs a person

The agent never switches a mitigation flag on its own, however sure it is.

### BR-002: Metrics judge

Whether a mitigation helped is decided from the indicators, not by the agent.

### BR-003: No automatic expiry

A mitigation does not end by itself, because the failure would return unannounced. Telemetry adjustments do end by themselves (UC-013 BR-002).

### BR-004: Support, not proof

A mitigation that helps supports the finding behind it. It is no proof, because a workaround can fit more than one root cause.
