# agent-workflows

Workflow definitions for coding-agent deployments. [README.md](README.md) is
the contract with whoever composes a deployment from them, `create-agent` in
agent-forge included: consumers read the README, not this file. This file is
for changing the definitions.

## Rules

- Keep every definition valid standalone. Never declare
  `outcomes.<outcome>.relay` in a definition: its target is in another file.
  A receiver does declare its `input.relay-label`.
- Keep definitions free of values specific to one Target Repository. Such a
  value is a parameter or belongs in the deployment's `project-notes.md`.
- Keep `version`, `target`, `worker` and the skills `source` and `ref`
  identical in all definitions, and Workflow ids, model pin ids and prompt
  file names distinct (except `prompts/project-notes.md`).

## Keep the README in step

| Change | Update in README.md |
| --- | --- |
| a label, `relay-label` or `outcomes` entry | "Relays", the label list under "Parameters", the definitions table |
| a new possible Relay | a row in "Relays": sender change, label, minimum version, what a human does without it |
| a feature that needs a newer coding-agent | the minimum version in the definitions table, "Relays" and the `workflow.yml` header |
| a value deployments may set | "Parameters" |
| an operation or feature a Code Host or Issue Tracker may lack | "Targets"; check coding-agent's documented scope, `config validate` detects it only from v0.5.15 |
| steps or Routes | regenerate the diagrams ("Diagrams") |
| a new definition | the definitions table and "Composing a deployment" |

"Relays" is the only catalogue of Relays. Link to it; do not copy it.

## Checks

Run the commands in the README's "Validating" with the minimum coding-agent
version, for each changed definition alone and for the compositions it takes
part in, with their Relays. Then update the "Checked on" note under
"Composing a deployment".
