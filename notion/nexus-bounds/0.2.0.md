---
type: notion
name: nexus-bounds
edition: "{ Nexus First Main }"
version: 0.2.0
status: proposed
dependencies: [notion:nexus:2, notion:nexus-start:0]
description: "In 0.2.0, the greeting is a frame as any other: no time runs before its first byte."
---

### The bounds

```mermaid
flowchart TB
    s["signal's own maxima, written once, in signal: the bytes of a frame, its depth"] -- "the frame a Nexus, a translator, a CLI admits" --> k["all alike, as the schema is"]
    s -- "the depth and the nodes a text is read to" --> t["the translator"]
    s -- "the bytes of a call's return that are read" --> t
    t -- "a return that outgrows them" --> u["Unanswered, and no more of it held"]
    a["Admission, two times: how long a frame once begun may take, how long an accept waits after it failed"] -- "data, in the Bootstrap, to the Nexus and its translator alike" --> g["changed by starting the pair anew"]
    a -. "in no Nexus's contract, on no meta" .-> c["declared once, for every Nexus"]
```

### Before a frame

```mermaid
flowchart LR
    f["the frame deadline"] -- "runs from" --> b["a frame's first byte"]
    g["the greeting"] -- "is a frame as any other" --> b
    s["a connection that says nothing, greeted or not yet"] -- "is held, and no time runs" --> u["until its first byte, or until it closes"]
    p["a bound before the greeting"] -. "none: a third time, or the frame deadline meaning two things" .-> s
    r["one way of reading a frame"] -- "for the greeting and for every frame after it" --> b
```
