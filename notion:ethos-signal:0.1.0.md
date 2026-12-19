---
type: notion
name: ethos-signal
edition: "{ Ethos First Main }"
version: 0.1.0
status: integrated
topic: ethos
dependencies: [vision:ethos-syntax:0, vision:ethos-imports:0]
description: The signal file of a Nexus, in the syntax that runs now.
---

### A signal file

```mermaid
flowchart LR
    f["signal.ethos"] -- "is" --> c["one contract"]
    f -- "first" --> i["its imports"]
    f -- "second" --> n["its inputs"]
    f -- "third" --> o["its outputs"]
    o -- "at the place of an input" --> a["its answer: Tracked, of Track"]
    o -- "past the last input" --> r["a refusal, or a reaction: Unresolved, Unobserved"]
    f -- "fourth" --> t["its types"]
```

### `signal.ethos`, of the Source Nexus

```ethos
Signal
[ :nexus:[ Unobserved ] ]
[ Track.{ Repository Reference } ]
[ Tracked.Revision
  Unresolved.Integer
  Unobserved ]
[ Git.String
  Repository.String
  Reference.String
  Revision.String ]
```

### What it gives the other files

```mermaid
flowchart LR
    n["its inputs"] -- "generate" --> i["Input"]
    o["its outputs"] -- "generate" --> u["Output"]
    t["its types"] -- "by name" --> x["signal:[ Git Repository Reference Revision ]"]
    i --> y["signal:[ Input Output ]"]
    u --> y
```

### Coming in, nothing wraps it

```mermaid
sequenceDiagram
    participant C as a CLI, or an MCP server
    participant T as the translator
    participant N as the Nexus
    C->>T: an input, as its datom
    T->>N: that input, in signal
    N-->>T: its output, in signal
    T-->>C: that output, as its datom
```

```sh
source 'Track.{ «https://example.org/ethos.git» main }'
Tracked.4f2a9c1
```

### A string, in a Nexus

```mermaid
flowchart LR
    s["a string"] -- "comes in" --> f["inside a field: Repository"]
    f -- "is carried" --> k["kept, sent on"]
    f -. "never" .-> w["worked on"]
    m["what a Nexus matches on"] -- "is" --> v["a variant: Tracked, Unresolved, Unobserved"]
```
