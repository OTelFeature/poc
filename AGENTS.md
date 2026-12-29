# Working on this repository with a coding agent

The demo stack from the talk *OpenFeature as a Control Plane for OpenTelemetry*. [README.md](README.md) says how to run it, [STAGE.md](STAGE.md) how it is shown.

The specification in [docs/spec/](docs/spec/README.md) is the contract. It covers this repository and both extensions (`otelfeature-instrument`, `otelfeature-java-extension`), and follows the [AI Unified Process](https://unifiedprocess.ai/) (AIUP). It also holds the draft for the second talk, the [agentic loop](docs/spec/agentic-loop-vision.md) (UC-010 to UC-019), whose components may live in other repositories.

## Workflow

The full rules are in [docs/spec/README.md](docs/spec/README.md): "Changing the spec before the code", "For agents picking up an issue" and "Workflow for implementation". In short:

1. **Find the spec.** Look the issue up in [traceability.md](docs/spec/traceability.md), then read its use cases, test cases and requirements.
2. **Spec first.** A change in behaviour starts in the use case, in the same pull request as the code. Update `traceability.md` with it.
3. **Implement and test.** Every alternative flow needs a test.
4. **One issue, one pull request.** Stack dependent ones. A person merges and retargets them; agents never merge.
5. **Fresh review.** An agent that has not seen the implementation reviews each pull request.
6. **Stop and ask** when an open question (`OQ-`) or a design choice is not settled in the spec. Don't invent an answer.

## AIUP skills

The skills are in [.agents/skills/](.agents/skills), so they are there after a clone. If your tool has no slash commands, name the skill in the prompt or read its `SKILL.md`.

| Skill | Use it for |
|---|---|
| `requirements` | `docs/spec/requirements.md` |
| `entity-model` | `docs/spec/entity_model.md` |
| `use-case-diagram` | `docs/spec/use_cases.md` |
| `use-case-spec` | `docs/spec/use_cases/UC-XXX-name.md` |
| `test-case` | `docs/spec/test_cases/TC-XXX-name.md` |
| `spec-review` | checking the spec; run it before the code for a use case starts |

**This repository's conventions win over the skill texts:**

- Where a skill says `docs/`, use `docs/spec/`. Never create `docs/requirements.md` or `docs/use_cases/`.
- The use case diagram is Mermaid in `use_cases.md`, not PlantUML in `use_cases.puml`.
- Keep the extra Overview fields and the `[e2e: ...]` tags. All deviations are listed in [docs/spec/README.md](docs/spec/README.md#where-this-deviates-from-aiup-and-why).
- For the lint part of `spec-review`, run `make spec-lint`.

The skills are unmodified copies from [AI-Unified-Process/marketplace](https://github.com/AI-Unified-Process/marketplace) (Apache-2.0, see [NOTICE](.agents/skills/NOTICE)), pinned in `skills-lock.json`. Don't edit them here. An update changes the version there and `AIUP_SHA` in `ci/spec-lint.sh` in one pull request, so agents and CI follow the same rules.

## Checks

Docker is the only tool needed on the host; install nothing else there. On Windows, work inside WSL. Keep LF line endings.

| Command | Checks |
|---|---|
| `make spec-lint` | the specification |
| `make test` | flag presets, without a stack |
| `make unit-test` | the unit tests of `geocode` and `weather` |
| `make e2e` | the demo, end to end |

## Conventions

- Write issue and pull request references in full (`OTelFeature/poc#35`), because the spec covers three repositories.
- Change an extension in its own repository. This one pins released versions.
- Never commit `.env` or credentials.
