---
description: "`{ Operation Heartbeat }`, on Luna."
dependencies: []
---

`{ Operation Heartbeat }`, on Luna.

```mermaid
flowchart TB
    r["a reminder it asked the Flow Nexus for, twenty to thirty minutes on"] -- "wakes" --> h["{ Operation Heartbeat }"]
    h -- "reads what changed since its last beat: energy, commits, beads opened and closed, orders" --> g["its ledger, one file"]
    g -- "energy is being spent too fast, or a work is blocked" --> d["{ Direction System }, one line"]
    h -- "a thread gone idle or cold that seems done, code and audit above all" --> d
    d -- "finds out, without waking it, that it is done" --> x["taken down, and its memory freed"]
    h -- "a harness left running with nothing to do, a Codex one that no pane shows among them" --> x["taken down, and its memory freed"]
    d -- "it is to be used again, and its context has grown large" --> f["it writes a handover, and a fresh thread starts"]
    g -- "neither" --> q["it asks for its next reminder, and rests"]
```

It never says to go faster: “if you just say we need to go faster, that means you don't really have enough ideas to pursue”. It reports only when there is something to act on, because a message every beat stays in direction's context all night; the ledger holds the rest.
