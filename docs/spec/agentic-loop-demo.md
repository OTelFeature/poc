# Demo plan

What the audience sees, and which use cases it takes. The talk fills 20 minutes in total, a short recap of the first talk included. The demo runs in the background from start to end. Times are targets for rehearsal.

## What people take home

**Whoever is on call opens the incident and finds the data they need already there.** They do not search for the needle in the haystack, or for the car key in the lake. They start with the problem.

| | Without the loop | With the loop |
|---|---|---|
| When the on-call person arrives | much data, most of it about requests that worked, and the detail that matters was never recorded | the failing requests, with detail, next to normal ones to compare |
| First question | where do I look? | is this explanation right? |
| What is already done | nothing | the bad flag is switched back, or a workaround is suggested |

It holds for each reader: a person, our agent, or a vendor's AI. All of them do better with a small amount of the right data.

## Master story: Jörg gets no forecast

Jörg is an invented user of the demo. He stands for everybody whose name contains a character such as ö, ë or Ł.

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
| Root cause | each failing name has a character outside ASCII, no working one has; all of these requests used the flag `personalForecast`, and so did the working ones, so the flag alone is only a hint | states the finding | - |
| Fix | the failing requests all used `personalForecast` | switches it back by itself | `personalForecast` off |
| Return | errors stop | returns to the baseline, sampling included | all back |

## Dramaturgy: Juliano objects

The talk builds the loop in iterations. Simon shows a solution that looks finished, Juliano says what is wrong with it, and the next iteration answers him. He asks what the audience is about to ask.

| Iteration | Simon shows | Juliano objects |
|---|---|---|
| 1. One instance | An instance of `weather` fails. A targeting rule raises its sampling by itself. No agent. "Done." | "That is one pod. What about the others of the service?" |
| 2. The whole service | The agent compares all instances: one is sick, two are healthy. It goes deeper on the sick one only and says what sets it apart. | "That one was easy, it was failing loudly. What if almost nobody notices?" |
| 3. Jörg | The master story. The rule of iteration 1 stays silent, because 2 % is below its threshold. The agent finds it, stops at the user's name to ask, and switches the bad flag back by itself. | "You let an agent read names? And change production?" |
| 4. Who is in control | What it may do alone and what not, the record of each step, and how to undo it. Telemetry is already back to normal. | - |

The wording is a sketch for the speakers. What the system has to show in each iteration is binding.

**In reserve: "And if it is over before your agent wakes up?"** The honest answer is part of the trade-offs: metrics still show that it happened, a trap catches it when it returns, and a hiccup that comes once stays partly unexplained. It has no part of its own in the demo.

## What the agent reacts to

Not errors alone, but the usual problems. In each case the agent notices, looks closer and explains. A flag that causes the problem it switches back by itself. A workaround it suggests, and the operator approves.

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

## Discussion point: why not OpAMP?

OpAMP manages agents from a distance, most often Collectors. Where it controls a Collector, the filtering happens there: each service still creates and sends everything, all the time. **With flags the decision is made at the source**, before a span or event exists. What nobody needs is never created and never sent.

**Do not say that OpAMP can only filter in the Collector.** OpenTelemetry's Java contrib repository has an incubating module, [dynamic-control](https://github.com/open-telemetry/opentelemetry-java-contrib/tree/main/dynamic-control), that receives a new sampling rate over OpAMP inside the service. Somebody in the audience may work on it.

