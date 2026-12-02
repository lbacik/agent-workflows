# agent-workflows

Workflow definitions for [coding-agent](https://github.com/lbacik/coding-agent)
deployments. Each definition is a standalone `version: 4` Workflow
Configuration declaring one Workflow, with its prompts and its reviewed Skill
Bundle policy. agent-forge renders instances from these definitions instead of
its built-in templates.

| Definition | Workflow | In | Out | coding-agent |
| --- | --- | --- | --- | --- |
| [implement-v4](implement-v4/) | `implement` | issue labelled `ready-for-agent` (or relayed under `relay:implement`) | pull request with auto-merge armed | v0.5.6+ |
| [triage-v4](triage-v4/) | `triage` | issue labelled `agent:triage` | triage document on the issue and in a draft pull request; `triaged`, `needs-info` or `ready-for-human` | v0.5.5+ |
| [merge-v4](merge-v4/) | `merge` | same-repository, non-draft pull request labelled `agent:merge` whose CI is `red` or `none` | the same pull request fixed and/or merged with its base, confirmed by CI through a CI Resume | v0.5.6+ |

They were extracted on 2026-12-02 from the agent-forge instances
`agent-coding-agent-rex` and `agent-simple-coding-agent-rex` (`merge` from the
latter, which adds the CI gates and the CI Resume), with every value specific
to those repositories turned into a parameter or moved to the project notes.
`implement-01-v4/` is an older draft: it fails validation from coding-agent
v0.5.5 on (`open-pr` lacks the `unavailable-revision` route); use
`implement-v4/`.

## Layout

```
<definition>/
  workflow.yml        the Workflow Configuration (one Workflow)
  skill-policy.json   reviewed policy for exactly this definition's bundle members
  prompts/            policy prompts, prefixed with the Workflow id
  prompts/project-notes.md   stub; the deployment replaces it (implement, merge)
```

Prompt file names are distinct across definitions, except
`prompts/project-notes.md`, which `implement`, `fix` and `resolve` share on
purpose: one file per deployment describes the Target Repository.

## Parameters

A deployment sets these and nothing else; everything not listed is part of the
definition.

| Key | Default | Notes |
| --- | --- | --- |
| `target.repository` | `OWNER/REPO` | placeholder, must be replaced |
| `target.base-branch` | `main` | |
| `target.profile` | absent | add `profile: project-profile.yml` when the deployment supplies its own Project Profile (coding-agent ADR 0030); otherwise the Validation Contract is the repository's `docs/agents/project-profile.yml`. `triage` needs none |
| `models.<pin>` | Muse Spark via LiteLLM (`http://litellm:4000`); `triage-advisor`: OpenAI `gpt-6.1-terra` | route, model, effort, key env, token budgets and prices. Pin ids (`implement`, `triage`, `triage-advisor`, `merge`) stay as they are |
| `models.triage-advisor.max-rounds` | `24` | the triage prompts state the same bound (24 rounds, report by the twentieth); change them together |
| `workflows.*.limits`, step `limits` | rex values | Attempt Ceiling and Step Allowances; every allowance must fit the Work Pool (ceiling minus the reserved `ai-handoff`) |
| `implement` step `auto-merge`, `with.method` | `merge` | match how the repository merges pull requests |
| `merge` `ci.exclude` | absent | CI checks a Worker cannot run and the base branch does not require (e.g. a Docker image build) |
| `prompts/project-notes.md` | stub | see below |

Labels are part of the definitions: `ready-for-agent`, `relay:implement`,
`round-finished` (implement); `agent:triage`, `triaged`, `needs-info`
(triage); `agent:merge`, `ci-resume:merge` (merge); `ready-for-human` and
`wontfix` everywhere.

## Project notes

`prompts/project-notes.md` follows the policy prompt of `implement`, `fix` and
`resolve`. The policies are repository-agnostic and refer to it for:

- the Validation Contract's commands (tests, linters, type checkers,
  validators) to run through `shell` before reporting, and how long the full
  suite takes in the Worker;
- the largest files (over ~50 KB), which must be read in ranges;
- toolchain gaps between the Worker and CI (e.g. CI also runs Python 3.11,
  the Worker only 3.13), and CI checks the contract does not run;
- the lock-file policy (`--locked` and `uv lock`, or no lock file at all);
- commands that must never run (the project's own CLI against GitHub or a
  model, live-test switches, Docker or conformance scripts) and test-isolation
  rules worth stating.

The stub says there are no notes, so every definition also works as is. The
`implement-policy.md` and `merge-*.md` prompts of the rex instances show
real examples of this content.

## Composing a deployment

One Worker runs one Workflow, but all Workflows of a deployment live in one
`workflow.yml`: a Relay target must be declared in the same file. To combine
definitions:

1. `version`, `target`, `worker`: identical in every definition; take one.
2. `models`: union (the pin ids do not collide).
3. `skills`: one entry, same `source` and `ref`, `include` lists united in the
   order implement, triage, merge
   (`[implement, tdd, code-review, codebase-design, triage, grilling, domain-modeling]`
   for all three).
4. `workflows`: union.
5. `skill-policy.json`: the union of the `reviews` (identical where members
   repeat), in the `include` order.
6. `prompts/`: union; `project-notes.md` once, written for the repository.
7. With `triage` and `implement` together, add the Relay to `triage`:
   `outcomes.completed: {labels: [triaged], relay: implement}`. Standalone,
   `triage` cannot declare it, and a maintainer moves a triaged issue on.

`implement` cannot relay its pull request to `merge` (a Relay never reaches a
`pull-request` Workflow, lbacik/coding-agent#780): a human applies
`agent:merge`.

A composition of all three definitions with the Relay was checked on
2026-12-02 against coding-agent v0.5.6: `config validate` for each Workflow,
`prepare-skill-bundle --mode install` and `verify-skill-bundle`.

## Validating

From a coding-agent checkout at the deployment's `CODING_AGENT_REF`:

```bash
agent config validate --config <definition>/workflow.yml --workflow <id>
agent prepare-skill-bundle --mode install --config <definition>/workflow.yml \
  --policy <definition>/skill-policy.json --bundle-dir <tmp>/bundle --home <tmp>/home
agent verify-skill-bundle --config <definition>/workflow.yml \
  --policy <definition>/skill-policy.json --bundle-dir <tmp>/bundle --home <tmp>/home
```

`config validate` is static: no secrets, no GitHub writes. Without
`target.profile` it notes that the Validation Contract is read from the Target
Repository at startup. Bumping the skills `ref` means reviewing the policy
again (`agent draft-skill-policy`, operator-approved decisions only).
