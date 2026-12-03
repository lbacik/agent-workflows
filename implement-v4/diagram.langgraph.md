## implement

```mermaid
---
config:
  flowchart:
    curve: linear
---
graph TD;
	__start__([<p>__start__</p>]):::first
	preflight(preflight)
	implement(implement)
	validate(validate)
	push(push)
	open-pr(open-pr)
	auto-merge(auto-merge)
	explain-blocked(explain-blocked)
	ai-handoff(ai-handoff)
	handoff-push(handoff-push)
	hard-handoff(hard-handoff)
	\7eend\2eblocked(~end.blocked)
	\7eend\2ecompleted(~end.completed)
	\7eend\2eunfinished(~end.unfinished)
	\7eend\2efailed(~end.failed)
	__end__([<p>__end__</p>]):::last
	__start__ --> preflight;
	ai-handoff -. &nbsp;handoff&nbsp; .-> handoff-push;
	ai-handoff -. &nbsp;error&nbsp; .-> hard-handoff;
	auto-merge -. &nbsp;error&nbsp; .-> hard-handoff;
	auto-merge -. &nbsp;already-enabled&nbsp; .-> \7eend\2ecompleted;
	explain-blocked -. &nbsp;error&nbsp; .-> hard-handoff;
	explain-blocked -. &nbsp;posted&nbsp; .-> \7eend\2eblocked;
	handoff-push -. &nbsp;error&nbsp; .-> hard-handoff;
	handoff-push -. &nbsp;no-changes&nbsp; .-> \7eend\2eunfinished;
	hard-handoff -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	hard-handoff -. &nbsp;no-changes&nbsp; .-> \7eend\2eunfinished;
	implement -. &nbsp;limit-exceeded&nbsp; .-> ai-handoff;
	implement -. &nbsp;blocked&nbsp; .-> explain-blocked;
	implement -. &nbsp;error&nbsp; .-> hard-handoff;
	implement -. &nbsp;done&nbsp; .-> validate;
	open-pr -. &nbsp;already-open&nbsp; .-> auto-merge;
	open-pr -. &nbsp;error&nbsp; .-> hard-handoff;
	open-pr -. &nbsp;unavailable-revision&nbsp; .-> \7eend\2eblocked;
	preflight -. &nbsp;error&nbsp; .-> hard-handoff;
	preflight -. &nbsp;ready&nbsp; .-> implement;
	preflight -. &nbsp;not-ready&nbsp; .-> \7eend\2eblocked;
	push -. &nbsp;error&nbsp; .-> hard-handoff;
	push -. &nbsp;no-changes-with-handoff&nbsp; .-> open-pr;
	push -. &nbsp;no-changes&nbsp; .-> \7eend\2eblocked;
	validate -. &nbsp;error&nbsp; .-> hard-handoff;
	validate -. &nbsp;failed&nbsp; .-> implement;
	validate -. &nbsp;passed&nbsp; .-> push;
	\7eend\2eblocked --> __end__;
	\7eend\2ecompleted --> __end__;
	\7eend\2efailed --> __end__;
	\7eend\2eunfinished --> __end__;
	classDef default fill:#f2f0ff,stroke:#7c6fd6,color:#1f2328,line-height:1.2
	classDef first fill:#ffffff,stroke:#7c6fd6,color:#1f2328
	classDef last fill:#bfb6fc,stroke:#7c6fd6,color:#1f2328

```

