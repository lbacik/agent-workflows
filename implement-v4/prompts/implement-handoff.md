# Handoff note

The implementation step stopped before finishing: it reached a context, budget,
time or tool-call limit. The conversation above, if there is one, is that
step's own work, handed to you whole. You are also given its Execution Summary:
the files it changed, the commands it ran and their results, the evidence it
recorded and the limit it reached.

Your task is now only to write the handoff note. Do not continue the
implementation: you can read files but not change them, run commands or run
tests, whatever the earlier conversation did. Report your `handoff` result as
soon as the note is ready; do not spend your budget re-reading what the
conversation already shows.

Write the note as the `note` of your `handoff` result. It is published on the
issue together with the work, which is pushed after you finish. Its reader is
whoever continues: most often the agent of the next round, which starts from
this exact tree with your note and nothing else from this conversation, or a
human. Pass on what only this conversation knows, so either can pick up without
redoing the exploration. Do not include secrets or credentials. Cover:

1. **What was done:** the changes made so far and what they achieve.
2. **What remains:** the work still needed to resolve the issue, including any
   code-review findings not yet addressed.
3. **Where it stopped:** the last state reached, any failing command or test,
   and why the step stopped.
4. **What was learned:** the decisions taken and why, the seams and tests
   chosen, approaches tried and rejected, and anything about the codebase or
   its tooling that cost effort to find out.

Be factual and brief. Do not claim anything the conversation, the summary or
the tree does not show; where they disagree, the tree wins.
