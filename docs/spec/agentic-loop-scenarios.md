# Error scenarios for the demo

**For discussion between Simon and Juliano. Nothing here is agreed yet.** The talk has 20 minutes in total, with room for two scenarios: about 4 minutes for the first and 5 for the second. A spare is for the questions afterwards. The [demo plan](agentic-loop-demo.md) shows how they fit into the talk.

## Overview

| # | Scenario | The point it makes | Proposed for | Simon | Juliano |
|---|---|---|---|---|---|
| S1 | One sick pod | One pod knows only itself. Somebody has to compare | **Stage, opening** | open | open |
| S2 | The user with an umlaut in the name | A failure for a few people, invisible in averages. This is where the agent earns its place | **Stage, main story** | open | open |
| S3 | The error nobody reports | Everything answers 200, and still something is broken | **Spare** | open | open |
| S4 | Sudden high load | More telemetry is not always the answer | Alternative spare | open | open |
| S5 | Responses vary wildly | The average looks fine, the experience does not | Not on stage | open | open |
| S6 | The release that retries forever | Cause and effect are in different services | Not on stage | open | open |

## S1: One sick pod

- **What breaks:** one of three `weather` instances fails, the other two are healthy.
- **What the audience sees:** the sick pod raises its own sampling through a targeting rule. Juliano asks about the others.
- **What the agent does:** compares all three, looks closer at the sick one only, and says what sets it apart.
- **What helps:** the spans show a flag that is active on this pod only. The agent switches it back by itself.
- **Needs:** three instances of `weather`; today there is one.

## S2: The user with an umlaut in the name

Jörg is an invented user. He stands for everybody whose name contains a character such as ö, ë or Ł.

- **What breaks:** a new feature passes the user's name along. It works for Anna and fails for Jörg, Zoë and Łukasz.
- **What the audience sees:** about 2 % errors, too few for the usual alarm, and hardly any failing trace, because only 1 in 10 is recorded.
- **What the agent does:** raises sampling, finds where it fails, **asks before it looks at names**, and sees that all of them contain a special character.
- **What helps:** the spans show that all failing requests used the new feature's flag. The agent switches it back by itself.
- **Needs:** users with names, and the new feature behind a flag.
- **Checked:** the defect is real. The HTTP client that `geocode` uses refuses such names.

## S3: The error nobody reports

- **What breaks:** the database rejects queries. `weather` catches the error, asks the upstream API instead and answers 200.
- **What the audience sees:** no errors at all, only slower responses.
- **What the agent does:** notices the slowness, sees an unusual path through the services, turns on events, and finds the swallowed error.
- **What helps:** bypass the database until it is repaired.
- **Needs:** events in `weather`, and a flag to bypass the database.
- **To check:** that the slowdown is large enough to see. The behaviour is taken from the code, not measured.

## S4: Sudden high load

- **What breaks:** five times the usual requests.
- **What the audience sees:** more load, then slower responses, then errors.
- **What the agent does:** recognizes the load as the cause and deliberately adds **no** telemetry.
- **What helps:** limit the load.
- **Needs:** a load spike in the load generator, and a flag to limit load.

## S5: Responses vary wildly

- **What breaks:** the way to the database is sometimes quick, sometimes slow.
- **What the agent does:** compares slow and quick requests and finds the difference.
- **What helps:** bypass the database.
- **Why not on stage:** hard to see in a few minutes, and close to S3.

## S6: The release that retries forever

- **What breaks:** a new client retries without a limit and floods the next service.
- **What the agent does:** traces the load back to the service that causes it.
- **What helps:** switch the release back.
- **Why not on stage:** needs more explanation than the slot allows.

## Questions for the discussion

1. Are S1 and S2 the right two? With 20 minutes in total, is one of them enough?
2. Which spare: S3, S4, or a random failure that neither of us knows?
3. S2: may the agent see user names after approval, or is that the wrong signal for this audience?
4. The agent switches a bad flag back without asking. Is that the message we want, and are the limits clear enough: only flags seen on failing requests, only back to the default?
5. Which scenario from practice is missing?
6. Juliano: can Dash0's AI find the cause from the narrowed-down data, and could it call our flag service? If so, we could ask it the same question as our agent, once with the quiet telemetry and once with the raised one, to show what the detail is worth. An extra, not the main path.
7. Juliano: how does this fit with Telemetry Policy? Is our reading in the [discussion point](agentic-loop-demo.md#discussion-point-why-not-opamp) right, and do we want it in the talk?
8. Is a plain rule engine enough for S1, S4 and S5? See the [discussion point](agentic-loop-demo.md#discussion-point-is-a-plain-rule-engine-enough).
