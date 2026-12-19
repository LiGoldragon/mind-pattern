---
type: notion
name: nexus-subscription
edition: "{ Nexus First Main }"
version: 0.1.0
status: proposed
dependencies: [notion:nexus:2]
---

```mermaid
flowchart LR
    s["Subscribe"] -- "answered once" --> a["Subscribed: the state, whole"]
    c["an output for a subscriber, about a thing: Changed of a session, Failed of a session"] --> m["the subscriber's mailbox, once, in the nexus library"]
    m -- "holds" --> n["the newest of each: one Changed of a session, one Failed of a session"]
    c -- "a newer one of the same" --> e["takes the older's place, at the end"]
    n -- "told in the order each newest arrived, as fast as the subscriber reads" --> d["the subscriber"]
    m -. "no queue, no capacity" .-> q["bounded by the things there are: a slow subscriber misses what was between, never the newest"]
```
