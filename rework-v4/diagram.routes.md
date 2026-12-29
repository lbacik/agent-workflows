## rework

```mermaid
flowchart TD
  START(((start))) --> s_preflight
  s_preflight["preflight<br/><small>check-readiness</small>"]
  s_rework[["rework<br/><small>agent</small>"]]
  s_validate["validate<br/><small>run-validation</small>"]
  s_push["push<br/><small>commit-and-push</small>"]
  s_report["report<br/><small>post-comment</small>"]
  s_explain_no_changes["explain-no-changes<br/><small>post-comment</small>"]
  s_explain_blocked["explain-blocked<br/><small>post-comment</small>"]
  s_ai_handoff[["ai-handoff<br/><small>agent</small>"]]
  s_post_note["post-note<br/><small>post-comment</small>"]
  s_preflight -.->|"error"| end_failed
  s_preflight -.->|"limit-exceeded"| end_unfinished
  s_preflight -->|"ready"| s_rework
  s_preflight -->|"not-ready"| end_blocked
  s_rework -.->|"error"| end_failed
  s_rework ==>|"limit-exceeded / soft-context-threshold"| s_ai_handoff
  s_rework -->|"done"| s_validate
  s_rework -->|"blocked"| s_explain_blocked
  s_rework -->|"hard-context-threshold"| end_unfinished
  s_validate -.->|"error"| end_failed
  s_validate -.->|"limit-exceeded"| end_unfinished
  s_validate -->|"passed"| s_push
  s_validate -->|"failed"| s_rework
  s_push -.->|"error"| end_failed
  s_push -.->|"limit-exceeded"| end_unfinished
  s_push -->|"pushed"| s_report
  s_push -->|"no-changes"| s_explain_no_changes
  s_push -->|"stale-head / requirement-unmet"| end_failed
  s_report -.->|"error"| end_failed
  s_report -.->|"limit-exceeded"| end_unfinished
  s_report -->|"posted"| end_completed
  s_explain_no_changes -.->|"error"| end_failed
  s_explain_no_changes -.->|"limit-exceeded"| end_unfinished
  s_explain_no_changes -->|"posted"| end_blocked
  s_explain_blocked -.->|"error"| end_failed
  s_explain_blocked -.->|"limit-exceeded"| end_unfinished
  s_explain_blocked -->|"posted"| end_blocked
  s_ai_handoff -->|"error / hard-context-threshold"| end_unfinished
  s_ai_handoff -.->|"limit-exceeded"| end_unfinished
  s_ai_handoff -->|"handoff"| s_post_note
  s_post_note -.->|"error"| end_failed
  s_post_note -.->|"limit-exceeded"| end_unfinished
  s_post_note -->|"posted"| end_unfinished
  end_blocked([blocked])
  style end_blocked fill:#fff3cd,stroke:#d39e00,color:#1f2328
  end_completed([completed])
  style end_completed fill:#d4edda,stroke:#28a745,color:#1f2328
  end_failed([failed])
  style end_failed fill:#f8d7da,stroke:#dc3545,color:#1f2328
  end_unfinished([unfinished])
  style end_unfinished fill:#d1ecf1,stroke:#17a2b8,color:#1f2328
```

