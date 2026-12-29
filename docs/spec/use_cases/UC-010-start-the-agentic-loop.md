# Use Case: Start the agentic loop

## Overview

**Use Case ID:** UC-010  
**Use Case Name:** Start the agentic loop  
**Primary Actor:** Operator  
**Secondary Actors:** Collector, Flag service  
**Goal:** The operator runs the demo stack with the agentic loop on top, without changing the stack of the first talk.  
**Trigger:** The operator starts the stack with the loop's compose file.  
**Status:** Draft  
**Requirements:** FR-028, FR-029, FR-031, FR-048, FR-049, FR-058, NFR-021, NFR-022, NFR-023, NFR-024, C-017, C-018, C-019, C-020, C-022, C-025, C-026  
**Work Items:** none yet  
**Test Cases:** TC-009  
**Script Beat:** agentic loop: set-up  

## Preconditions

- The images of the demo stack and the loop are on the machine.
- Access to the agent's model is configured.

## Main Success Scenario

1. The operator starts the stack with the loop's compose file.
2. The flag service loads the lean baseline and serves it to flagd.
3. `geocode` and `weather` start and get their flags from flagd as before.
4. The Collector sends its telemetry to the observer, in addition to Aspire.
5. The observer lists the services with their instances and shows that the loop is ready.

## Alternative Flows

### A1: Started without the loop

**Trigger:** The operator starts the stack without the loop's compose file (step 1)  
**Flow:**

1. The stack runs as in the first talk, with `flagd.json` as flagd's source.
2. Use case ends.

### A2: Nothing arrives

**Trigger:** No telemetry reaches the observer within 60 seconds (step 4)  
**Flow:**

1. The observer shows that it is waiting and the number of exports it rejected.
2. Use case ends.

### A3: No access to the model

**Trigger:** The agent's model does not answer (step 5)  
**Flow:**

1. The observer shows that the agent is unavailable. Indicators, incidents and the reflex work without it.
2. Use case ends.

## Postconditions

### Success Postconditions

- The loop is ready and the stack is at the lean baseline.

### Failure Postconditions

- `geocode` and `weather` serve requests as without the loop.

## Business Rules

### BR-001: Raw telemetry stays in memory

Raw telemetry is held in the window only and is gone after 5 minutes or when the observer stops.

### BR-002: The stack does not depend on the loop

When the observer is unreachable, the Collector drops what is meant for it. Aspire and Dash0 are unaffected.

### BR-003: The baseline is lean

`geocode` and `weather` keep metrics on for each request, record lean spans for the sampled traces, and create detail for the detailed sample only ([entity model](../entity_model.md#baseline)).