**Where it stands** (December 2026, from its [tracking issue](https://github.com/open-telemetry/opentelemetry-java-contrib/issues/2416)): the sampling rate can be changed at runtime. The log level, switching off single instrumentations and switching off whole signals are planned and not done. It is Java only.

**The idea behind it is broader.** It implements [Telemetry Policy](https://github.com/open-telemetry/opentelemetry-specification/pull/4738), a concept OpenTelemetry accepted in June 2026: small independent rules for telemetry that work the same in an SDK and in a Collector. It matches telemetry by its attributes, as our rules do. Three differences, as we read it. **To be checked by Juliano before anybody says them on stage:**

- **Turning up for a while.** When several policies match, the most restrictive one wins. That suits saving cost. Our loop needs the opposite: more detail, for a short time.
- **The application.** A policy cannot switch off the feature that causes the problem.
- **Deciding.** It says how a rule is applied, not who notices the problem and writes the rule.

So it is a relative, not a rival. For the telemetry part, an agent could write policies instead of flags. This may be a better topic for the talk than OpAMP: flags show today what policies could do in each SDK tomorrow.

| | OpAMP | Feature flags |
|---|---|---|
| Delivers | a configuration for an agent or a service | a rule that is evaluated for each decision |
| Can tell apart | the agents it is sent to | requests, routes, services and pods, by their attributes |
| Also switches the application | no | yes, which is how the bad feature is switched back |
| Comes from | OpenTelemetry | the flag system a team may already have |

**The short answer for the stage:** "OpAMP is good at configuring your fleet. We need a decision for each request, at the source, and with the same tool that switches off the broken feature." The two do not exclude each other: OpAMP could one day deliver such rules.

## Running order

The demo runs the whole time, visible in Dash0 next to or between the slides. Failures are started some minutes before the speakers get to them, so the agent works while they talk.

| Minute | The speakers | Meanwhile in the demo |
|---|---|---|
| 0 to 1 | Opening: telemetry is configured once, too much on a quiet day, too little on a bad one | quiet, sampling at 0.1 |
| 1 to 3 | Recap: what we did last time, see below | quiet; at minute 3 one pod is made sick, the agent is still off |
| 3 to 5 | The idea: metrics detect, spans map, events explain. Who turns the detail up? An agent | the sick pod raises its own sampling |
| 5 to 7 | 1. One pod (S1). "What about the others?" | the agent is switched on and compares the three pods |
| 7 to 9 | 2. The whole service: what the agent found | the agent switches the flag back that made the pod sick; at minute 8 the feature that fails for umlauts is switched on |
| 9 to 10 | Discussion: is a plain rule engine enough? | first errors; the agent notices and raises sampling |
| 10 to 15 | 3. The user with an umlaut (S2): what the agent did so far, then the approval live | the agent asks for the names, explains, and switches the feature back by itself |
| 15 to 17 | 4. Who is in control: what the agent may do alone, its trace in Dash0 as the record, how to undo it | errors are gone, telemetry returns to the baseline |
| 17 to 19 | Trade-offs: hiccups we miss, cost, wrong findings, when not to use an agent | quiet again |
| 19 to 20 | Close: whoever is on call starts with the problem, not with the search. Link to the repository | quiet |

### Recap: what we did last time

Two minutes, for people who did not see the first talk. One sentence each:

1. OpenFeature flags decide at runtime which spans a service creates, without a redeploy.
2. One flag turned tracing off, another kept only the calls between services.
3. Rules used the names of the OpenTelemetry semantic conventions, down to sampling that follows the error rate.
4. What was missing: somebody still had to write each rule and flip each flag. That is where this talk begins.

### What this asks of the demo

- **Dash0 is the screen.** It shows the errors, the failing trace, and the agent's own trace with one span for each step. The observer's overview is needed only for the approval and for one large line that says what the agent is doing right now.
- **The agent waits for the speakers.** A request stays open until the operator answers, so an early question from the agent does not get lost. On stage the 5 minutes after which a request lapses (UC-014 A2) are set to 15.
- **One failure at a time.** The first is healed before the second starts, so that the audience can follow.
- **Each part has a recording** to switch to (UC-016 A1).
- **If time runs short**, the discussion at minute 9 goes first. Parts 3 and 4 stay.
- **Needed:** three instances of `weather`, and a sick one that clearly fails.

## Scenarios

Which failures are shown is not agreed yet. All candidates, with a proposal for each, are in [agentic-loop-scenarios.md](agentic-loop-scenarios.md).
