## review

```mermaid
flowchart TD
  START(((start))) --> s_review
  s_review[["review<br/><small>agent</small>"]]
  s_publish_approved["publish-approved<br/><small>publish-review</small>"]
  s_publish_rejected["publish-rejected<br/><small>publish-review</small>"]
  s_auto_merge["auto-merge<br/><small>enable-auto-merge</small>"]
  s_ai_handoff[["ai-handoff<br/><small>agent</small>"]]
  s_post_note["post-note<br/><small>post-comment</small>"]
  s_review -.->|"error"| end_failed
  s_review ==>|"limit-exceeded / soft-context-threshold"| s_ai_handoff
  s_review -->|"approved"| s_publish_approved
  s_review -->|"rejected"| s_publish_rejected
  s_review -->|"hard-context-threshold"| end_unfinished
  s_publish_approved -->|"error"| s_publish_approved
  s_publish_approved -->|"limit-exceeded / stale-head"| end_failed
  s_publish_approved -->|"published"| s_auto_merge
  s_publish_rejected -->|"error"| s_publish_rejected
  s_publish_rejected -->|"limit-exceeded / stale-head"| end_failed
  s_publish_rejected -->|"published"| end_blocked
  s_auto_merge -.->|"error"| end_failed
  s_auto_merge -.->|"limit-exceeded"| end_unfinished
  s_auto_merge -->|"enabled / already-enabled / unavailable"| end_completed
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

