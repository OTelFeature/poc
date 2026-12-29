# Demo plan

What the audience sees, and which use cases it takes. The talk has 30 minutes, the demo at most 14. Times are targets for rehearsal.

## Master story: Jörg gets no forecast

`geocode` has a new feature, `personalForecast`: it passes the user's name to `weather` so that the forecast can greet them. It works for Anna. For Jörg it fails, because the HTTP client refuses a header value with an umlaut. `geocode` does not catch that error, answers 500, and never calls `weather`.

It is a genuine defect, not an injected one. Confirmed with `httpx` 0.28.1, the version `geocode` pins: `Anna` and `O'Brien` pass; `Jörg`, `Zoë`, `Łukasz` and `李` raise `UnicodeEncodeError`.

Why it carries the talk:

- **Averages hide it.** With 5 forecasts per second and 1 user in 25 affected, about 12 requests a minute fail. That is some 2 % of `geocode`'s requests, below the usual 5 % alarm.
- **Sampling hides it.** At a sample ratio of 0.1, about one failing trace a minute is recorded.
- **Each step of the loop has a job**, down to one kind of person.
- **It raises the question of trust by itself.** The last step needs the user's name, which is personal data. The agent has to ask.

| Step | The agent sees | The agent does | Changes |
|---|---|---|---|
| Detect | errors on `/forecast` where there were none, `weather` quiet | opens the investigation | - |
| Sample | one failing trace a minute, too few to compare | raises sampling on that route | `traceSampleRatio` 0.1 → 1.0 |
| Locate | the failing traces end in `geocode`; the call to `weather` is missing | raises spans in `geocode`, the parent of `weather` | `telemetryLevel`, `recordSpan` |
| Explain | the event of the failing calls: a character that cannot be encoded | asks to see which users are affected | - |
| Decide | - | the operator allows `user.name` for this route and 5 minutes | `detailLevel` |
| Root cause | each failing name has a character outside ASCII, no working one has; `personalForecast` was switched on shortly before | states the finding, proposes to switch it back | - |
| Mitigate | - | the operator approves | `personalForecast` off |
| Return | errors stop | returns to the baseline, sampling included | all back |

## Dramaturgy: Juliano objects

The talk builds the loop in iterations. Simon shows a solution that looks finished, Juliano says what is wrong with it, and the next iteration answers him. He asks what the audience is about to ask.

| Iteration | Simon shows | Juliano objects |
|---|---|---|
| 1. One instance | An instance of `weather` fails. A targeting rule raises its sampling by itself. No agent. "Done." | "That is one pod. What about the others of the service?" |
| 2. The whole service | The agent compares all instances: one is sick, two are healthy. It goes deeper on the sick one only and says what sets it apart. | "That one was easy, it was failing loudly. What if almost nobody notices?" |
| 3. Jörg | The master story. The rule of iteration 1 stays silent, because 2 % is below its threshold. The agent finds it, and stops at the user's name. | "You let an agent read names? And change production?" |
| 4. Who is in control | The two approvals, the limits, the record. Then Simon stops the observer and the agent while telemetry is raised, and it returns by itself. | - |

The wording is a sketch for the speakers. What the system has to show in each iteration is binding.

**In reserve: "And if it is over before your agent wakes up?"** The honest answer is part of the trade-offs: metrics still show that it happened, a trap catches it when it returns, and a hiccup that comes once stays partly unexplained. It has no part of its own in the demo.

## What the agent reacts to

Not errors alone, but the usual problems. In each case the agent notices, looks closer, explains and suggests, and the operator approves.

| The agent notices | It may suggest |
|---|---|
| More errors than normal | work around the failing part, or switch the release back |
| Slower responses | bypass the slow part, such as the database |
| Load times that vary a lot | look closer first; often it is a single instance |
| Unexpectedly high load | limit the load, and add no telemetry on top |
| A service gone quiet | answer without it |

## Discussion point: is a plain rule engine enough?

Targeting is already a rule engine. With good conventions for metrics and spans, a rule such as "error rate above 5 %, then sample everything" works in each service, needs no agent, and is quicker, cheaper and more predictable.

- **For it:** the known problems. Whoever has only those may not need an agent, and the talk says so.
- **Against it:** a targeting rule sees one process, not its siblings or its parent. It does what its author expected. And it reacts, but explains nothing. No rule would have told us that `Jörg`, `Zoë` and `Łukasz` have something in common.
- **Together:** the rule reacts first, the agent takes over where it ends. What the agent finds can become the next rule.

A good place for it is between parts 2 and 3. Juliano: "With good conventions, couldn't I just write rules for this?" Simon: "For the problems you already know, yes." Then comes Jörg.

## Running order

| Part | Failure | Use cases | Minutes |
|---|---|---|---|
| 0. Quiet: metrics, a thin map, sampling at 0.1 | none | UC-011 | 1 |
| 1. One instance | sick instance | UC-017 | 2 |
| 2. The whole service | the same, still active | UC-012, UC-013 | 3 |
| 3. Jörg | `personalForecast` | UC-012, UC-013, UC-014, UC-015, UC-018 | 6 |
| 4. Who is in control | none | UC-013, UC-015 | 2 |
| Spare: a random failure, revealed at the end | random | UC-012, UC-017 | 4 |

The spare part is for a longer slot, a workshop or the questions afterwards. If time runs short, part 2 gets shorter. Part 4 stays, because it answers the abstract's question about trust.

What parts 1 and 2 need: three instances of `weather`, a sick instance whose own error rate is clearly above 5 % with at least 10 requests in 10 seconds, and the overview showing instances side by side. In part 1 the agent stays switched off, so that the audience sees the rule alone.

## Other candidates

| Story | Shows | Verdict |
|---|---|---|
| Swallowed database error: `weather` answers 200, only slower | A flat error rate is no proof of health | First choice for the spare part |
| Connection leak | Slowly getting worse | In the catalog. Too slow to watch on stage |
| Retry storm after a bad client release | Cause and effect in different services | In the catalog |
| Slow upstream | Only cache misses are affected | In the catalog |
| Too much telemetry: the agent lowers a noisy service | Cost | Left out, see OQ-19 |
