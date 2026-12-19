---
type: notion
name: translated-stream
version: 0.1.0
status: proposed
dependencies: [notion:nexus:1, notion:translator:0]
---

```mermaid
flowchart LR
    a["an external application"] -- "its events, not in signal format" --> t["the translator"]
    t -- "the stream signal" --> n["the Nexus"]
    s["the stream"] -- "set up through" --> t
    s -. "like" .-> e["a stream emission"]
```
