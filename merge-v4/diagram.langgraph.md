## merge

```mermaid
---
config:
  flowchart:
    curve: linear
---
graph TD;
	__start__([<p>__start__</p>]):::first
	entry-conflict(entry-conflict)
	ci-entry(ci-entry)
	preflight(preflight)
	check(check)
	ci-gate(ci-gate)
	fix(fix)
	validate(validate)
	review-fix(review-fix)
	push-fix(push-fix)
	report-fix(report-fix)
	report-fix-review(report-fix-review)
	sync(sync)
	confirm-ci(confirm-ci)
	resolve(resolve)
	review-resolve(review-resolve)
	push-merge(push-merge)
	report-merge(report-merge)
	report-merge-review(report-merge-review)
	explain-fix-blocked(explain-fix-blocked)
	explain-resolve-blocked(explain-resolve-blocked)
	ai-handoff(ai-handoff)
	post-note(post-note)
	\7eend\2eunfinished(~end.unfinished)
	\7eend\2efailed(~end.failed)
	\7eend\2ecompleted(~end.completed)
	\7eend\2eblocked(~end.blocked)
	__end__([<p>__end__</p>]):::last
	__start__ --> entry-conflict;
	ai-handoff -. &nbsp;handoff&nbsp; .-> post-note;
	ai-handoff -. &nbsp;error&nbsp; .-> \7eend\2eunfinished;
	check -. &nbsp;passed&nbsp; .-> ci-gate;
	check -. &nbsp;failed&nbsp; .-> fix;
	check -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	check -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	ci-entry -. &nbsp;none&nbsp; .-> preflight;
	ci-entry -. &nbsp;green&nbsp; .-> \7eend\2ecompleted;
	ci-entry -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	ci-entry -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	ci-gate -. &nbsp;red&nbsp; .-> fix;
	ci-gate -. &nbsp;green&nbsp; .-> sync;
	ci-gate -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	ci-gate -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	confirm-ci -. &nbsp;red&nbsp; .-> \7eend\2eblocked;
	confirm-ci -. &nbsp;green&nbsp; .-> \7eend\2ecompleted;
	confirm-ci -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	confirm-ci -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	entry-conflict -. &nbsp;clear&nbsp; .-> ci-entry;
	entry-conflict -. &nbsp;conflicting&nbsp; .-> preflight;
	entry-conflict -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	explain-fix-blocked -. &nbsp;posted&nbsp; .-> \7eend\2eblocked;
	explain-fix-blocked -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	explain-fix-blocked -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	explain-resolve-blocked -. &nbsp;posted&nbsp; .-> \7eend\2eblocked;
	explain-resolve-blocked -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	explain-resolve-blocked -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	fix -. &nbsp;limit-exceeded&nbsp; .-> ai-handoff;
	fix -. &nbsp;blocked&nbsp; .-> explain-fix-blocked;
	fix -. &nbsp;done&nbsp; .-> validate;
	fix -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	fix -. &nbsp;hard-context-threshold&nbsp; .-> \7eend\2eunfinished;
	post-note -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	post-note -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	preflight -. &nbsp;ready&nbsp; .-> check;
	preflight -. &nbsp;not-ready&nbsp; .-> \7eend\2eblocked;
	preflight -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	preflight -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	push-fix -. &nbsp;no-changes&nbsp; .-> report-fix;
	push-fix -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	push-fix -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	push-merge -. &nbsp;no-changes&nbsp; .-> check;
	push-merge -. &nbsp;pushed&nbsp; .-> report-merge;
	push-merge -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	push-merge -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	report-fix -. &nbsp;posted&nbsp; .-> report-fix-review;
	report-fix -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	report-fix -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	report-fix-review -. &nbsp;posted&nbsp; .-> sync;
	report-fix-review -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	report-fix-review -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	report-merge -. &nbsp;posted&nbsp; .-> report-merge-review;
	report-merge -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	report-merge -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	report-merge-review -. &nbsp;posted&nbsp; .-> check;
	report-merge-review -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	report-merge-review -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	resolve -. &nbsp;limit-exceeded&nbsp; .-> ai-handoff;
	resolve -. &nbsp;blocked&nbsp; .-> explain-resolve-blocked;
	resolve -. &nbsp;resolved&nbsp; .-> review-resolve;
	resolve -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	resolve -. &nbsp;hard-context-threshold&nbsp; .-> \7eend\2eunfinished;
	review-fix -. &nbsp;rejected&nbsp; .-> fix;
	review-fix -. &nbsp;approved&nbsp; .-> push-fix;
	review-fix -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	review-fix -. &nbsp;hard-context-threshold&nbsp; .-> \7eend\2eunfinished;
	review-resolve -. &nbsp;approved&nbsp; .-> push-merge;
	review-resolve -. &nbsp;rejected&nbsp; .-> resolve;
	review-resolve -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	review-resolve -. &nbsp;hard-context-threshold&nbsp; .-> \7eend\2eunfinished;
	sync -. &nbsp;merged&nbsp; .-> confirm-ci;
	sync -. &nbsp;conflicted&nbsp; .-> resolve;
	sync -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	sync -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	validate -. &nbsp;failed&nbsp; .-> fix;
	validate -. &nbsp;passed&nbsp; .-> review-fix;
	validate -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	validate -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	\7eend\2eblocked --> __end__;
	\7eend\2ecompleted --> __end__;
	\7eend\2efailed --> __end__;
	\7eend\2eunfinished --> __end__;
	classDef default fill:#f2f0ff,stroke:#7c6fd6,color:#1f2328,line-height:1.2
	classDef first fill:#ffffff,stroke:#7c6fd6,color:#1f2328
	classDef last fill:#bfb6fc,stroke:#7c6fd6,color:#1f2328

```

