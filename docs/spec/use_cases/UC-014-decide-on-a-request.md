# Use Case: Decide on a request

## Overview

**Use Case ID:** UC-014  
**Use Case Name:** Decide on a request  
**Primary Actor:** Operator  
**Secondary Actors:** Agent  
**Goal:** The operator decides about an adjustment beyond the agent's authority or a mitigation, knowing its effect and why it is wanted.  
**Trigger:** The observer raises a request.  
**Status:** Draft  
**Requirements:** FR-040, FR-043, FR-062  
**Work Items:** none yet  
**Test Cases:** TC-009, TC-011  
**Script Beat:** agentic loop: Jörg: the user's name, the mitigation  

## Preconditions

- An adjustment exceeds a limit that the operator may approve (UC-013 A1), or the agent proposes a mitigation (UC-018).

## Main Success Scenario

1. The observer shows the reason and what changes: for an adjustment the scope, rung, duration, exceeded limit and expected telemetry rate; for a personal attribute its name, the route and the duration; for a mitigation the flag, its effect and the finding behind it.
2. The operator approves.
3. The observer applies it as shown.
4. The observer records the operator, the answer and the time.
5. The agent continues with the result.

## Alternative Flows

### A1: Operator declines

**Trigger:** The operator declines (step 2)  
**Flow:**

1. The observer records the answer and tells the agent, with the operator's comment when there is one.
2. Use case ends.

### A2: No answer

**Trigger:** The operator does not answer within 5 minutes, or the incident subsides first (step 2)  
**Flow:**

1. The request lapses and the observer tells the agent.
2. Use case ends.

## Postconditions

### Success Postconditions

- What was approved is active. An adjustment has an expiry.

### Failure Postconditions

- No flag was changed.

## Business Rules

### BR-001: Silence is a no

A request without an answer is never applied.

### BR-002: An approval covers one request

It covers exactly what was shown and does not raise the agent's authority for later ones.

### BR-003: Personal values do not stay

Values of a personal attribute live in the window only. Findings, records and views describe what they have in common and never list them.
