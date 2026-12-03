## triage

```mermaid
---
config:
  flowchart:
    curve: linear
---
graph TD;
	__start__([<p>__start__</p>]):::first
	triage(triage)
	post-brief(post-brief)
	push-brief(push-brief)
	open-brief-pr(open-brief-pr)
	post-notes(post-notes)
	push-notes(push-notes)
	open-notes-pr(open-notes-pr)
	post-recommendation(post-recommendation)
	push-recommendation(push-recommendation)
	open-recommendation-pr(open-recommendation-pr)
	hard-handoff(hard-handoff)
	\7eend\2ecompleted(~end.completed)
	\7eend\2eunfinished(~end.unfinished)
	\7eend\2eblocked(~end.blocked)
	\7eend\2efailed(~end.failed)
	__end__([<p>__end__</p>]):::last
	__start__ --> triage;
	hard-handoff -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	hard-handoff -. &nbsp;no-changes&nbsp; .-> \7eend\2eunfinished;
	open-brief-pr -. &nbsp;error&nbsp; .-> hard-handoff;
	open-brief-pr -. &nbsp;already-open&nbsp; .-> \7eend\2ecompleted;
	open-brief-pr -. &nbsp;unavailable-revision&nbsp; .-> \7eend\2eunfinished;
	open-notes-pr -. &nbsp;error&nbsp; .-> hard-handoff;
	open-notes-pr -. &nbsp;already-open&nbsp; .-> \7eend\2eblocked;
	open-notes-pr -. &nbsp;unavailable-revision&nbsp; .-> \7eend\2eunfinished;
	open-recommendation-pr -. &nbsp;error&nbsp; .-> hard-handoff;
	open-recommendation-pr -. &nbsp;already-open&nbsp; .-> \7eend\2eunfinished;
	post-brief -. &nbsp;error&nbsp; .-> hard-handoff;
	post-brief -. &nbsp;posted&nbsp; .-> push-brief;
	post-notes -. &nbsp;error&nbsp; .-> hard-handoff;
	post-notes -. &nbsp;posted&nbsp; .-> push-notes;
	post-recommendation -. &nbsp;error&nbsp; .-> hard-handoff;
	post-recommendation -. &nbsp;posted&nbsp; .-> push-recommendation;
	push-brief -. &nbsp;error&nbsp; .-> hard-handoff;
	push-brief -. &nbsp;pushed&nbsp; .-> open-brief-pr;
	push-brief -. &nbsp;no-changes&nbsp; .-> \7eend\2ecompleted;
	push-notes -. &nbsp;error&nbsp; .-> hard-handoff;
	push-notes -. &nbsp;pushed&nbsp; .-> open-notes-pr;
	push-notes -. &nbsp;no-changes&nbsp; .-> \7eend\2eblocked;
	push-recommendation -. &nbsp;error&nbsp; .-> hard-handoff;
	push-recommendation -. &nbsp;pushed&nbsp; .-> open-recommendation-pr;
	push-recommendation -. &nbsp;no-changes&nbsp; .-> \7eend\2eunfinished;
	triage -. &nbsp;error&nbsp; .-> hard-handoff;
	triage -. &nbsp;ready&nbsp; .-> post-brief;
	triage -. &nbsp;blocked&nbsp; .-> post-notes;
	triage -. &nbsp;human&nbsp; .-> post-recommendation;
	\7eend\2eblocked --> __end__;
	\7eend\2ecompleted --> __end__;
	\7eend\2efailed --> __end__;
	\7eend\2eunfinished --> __end__;
	classDef default fill:#f2f0ff,stroke:#7c6fd6,color:#1f2328,line-height:1.2
	classDef first fill:#ffffff,stroke:#7c6fd6,color:#1f2328
	classDef last fill:#bfb6fc,stroke:#7c6fd6,color:#1f2328

```

