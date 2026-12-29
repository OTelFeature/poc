# Use Case: Investigate a failing service

## Overview

**Use Case ID:** UC-012  
**Use Case Name:** Investigate a failing service  
**Primary Actor:** Agent  
**Secondary Actors:** Collector  
**Goal:** The agent finds the likely root cause of an incident, first wide and shallow, then narrow and deep, and only as far as the question needs.  
**Trigger:** The observer opens an incident for a service.  
**Status:** Draft  
**Requirements:** FR-030, FR-035, FR-036, FR-043, FR-047, FR-049, FR-053, FR-054, FR-060, FR-061, FR-062, FR-064, FR-065, FR-070, FR-072, FR-073, NFR-018, NFR-019, NFR-026, NFR-029, C-025  
**Work Items:** none yet  
**Test Cases:** TC-009, TC-010, TC-011  
**Script Beat:** agentic loop: The whole service; Jörg  

## Preconditions

- The loop is ready (UC-010) and the loop is enabled.

## Main Success Scenario

1. The observer gives the agent the incident: service, the indicator that left its normal range, start and current rung.
2. **Detect:** the agent compares the indicators of all services, and of the instances of the affected one.
3. The agent reads the affected lean spans and states what metrics and map do not explain.
4. **Locate:** the agent raises sampling and spans for the affected service (UC-013).
5. The Collector delivers the additional traces and spans.
6. The agent determines where the problem begins and which route it affects.
7. **Explain:** the agent replaces the adjustment with a narrower and deeper one, which adds attributes and events (UC-013).
8. The agent compares the attributes and events of affected calls with those of normal ones and names what only the affected ones share.
9. The agent states a finding: the likely root cause, its evidence and the deepest rung it needed.
10. The agent proposes a mitigation (UC-018).
11. The incident subsides.
12. The agent returns telemetry to the baseline (UC-015).

## Alternative Flows

### A1: The cause is clear earlier

**Trigger:** The telemetry at hand already shows the root cause (step 3, 6)  
**Flow:**

1. The agent goes no further down the ladder.
2. Use case continues at step 9.

### A2: The affected service is unclear

**Trigger:** Several services are affected and the map does not show where it begins (step 4)  
**Flow:**

1. The agent raises spans for all services for a short time (UC-013).
2. Use case continues at step 5.

### A3: The problem begins elsewhere

**Trigger:** The spans point to the parent service or to a called service (step 6)  
**Flow:**

1. The agent moves the scope to that service, or to the service with its parent.
2. Use case continues at step 7.

### A4: Attributes and events do not explain it

**Trigger:** The comparison shows no cause (step 8)  
**Flow:**

1. The agent turns on logs in the same scope (UC-013) and reads those of affected traces.
2. When they show no cause either, the agent states what it ruled out and what the operator can check.
3. Use case continues at step 9.

### A5: Adjustment not available

**Trigger:** The adjustment is refused or declined (step 4, 7)  
**Flow:**

1. The agent continues with the telemetry it has, the detailed sample included, and says what it could not see.
2. Use case continues at step 9.

### A6: Agent unavailable

**Trigger:** The agent does not take up the incident within 60 seconds (step 1)  
**Flow:**

1. The observer shows the incident to the operator as not investigated.
2. Use case ends.

### A7: Another service is affected

**Trigger:** Another incident opens while this one is open (step 5)  
**Flow:**

1. The observer adds it to the running investigation.
2. The agent decides from the map whether both share one root cause. When they do not, it states one finding for each.
3. Use case continues at step 6.

### A8: Too few affected traces

**Trigger:** The failure is rare and the sample holds fewer than five affected traces (step 3)  
**Flow:**

1. The agent raises sampling alone, for the affected route or service (UC-013).
2. Use case continues at step 4 once enough affected traces have arrived.

### A9: Only some users are affected

**Trigger:** Affected and normal calls differ in nothing that is captured (step 8)  
**Flow:**

1. The agent names the personal attribute it needs and why, and asks for it (UC-014).
2. When the operator approves, the agent compares its values and describes what the affected ones have in common, without naming a person.
3. When the operator declines, the agent states what it could not determine.
4. Use case continues at step 9.

### A10: Only one instance is affected

**Trigger:** One instance is outside its normal range while its siblings are not (step 2)  
**Flow:**

1. The agent adjusts that instance alone and keeps a healthy sibling as the comparison (UC-013).
2. The agent looks first for what sets the instance apart: version, start time, node and connections.
3. Use case continues at step 5.

### A11: No mitigation fits

**Trigger:** No mitigation flag works around the root cause (step 10)  
**Flow:**

1. The agent says so and names what has to be repaired.
2. Use case continues at step 11.

## Postconditions

### Success Postconditions

- The incident has a finding with evidence.
- Telemetry is at the baseline.

### Failure Postconditions

- Each adjustment made has an expiry.
- The incident and what was tried are recorded.

## Business Rules

### BR-001: Detection is arithmetic

The observer opens and closes incidents by the rules in the [entity model](../entity_model.md#detection). The agent cannot open, close or suppress one.

### BR-002: A finding is a hypothesis

The agent presents a finding as likely, never as certain.

### BR-003: One rung at a time

The agent reads a rung before it asks for the next one. The observer answers with summaries first, and with single spans, attributes or events only when asked for them.

### BR-004: Success can hide a failure

A service that answers without errors can still be failing. The agent does not take a flat error rate as proof of health while another indicator is outside its normal range.

### BR-005: The work is visible as telemetry

The observer records each investigation as a trace of its own, linked to the failing traces, and adds a span with the finding to one of them. It leaves this telemetry out of its own indicators, so the agent never investigates itself. If Dash0 or Aspire cannot be reached, the investigation goes on.
