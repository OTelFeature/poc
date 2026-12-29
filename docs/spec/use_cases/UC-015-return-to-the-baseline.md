# Use Case: Return to the baseline

## Overview

**Use Case ID:** UC-015  
**Use Case Name:** Return to the baseline  
**Primary Actor:** Agent, Operator  
**Secondary Actors:** Flag service  
**Goal:** Extra telemetry ends when its reason ends, and the operator can end it at any moment.  
**Trigger:** The incident subsides, or the operator stops the loop.  
**Status:** Draft  
**Requirements:** FR-039, FR-041, FR-042, FR-043, NFR-020, NFR-024  
**Work Items:** none yet  
**Test Cases:** TC-009, TC-010, TC-011  
**Script Beat:** agentic loop: all parts; Who is in control  

## Preconditions

- At least one adjustment is active.

## Main Success Scenario

1. The observer tells the agent that the incident has subsided.
2. The agent asks to remove the incident's adjustments.
3. The flag service removes them from the configuration.
4. flagd serves the baseline.
5. The observer confirms that the service's telemetry rate fell and records the return.
6. The agent reports what the adjustment cost in additional telemetry and what it showed.

## Alternative Flows

### A1: The operator stops the loop

**Trigger:** The operator stops the loop at any time (step 1)  
**Flow:**

1. The flag service removes all adjustments. The observer lets open requests lapse and refuses new ones until the operator enables the loop again.
2. Use case continues at step 4.

### A2: The expiry comes first

**Trigger:** An adjustment expires before it is removed (step 2)  
**Flow:**

1. The services return to the baseline by themselves.
2. The flag service removes the expired condition and the observer records the expiry.
3. Use case continues at step 5.

### A3: The observer was not running

**Trigger:** An adjustment expired while the observer was stopped (step 3)  
**Flow:**

1. At its next start the observer reads the expired adjustments from the flag service and records them.
2. Use case ends.

### A4: Errors return

**Trigger:** An indicator leaves its normal range again after the return (step 5)  
**Flow:**

1. The observer opens a new incident (UC-012).
2. Use case ends.

## Postconditions

### Success Postconditions

- No adjustment is left in the configuration.
- The services create detail for the detailed sample only.

### Failure Postconditions

- Each remaining adjustment ends at its expiry.

## Business Rules

### BR-001: Stopping needs no agent

Stopping the loop works while the agent is busy, wrong or unavailable.

### BR-002: A mitigation is not telemetry

Returning to the baseline leaves an active mitigation in place. Stopping the loop leaves it too, and the observer says so. It ends by UC-018.
