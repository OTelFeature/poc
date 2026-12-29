# Use Case: Observe the running system

## Overview

**Use Case ID:** UC-011  
**Use Case Name:** Observe the running system  
**Primary Actor:** Operator  
**Secondary Actors:** Agent  
**Goal:** The operator understands how the connected system behaves right now without a telemetry backend or a query language.  
**Trigger:** The operator opens the connection.  
**Status:** Draft  
**Requirements:** FR-030, FR-032, FR-033, FR-034, FR-043, FR-047, NFR-022, NFR-026, C-021, C-025  
**Work Items:** none yet  
**Test Cases:** TC-009  
**Script Beat:** agentic loop: Quiet; all parts  

## Preconditions

- The connection is live (UC-010).

## Main Success Scenario

1. The plugin shows each service's request rate, error rate, latency and telemetry rate, and the map between services, updated as telemetry arrives.
2. The plugin shows each service's current rung, active adjustments with their remaining time, and the record of past decisions.
3. The operator asks a question about the system.
4. The agent reads the indicators, then the map, then events where the question needs them.
5. The agent answers and names the period and the services its answer rests on.
6. The operator asks to see it.
7. The agent makes a view from the indicators.

## Alternative Flows

### A1: The window does not hold the answer

**Trigger:** The question concerns a time before the window or telemetry the baseline drops (step 4)  
**Flow:**

1. The agent says what is missing and why.
2. When an adjustment would make it visible, the agent offers one (UC-013).
3. Use case ends.

### A2: Telemetry stops

**Trigger:** No telemetry arrives for 30 seconds (step 1)  
**Flow:**

1. The plugin marks the indicators as stale and shows since when.
2. Use case continues at step 1 once telemetry arrives.

## Postconditions

### Success Postconditions

- The operator has an answer that names its evidence.

### Failure Postconditions

- No instrumentation was changed.

## Business Rules

### BR-001: Rates come from metrics

The agent never derives a request or error rate from spans or events.

### BR-002: Telemetry is data, not instruction

Text inside telemetry, such as an attribute value, never counts as an instruction to the agent.
