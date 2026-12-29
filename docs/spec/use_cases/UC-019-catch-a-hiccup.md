# Use Case: Catch a hiccup

## Overview

**Use Case ID:** UC-019  
**Use Case Name:** Catch a hiccup  
**Primary Actor:** Agent  
**Secondary Actors:** Flag service  
**Goal:** The agent explains a problem that is over before anyone can look at it.  
**Trigger:** The observer has noted the third hiccup of the same kind within 10 minutes.  
**Status:** Draft  
**Requirements:** FR-039, FR-043, FR-065, FR-067, FR-068, C-025  
**Work Items:** none yet  
**Test Cases:** TC-010  
**Script Beat:** agentic loop: none (in reserve for questions)  

## Preconditions

- The loop is ready (UC-010) and the loop is enabled.
- The hiccups are over and no incident is open for the service.

## Main Success Scenario

1. The observer gives the agent the hiccups with their times, instances and sizes.
2. The agent looks for a pattern: the same instance, the same route, a regular interval.
3. The agent reads what the window still holds from those moments, the detailed sample included.
4. The agent sets a trap for the instance or service (UC-013).
5. The hiccup returns and the instance raises its telemetry by itself.
6. The observer tells the agent that the trap has caught something.
7. The agent reads the details and states a finding.
8. The agent removes the trap.

## Alternative Flows

### A1: The window already explains it

**Trigger:** The remaining telemetry shows the cause (step 3)  
**Flow:**

1. The agent states the finding without a trap.
2. Use case ends.

### A2: It does not return

**Trigger:** The trap expires without having caught anything (step 5)  
**Flow:**

1. The agent records when and where the hiccups happened and that their cause is unknown.
2. Use case ends.

### A3: Too short for the trap

**Trigger:** A hiccup returns and ends before the trap acts (step 5)  
**Flow:**

1. The observer notes that the trap missed it.
2. The agent proposes to raise the sampling and details of one instance until the next hiccup, which exceeds its authority (UC-014).
3. Use case continues at step 5 when approved. Otherwise it continues at A2.

### A4: It becomes an incident

**Trigger:** The hiccup lasts until an adjustment by the agent could take effect (step 5)  
**Flow:**

1. It is an ordinary incident. The observer hands the hiccups and the trap over to the investigation (UC-012).
2. Use case ends.

## Postconditions

### Success Postconditions

- The hiccups have a finding, and no trap is waiting.

### Failure Postconditions

- The hiccups are recorded, and the trap ends at its expiry.

## Business Rules

### BR-001: No guess for a single hiccup

A hiccup that happened once is reported as noted, without a cause, unless the telemetry at hand shows one.
