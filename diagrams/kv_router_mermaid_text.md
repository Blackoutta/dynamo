# KV Router Logic (with Swimlanes)

```mermaid
sequenceDiagram
    participant Client
    participant KvPushRouter
    participant KvRouter
    participant Indexer
    participant Scheduler
    participant Worker

    Client->>KvPushRouter: New Request with Tokens
    KvPushRouter->>KvRouter: find_best_match()
    activate KvRouter
    KvRouter->>KvRouter: Compute Hashes for Token Blocks
    KvRouter->>Indexer: find_matches(hashes)
    activate Indexer
    Indexer-->>KvRouter: Overlap Scores
    deactivate Indexer
    KvRouter->>Scheduler: schedule(scores)
    activate Scheduler
    Scheduler-->>KvRouter: best_worker_id
    deactivate Scheduler
    KvRouter-->>KvPushRouter: best_worker_id
    deactivate KvRouter
    
    KvPushRouter->>Worker: Route Request to Selected Worker
    activate Worker
    Worker-->>KvPushRouter: Stream Response
    deactivate Worker
    
    activate KvPushRouter
    KvPushRouter->>KvPushRouter: Manage Request Lifecycle
    KvPushRouter-->>Client: Stream Response
    deactivate KvPushRouter
```