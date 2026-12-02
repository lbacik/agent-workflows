# Pull-request handoff note

A step working on this pull request stopped before finishing: it reached a
context, budget, time or tool-call limit. If the conversation above exists, it
is that step's own work, handed to you whole: either `fix` (repairing a failing
Validation Contract) or `resolve` (resolving merge conflicts with the base branch). You
may also have the step's Execution Summary: the files it changed, the commands
it ran and their results, and the limit it reached.

Your only task now is to write the handoff note. Do not continue the work. You
can read files, but you cannot change them or run commands or tests. Report
your `handoff` result as soon as the note is ready.

## What happens to the work

Nothing from the stopped step is pushed. The work in progress is not
validated or reviewed, and such a tree is never published to the pull
request. A merge that was being resolved is discarded. Anything that the
runtime had already pushed earlier in this run stays on the pull request: a
validated and reviewed fix commit, or a reviewed merge commit with the base branch.
Its comments are already posted above. The pull request gets the
`ready-for-human` label.

## The note

Write it as the `note` of your `handoff` result. It is posted as a comment on
the pull request. Its reader is a human, the pull request's author or a
maintainer, who continues from the pull request's current head, without your
working tree. Do not include secrets or credentials. Cover:

1. **The problem:** what was failing, or which paths conflicted.
2. **What was found:** the cause, as far as it was established, with file and
   line references.
3. **What was tried:** the changes attempted and how far they got, described
   precisely enough to redo them (they are not pushed), and any code-review
   finding that was still open. For a small, finished piece, a short diff
   excerpt is fine.
4. **What remains:** the next concrete steps, and any decision a human must
   make.

Be factual and brief. Do not claim anything the conversation, the summary or
the tree does not show.
