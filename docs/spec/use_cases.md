# Use case diagram

Mermaid has no use case diagram type, so this is a flowchart in use case
notation: actors on the outside, use cases as rounded nodes inside the system
boundary, solid arrows for participation, dotted arrows for `include` and
`extend`.

```mermaid
flowchart LR
    operator["👤 Operator"]
    adopter["👤 Adopter"]
    flagd["⚙️ flagd"]
    flagsmith["⚙️ Flagsmith"]

    subgraph demo["OTelFeature demo"]
        UC001(["UC-001<br/>Switch tracing off and on at runtime"])
        UC002(["UC-002<br/>Drop noisy spans before they are created"])
        UC003(["UC-003<br/>Measure the savings of a drop rule"])
        UC004(["UC-004<br/>Target trace sampling by environment and service"])
        UC005(["UC-005<br/>Raise sampling while a service is failing"])
        UC006(["UC-006<br/>Inject upstream failures"])
        UC007(["UC-007<br/>See flag evaluations in the trace"])
        UC008(["UC-008<br/>Run the demo on stage"])
        UC009(["UC-009<br/>Try the demo from the public repository"])
    end

    operator --> UC001
    operator --> UC002
    operator --> UC003
    operator --> UC004
    operator --> UC005
    operator --> UC006
    operator --> UC007
    operator --> UC008
    adopter --> UC009

    UC001 --> flagd
    UC002 --> flagd
    UC004 --> flagd
    UC005 --> flagd
    UC006 --> flagd
    UC008 -. A4 .-> flagsmith

    UC005 -. include .-> UC006
    UC005 -. extend .-> UC004
    UC003 -. include .-> UC002
    UC008 -. include .-> UC001
    UC008 -. include .-> UC002
    UC008 -. include .-> UC004
    UC008 -. include .-> UC005
```

On stage, Simon and Juliano are the Operator and run the use cases through
flag presets (UC-008). There is no separate Speaker actor (Simon, 2026-10-16).

## Agentic loop

The agent is an actor outside the system boundary on purpose: what it asks for is input to be checked, first by the plugin and finally by the flag service. UC-017 belongs to the demo, not to the plugin.

```mermaid
flowchart LR
    operator["👤 Operator"]
    agent["🤖 Agent"]
    collector["⚙️ Collector"]
    fs["⚙️ Flag service"]
    chaos["⚙️ Chaos switcher"]

    subgraph plugin["Agentic telemetry loop"]
        UC010(["UC-010<br/>Connect a system"])
        UC011(["UC-011<br/>Observe the running system"])
        UC012(["UC-012<br/>Investigate a failing service"])
        UC013(["UC-013<br/>Adjust instrumentation"])
        UC014(["UC-014<br/>Decide on a request"])
        UC015(["UC-015<br/>Return to the baseline"])
        UC016(["UC-016<br/>Run the agentic demo on stage"])
        UC017(["UC-017<br/>Cause a failure"])
        UC018(["UC-018<br/>Mitigate a failure"])
        UC019(["UC-019<br/>Catch a hiccup"])
    end

    operator --> UC010
    operator --> UC011
    agent --> UC012
    agent --> UC013
    operator --> UC014
    agent --> UC015
    agent --> UC018
    agent --> UC019
    UC019 --> fs
    operator --> UC015
    operator --> UC016
    operator --> UC017

    UC010 --> collector
    UC010 --> fs
    UC011 --> agent
    UC012 --> collector
    UC013 --> fs
    UC014 --> agent
    UC015 --> fs
    UC017 --> chaos
    UC018 --> fs
    operator --> UC018

    UC012 -. include .-> UC013
    UC014 -. extend .-> UC013
    UC012 -. include .-> UC015
    UC019 -. include .-> UC013
    UC018 -. extend .-> UC012
    UC018 -. include .-> UC014
    UC016 -. include .-> UC012
    UC016 -. include .-> UC017
```
