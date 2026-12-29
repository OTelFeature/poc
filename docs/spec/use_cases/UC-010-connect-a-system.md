# Use Case: Connect a system

## Overview

**Use Case ID:** UC-010  
**Use Case Name:** Connect a system  
**Primary Actor:** Operator  
**Secondary Actors:** Collector, Flag service  
**Goal:** The operator links a running system to Pi so that its telemetry arrives and its instrumentation can be adjusted.  
**Trigger:** The operator adds a connection.  
**Status:** Draft  
**Requirements:** FR-028, FR-029, FR-031, FR-048, FR-049, FR-058, NFR-021, NFR-022, NFR-023, NFR-024, C-017, C-018, C-019, C-020, C-022, C-025, C-026  
**Work Items:** none yet  
**Test Cases:** TC-009  
**Script Beat:** agentic loop: set-up  

## Preconditions

- The system runs services with an OTelFeature extension, a Collector, and flagd fed by the flag service.

## Main Success Scenario

1. The operator names the connection and gives the address of the flag service and the agent's key.
2. The plugin reads the ladder flags, the declared mitigation flags and the agent's limits from the flag service.
3. The plugin shows the Collector configuration for this connection, including its address and secret.
4. The operator adds that configuration to the Collector.
5. The Collector sends telemetry to the plugin.
6. The plugin lists each service it recognizes and shows the connection as live.

## Alternative Flows

### A1: Flag service not usable

**Trigger:** The flag service is unreachable, rejects the key or lacks a ladder flag (step 2)  
**Flow:**

1. The plugin names the problem.
2. Use case continues at step 1.

### A2: Nothing arrives

**Trigger:** No telemetry arrives within 60 seconds after step 3 (step 5)  
**Flow:**

1. The plugin shows that it is waiting and the number of exports it rejected for a wrong secret.
2. Use case continues at step 4.

### A3: Metrics arrive too rarely

**Trigger:** A service's metrics arrive less often than every 5 seconds (step 6)  
**Flow:**

1. The plugin marks the service as too slow for detection and names the setting to change.
2. Use case ends.

## Postconditions

### Success Postconditions

- Telemetry arrives and the services are listed.
- No flag was changed.

### Failure Postconditions

- No flag was changed and the connected system runs as before.

## Business Rules

### BR-001: Raw telemetry stays in memory

Raw telemetry is held in the window only and is gone after 5 minutes or when Pi stops.

### BR-002: The system does not depend on the plugin

When the plugin is unreachable, the Collector drops what is meant for it and its other destinations are unaffected.

### BR-003: The baseline is lean

The connected services keep metrics on for each request, record lean spans for the sampled traces, and create detail for the detailed sample only ([entity model](../entity_model.md#baseline)).
