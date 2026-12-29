# Use Case: Cause a failure

## Overview

**Use Case ID:** UC-017  
**Use Case Name:** Cause a failure  
**Primary Actor:** Operator  
**Secondary Actors:** Chaos switcher  
**Goal:** The operator puts the connected system into real trouble that the agent does not know about, and can end it at any time.  
**Trigger:** The operator starts the chaos switcher's choice.  
**Status:** Draft  
**Requirements:** FR-050, FR-051, FR-052, FR-058, FR-059, NFR-027, NFR-028, C-028  
**Work Items:** none yet  
**Test Cases:** TC-009, TC-010  
**Script Beat:** agentic loop: One instance; spare part  

## Preconditions

- The connected system runs with normal traffic and no active failure.

## Main Success Scenario

1. The operator asks for a random failure.
2. The chaos switcher picks one from the [failure catalog](../entity_model.md#failure-catalog) and confirms only that a failure is active.
3. The chaos switcher switches it on, in the connections or through the flag service.
4. The connected system shows the effect.
5. The operator asks to reveal the failure.
6. The chaos switcher shows its kind, source and start time.
7. The operator undoes the failure.
8. The connected system recovers.

## Alternative Flows

### A1: Operator chooses the failure

**Trigger:** The operator names a kind, a source or a seed (step 1)  
**Flow:**

1. The chaos switcher picks within what was named, or takes the choice that belongs to the seed.
2. Use case continues at step 3.

### A2: No effect

**Trigger:** No indicator leaves its normal range within 60 seconds (step 4)  
**Flow:**

1. The chaos switcher tells the operator that the failure has no visible effect.
2. Use case continues at step 7.

### A3: Several failures

**Trigger:** The operator asks for a number of failures, or for changes at random intervals (step 1)  
**Flow:**

1. The chaos switcher picks failures of different components and switches them on, and off again, at random times. A failure can also be asked for as a hiccup of a few seconds that returns.
2. Use case continues at step 4.

### A4: The system does not recover

**Trigger:** A service is not back in its normal range within 60 seconds after the undo (step 8)  
**Flow:**

1. The operator resets the demo.
2. Use case ends.

### A5: The agent switched a bad release back

**Trigger:** A mitigation switches off the bad release that is the failure (step 4)  
**Flow:**

1. The chaos switcher counts the failure as ended and does not switch it on again.
2. Use case continues at step 5.

## Postconditions

### Success Postconditions

- No failure is active and the services were not restarted.

### Failure Postconditions

- The reset ends each failure.

## Business Rules

### BR-001: Kept from the agent

The agent learns neither the active failure nor that a chaos switcher exists. The flag service hides failure flags from the agent's key, the services do not record their evaluation, and the chaos switcher sends no telemetry to the plugin.

### BR-002: Genuine defects

A failure flag causes the defect itself. The errors, log records and events that follow are those the defect produces.

### BR-003: A bad release is visible

A bad release looks like any feature flag: the agent can see that it changed and when. Finding that connection is part of the investigation.
