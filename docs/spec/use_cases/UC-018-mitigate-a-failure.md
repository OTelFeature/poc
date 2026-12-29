# Use Case: Mitigate a failure

## Overview

**Use Case ID:** UC-018  
**Use Case Name:** Mitigate a failure  
**Primary Actor:** Agent, Operator  
**Secondary Actors:** Flag service  
**Goal:** Users are served again before the root cause is repaired, by switching the flag back that causes the failure, or by a workaround that the application offers.  
**Trigger:** The agent has a finding, or the operator picks a mitigation flag.  
**Status:** Draft  
**Requirements:** FR-040, FR-043, FR-055, FR-056, FR-070, FR-071, FR-058, NFR-020, C-025, C-029  
**Work Items:** none yet  
**Test Cases:** TC-009, TC-011  
**Script Beat:** agentic loop: Jörg: switching the release back  

## Preconditions

- An incident is open.
- The services record their flag evaluations on the spans (UC-007).

## Main Success Scenario

1. The agent finds on the spans of failing requests a flag that is not at its default value and fits the finding.
2. The agent states why it takes this flag for the root cause.
3. The agent asks the flag service to switch it back to its default value.
4. The flag service checks the limits, switches the flag, and flagd serves it.
5. The observer compares the indicators before and after, and records the effect.
6. The agent reports what it switched, why, and whether it helped.

## Alternative Flows

### A1: No flag is the cause

**Trigger:** The root cause is not a flag, such as a broken connection (step 1)  
**Flow:**

1. The agent proposes a declared [mitigation flag](../entity_model.md#mitigation-flags) that works around it, with its downside.
2. The operator approves (UC-014).
3. The flag service switches it, and the observer records the effect.
4. The operator repairs the root cause and undoes the workaround. Use case ends.

### A2: Operator declines the workaround

**Trigger:** The operator declines or does not answer in A1 (step 1)  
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

### A4: The operator undoes it

**Trigger:** The operator does not agree with what the agent switched (step 6)  
**Flow:**

1. The operator restores the flag with one action.
2. The agent does not switch this flag again during the incident.
3. Use case ends.

## Postconditions

### Success Postconditions

- The indicators are in their normal range.
- A flag that was the cause stays switched back. A workaround is undone after the repair.

### Failure Postconditions

- No workaround was switched on without the operator's approval.
- An active mitigation is visible in the overview with its age.

## Business Rules

### BR-001: Back, but not elsewhere

On its own the agent switches only a flag that it saw on failing requests, only to its default value, and one at a time. Everything else that changes the application's behaviour needs the operator.

### BR-002: Metrics judge

Whether a mitigation helped is decided from the indicators, not by the agent.

### BR-003: No automatic expiry

A mitigation does not end by itself, because the failure would return unannounced. Telemetry adjustments do end by themselves (UC-013 BR-002).

### BR-004: Support, not proof

A mitigation that helps supports the finding behind it. It is no proof, because a workaround can fit more than one root cause.

### BR-005: A used flag is not a guilty flag

Working requests can use the same flag, as when a feature fails only for some users. That a flag was used is a hint. The agent switches it back only when it can say how the flag leads to the failure.
