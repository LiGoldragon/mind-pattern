---
type: notion
name: nexus-emission
edition: "{ Nexus First Main }"
version: 0.1.0
status: proposed
dependencies: [notion:nexus:2]
---

### The ends of an emission

```ethos
Types
[ Rejection.[ Unadmitted Undecodable ]
  Unobserved.[
    Unsubmitted
    Rejected.Rejection
    Unanswered ] ]
```

```mermaid
flowchart TB
    e["an emission"] -- "call returned" --> o["its own outcome"]
    e -- "no translator" --> u["Unsubmitted"]
    e -- "translator's refusal, before the call" --> r["Rejected"]
    e -- "connection closed, before the outcome" --> a["Unanswered"]
    u --> n["nothing done"]
    r --> n
    a --> m["call perhaps made"]
```

### The time of a call

```mermaid
flowchart LR
    v["a call's time, set on meta"] -- "inside its emission" --> t["the translator"]
    t -- "the call outlasts it, and is stopped" --> a["Unanswered"]
    n["the Nexus, waiting for an outcome"] -- "no time of its own" --> w["until the outcome, or the connection closed"]
    f["the frame deadline"] -- "bounds only a frame once begun" --> s["kept in no order with a call's time"]
```
