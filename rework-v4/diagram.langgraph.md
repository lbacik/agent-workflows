## rework

```mermaid
---
config:
  flowchart:
    curve: linear
---
graph TD;
	__start__([<p>__start__</p>]):::first
	preflight(preflight)
	rework(rework)
	validate(validate)
	push(push)
	report(report)
	explain-no-changes(explain-no-changes)
	explain-blocked(explain-blocked)
	ai-handoff(ai-handoff)
	post-note(post-note)
	\7eend\2efailed(~end.failed)
	\7eend\2eunfinished(~end.unfinished)
	\7eend\2eblocked(~end.blocked)
	\7eend\2ecompleted(~end.completed)
	__end__([<p>__end__</p>]):::last
	__start__ --> preflight;
	ai-handoff -. &nbsp;handoff&nbsp; .-> post-note;
	ai-handoff -. &nbsp;error&nbsp; .-> \7eend\2eunfinished;
	explain-blocked -. &nbsp;posted&nbsp; .-> \7eend\2eblocked;
	explain-blocked -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	explain-blocked -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	explain-no-changes -. &nbsp;posted&nbsp; .-> \7eend\2eblocked;
	explain-no-changes -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	explain-no-changes -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	post-note -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	post-note -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	preflight -. &nbsp;ready&nbsp; .-> rework;
	preflight -. &nbsp;not-ready&nbsp; .-> \7eend\2eblocked;
	preflight -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	preflight -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	push -. &nbsp;no-changes&nbsp; .-> explain-no-changes;
	push -. &nbsp;pushed&nbsp; .-> report;
	push -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	push -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	report -. &nbsp;posted&nbsp; .-> \7eend\2ecompleted;
	report -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	report -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	rework -. &nbsp;limit-exceeded&nbsp; .-> ai-handoff;
	rework -. &nbsp;blocked&nbsp; .-> explain-blocked;
	rework -. &nbsp;done&nbsp; .-> validate;
	rework -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	rework -. &nbsp;hard-context-threshold&nbsp; .-> \7eend\2eunfinished;
	validate -. &nbsp;passed&nbsp; .-> push;
	validate -. &nbsp;failed&nbsp; .-> rework;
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

