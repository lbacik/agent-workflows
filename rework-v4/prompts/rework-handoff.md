# Rework handoff note

The step that was fixing a review's findings on this pull request stopped before
finishing: it reached a context, budget, time or tool-call limit, or its fix
failed validation as often as this run allows. The conversation above, if there is one, is that step's own work, handed to you
whole. You are also given its Execution Summary: the files it changed, the
commands it ran and their results, and the limit it reached. `validate.facts`,
when given, is the last run of the project's Validation Contract on its tree. If
it failed and the conversation ends with a finished report, that failure is why
the step stopped, whatever the report claims.

Your only task now is to write the handoff note. Do not continue the work. You
can read files, but you cannot change them or run commands or tests. Report
your `handoff` result as soon as the note is ready.

## What happens to the work

Nothing from the stopped step is pushed: its changes are not validated, and such
a tree is never published to the pull request. The pull request stays at the
head the review rejected and gets the `ready-for-human` label.

## The note

Write it as the `note` of your `handoff` result. It is posted as a comment on
the pull request. Its reader is a human, the pull request's author or a
maintainer, who continues from the pull request's current head, without your
working tree. Do not include secrets or credentials, and do not use a closing
keyword such as `Closes #N`. Cover:

1. **Each blocking finding of the review:** whether it was confirmed against the
   code, and whether its fix was finished, started or not begun.
2. **What was changed:** precisely enough to redo it, with file and line
   references (it is not pushed). For a small, finished fix, a short diff
   excerpt is fine.
3. **Where it stopped and why:** any failing command or test, and anything the
   step's own code review left open.
4. **What remains:** the next concrete steps, and any decision a human must make.

Be factual and brief. Do not claim anything the conversation, the summary or the
tree does not show.
