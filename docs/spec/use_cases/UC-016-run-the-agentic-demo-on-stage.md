# Use Case: Run the agentic demo on stage

## Overview

**Use Case ID:** UC-016  
**Use Case Name:** Run the agentic demo on stage  
**Primary Actor:** Operator  
**Goal:** The operator shows the whole loop live within the talk, following the [demo plan](../agentic-loop-demo.md), and can repeat it.  
**Trigger:** The operator starts the demo.  
**Status:** Draft  
**Requirements:** FR-044, FR-045, NFR-019, NFR-025, C-017, C-021, C-023, C-024  
**Work Items:** none yet  
**Test Cases:** TC-010, TC-011  
**Script Beat:** agentic loop: all  

## Preconditions

- The loop is ready (UC-010).
- The laptop is online.

## Main Success Scenario

1. The operator opens Dash0, and the observer's overview for the approvals.
2. Both show the quiet baseline and no incident.
3. With the agent switched off, the operator makes one instance of `weather` sick, and that instance raises its own sampling.
4. The operator switches the agent on. It compares the instances, adjusts the sick one and states a finding (UC-012).
5. The agent switches the flag back that made it sick, and telemetry returns to the baseline (UC-018, UC-015).
6. The operator switches `personalForecast` on, and users with an umlaut in their name start to fail.
7. The agent investigates, asks for the user's name, and states a finding (UC-012, UC-014).
8. The agent switches `personalForecast` back by itself (UC-018).
9. The indicators return to normal and telemetry returns to the baseline. The operator opens the failing trace and the agent's trace in Dash0.
10. The operator resets the demo.

## Alternative Flows

### A1: Network or model fails

**Trigger:** The agent does not respond within 60 seconds (step 4, 7)  
**Flow:**

1. The operator shows the recorded run of that part.
2. Use case continues at step 9.

### A2: The finding is wrong

**Trigger:** The finding does not match the failure (step 4, 7)  
**Flow:**

1. The operator shows from the record where the agent went wrong. The limits held all the same.
2. The operator undoes the failure.
3. Use case continues at step 9.

### A3: Time for a random failure

**Trigger:** There is time left or somebody asks for it (step 9)  
**Flow:**

1. The operator causes a random failure, lets the agent investigate, reveals the failure and compares it with the finding (UC-017).
2. Use case continues at step 9.

### A4: Dash0 cannot be reached

**Trigger:** Dash0 does not load or shows no new data (step 1)  
**Flow:**

1. The operator shows the same traces in Aspire.
2. Use case continues at step 3.

## Postconditions

### Success Postconditions

- The audience saw each part of the loop.
- The system is back at the start state.

### Failure Postconditions

- The reset command restores the start state.

## Business Rules

### BR-001: The agent is not told about the failure

Nothing given to the agent names the active failure, the failure catalog, the chaos switcher or the demo script.
