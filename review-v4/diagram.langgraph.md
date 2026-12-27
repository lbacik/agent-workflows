## review

```mermaid
---
config:
  flowchart:
    curve: linear
---
graph TD;
	__start__([<p>__start__</p>]):::first
	review(review)
	publish-approved(publish-approved)
	publish-rejected(publish-rejected)
	auto-merge(auto-merge)
	ai-handoff(ai-handoff)
	post-note(post-note)
	\7eend\2efailed(~end.failed)
	\7eend\2eunfinished(~end.unfinished)
	\7eend\2eblocked(~end.blocked)
	\7eend\2ecompleted(~end.completed)
	__end__([<p>__end__</p>]):::last
	__start__ --> review;
	ai-handoff -. &nbsp;handoff&nbsp; .-> post-note;
	ai-handoff -. &nbsp;error&nbsp; .-> \7eend\2eunfinished;
	auto-merge -. &nbsp;already-enabled&nbsp; .-> \7eend\2ecompleted;
	auto-merge -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	auto-merge -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	post-note -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	post-note -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2eunfinished;
	publish-approved -. &nbsp;published&nbsp; .-> auto-merge;
	publish-approved -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2efailed;
	publish-rejected -. &nbsp;published&nbsp; .-> \7eend\2eblocked;
	publish-rejected -. &nbsp;limit-exceeded&nbsp; .-> \7eend\2efailed;
	review -. &nbsp;limit-exceeded&nbsp; .-> ai-handoff;
	review -. &nbsp;approved&nbsp; .-> publish-approved;
	review -. &nbsp;rejected&nbsp; .-> publish-rejected;
	review -. &nbsp;error&nbsp; .-> \7eend\2efailed;
	review -. &nbsp;hard-context-threshold&nbsp; .-> \7eend\2eunfinished;
	\7eend\2eblocked --> __end__;
	\7eend\2ecompleted --> __end__;
	\7eend\2efailed --> __end__;
	\7eend\2eunfinished --> __end__;
	publish-approved -. &nbsp;error&nbsp; .-> publish-approved;
	publish-rejected -. &nbsp;error&nbsp; .-> publish-rejected;
	classDef default fill:#f2f0ff,stroke:#7c6fd6,color:#1f2328,line-height:1.2
	classDef first fill:#ffffff,stroke:#7c6fd6,color:#1f2328
	classDef last fill:#bfb6fc,stroke:#7c6fd6,color:#1f2328

```

