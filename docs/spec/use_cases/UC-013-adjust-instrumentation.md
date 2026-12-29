# Use Case: Adjust instrumentation

## Overview

**Use Case ID:** UC-013  
**Use Case Name:** Adjust instrumentation  
**Primary Actor:** Agent  
**Secondary Actors:** Flag service  
**Goal:** The agent temporarily gets more traces, spans, attributes, events or logs from a chosen scope, within limits it cannot change.  
**Trigger:** The agent asks for an adjustment.  
**Status:** Draft  
**Requirements:** FR-037, FR-038, FR-039, FR-043, FR-048, FR-053, FR-054, FR-057, FR-058, FR-060, FR-062, FR-063, FR-066, NFR-020, NFR-030, NFR-024, C-019, C-020, C-026, C-027  
**Work Items:** none yet  
**Test Cases:** TC-009, TC-011  
**Script Beat:** agentic loop: The whole service; Jörg  

## Preconditions

- The loop is ready (UC-010).

## Main Success Scenario

1. The agent names the scope, the rung, the duration and the reason.
2. The observer passes the adjustment to the flag service.
3. The flag service checks it against the agent's limits.
4. The flag service places the condition with its expiry before the baseline's rule in each flag of the rung, and removes the adjustment it replaces.
5. flagd receives the merged configuration and serves it.
6. The observer confirms the change with flagd and records it.
7. The services in scope create the additional telemetry, correlated with their spans.
8. The observer confirms to the agent that it arrives.

## Alternative Flows

### A1: Beyond the agent's authority

**Trigger:** The adjustment exceeds a limit that the operator may approve (step 3)  
**Flow:**

1. The observer raises a request to the operator (UC-014).
2. Use case continues at step 4 when approved. Otherwise the use case ends.

### A2: Never allowed

**Trigger:** The adjustment breaks a limit in the *Never* column, or the loop is stopped (step 3)  
**Flow:**

1. The flag service refuses and names the limit. The observer records the refusal.
2. Use case ends.

### A3: The operator changes the baseline

**Trigger:** The operator changes a flag while an adjustment is active (step 7)  
**Flow:**

1. The flag service takes the new baseline and keeps the adjustment in front of it until its expiry.
2. Use case continues at step 8.

### A4: flagd does not serve the change

**Trigger:** flagd does not serve the change within 10 seconds (step 6)  
**Flow:**

1. The observer removes the adjustment and reports the failure to the agent.
2. Use case ends.

### A5: Too much telemetry

**Trigger:** The telemetry rate exceeds the limit while the adjustment is active (step 8)  
**Flow:**

1. The observer removes the adjustment and tells the agent.
2. Use case ends.

## Postconditions

### Success Postconditions

- Only the services in scope create more telemetry.
- The adjustment has an expiry that applies without the observer.

### Failure Postconditions

- The flags have the values of the baseline.

## Business Rules

### BR-001: The flag service enforces the limits

The limits in the [entity model](../entity_model.md#limits) hold for each adjustment, whatever the agent or the text it read says. The agent cannot change them, and neither can the observer.

### BR-002: The expiry is part of the rule

The expiry stands in the targeting rule, so each service ends the adjustment itself. This holds while the clocks of the services and the flag service agree within 5 seconds.

### BR-003: Changes do not collide

Each writer's change is kept apart and merged by the flag service. No writer can overwrite, delete or hide another's.

### BR-004: Requests in flight

An adjustment applies to a request that is already running from that moment on. New spans and events still belong to its trace.

### BR-005: Narrower replaces wider

One adjustment is active at a time. Replacing it is one change of the configuration, so there is no moment without telemetry in the narrower scope.

### BR-006: The reflex stays

An adjustment never switches the reflex off. When both apply, the higher ratio counts.
