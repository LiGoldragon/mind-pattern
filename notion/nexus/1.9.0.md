---
type: notion
name: nexus
version: 1.9.0
status: proposed
description: The general architecture of a Nexus.
---

### Three dialects of Ethos

```mermaid
mindmap
  root((a Nexus))
    Signal
    Matrix
    Emission
```

### The Source Nexus, whole

```ethos
Signal
[ nexus:[ Unobserved ] ]
[ Track.{ Repository Reference } ]
[ Tracked.Revision
  Unresolved.Integer
  Unobserved ]
[ Git.String
  Repository.String
  Reference.String
  Revision.String ]
```

```ethos
Matrix
[ source:[ Repository Reference Revision ] ]
[ Pins.⟦Pin⟧
  Pin.{ Repository Reference Revision } ]
```

```ethos
Emission
[ source:[ Git Repository Reference Revision ] ]
[ Resolve.{ Git Repository Reference } ]
[ Resolution.[
    Resolved.Revision
    Unresolved.Integer ] ]
[]
```

### The Source Nexus, tracking

```mermaid
flowchart TB
    subgraph si["Signal, input"]
        t["Track"]
    end
    subgraph em["Emission"]
        r["Resolve"]
    end
    subgraph ma["Matrix"]
        p["Pin, in Pins"]
    end
    subgraph so["Signal, output"]
        o["Tracked"]
        u["Unresolved"]
        n["Unobserved"]
    end
    t --> r
    r -- "Resolved" --> p
    p --> o
    r -- "Unresolved" --> u
    r -- "no outcome" --> n
```

### Every word, in the translator

```sh
source 'Track.{ https://example.org/ethos.git main }'
Tracked.4f2a9c1
```

```mermaid
sequenceDiagram
    participant C as the CLI
    participant T as the translator
    participant N as the Nexus
    participant G as git
    Note over T: a program, beside the Nexus
    Note over N: no string
    C->>T: Track, a datom
    T->>N: Track, an input
    N->>T: Resolve, an emission
    T->>G: its call
    G-->>T: its return
    T-->>N: Resolution, its outcome
    N-->>T: Tracked, an output
    T-->>C: Tracked, a datom
```

### A translator, three things

```mermaid
flowchart LR
    l["the translator library, one for all"] --> t["the Source Nexus translator"]
    e["the Source Emission, in Ethos"] --> g["its generated code"]
    g --> t
    f["one function per emission"] -- "emit, for Resolve" --> t
```

```rust
impl Emittable for Resolve {
    type Outcome = Resolution;
    fn emit(&self) -> Result<Resolution, Unobserved> { self.git.remote_revision(&self.repository, &self.reference) }
}
```

### A command line, a typed value

```ethos
Types
[ Program.String
  Verb.[ List Show ]
  Argument.[ Name.String Quiet ]
  Command.{
    Program
    Verb
    ⟦Argument⟧ } ]
```

```datom
Command.{
  /example/bin/tool
  Show
  [ Name.notes Quiet ] }
```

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

### The start of a Nexus

```mermaid
timeline
    before the start : configuration, in datom : compiled to the Nexus's Matrix file, in the state of its place
    at the start : one signal frame, handed to the Nexus, its Bootstrap : its Matrix file, read : no datom read : no argument, nothing from the environment
```

```ethos
Types
[ PlaceName.String
  Runtime.String
  State.String
  Place.{ PlaceName Runtime State }
  FrameDeadline.Integer
  RetryDelay.Integer
  Admission.{ FrameDeadline RetryDelay }
  Bootstrap.{ Place Admission } ]
```

```sh
source-pair '{ { main /example/run/nexus/main /example/state/nexus/main } { 70000 25 } }'
```

### A place, shared

```mermaid
flowchart TB
    p["a place, named once for every Nexus at it: main, next"] --> r["its runtime directory"]
    p --> s["its state directory"]
    r -- "each Nexus's four sockets, named after it" --> k["source.sock, source-meta.sock, source-translator.sock, source-meta-translator.sock"]
    s -- "each Nexus's one signal file, its Matrix, named after it" --> f["source-matrix.signal"]
    w["what follows the Nexus's name"] -- "written once, in the nexus library, the same for every Nexus" --> k
    w --> f
    n["a directory of one Nexus's own"] -. "none: each makes and removes only its own, inside" .-> p
```

### A peer, found

```mermaid
flowchart LR
    b["the Place a Nexus was started with"] -- "its runtime, then the peer's name" --> a["/example/run/nexus/main/capsule.sock"]
    c["the peer's name"] -- "written once, in the peer's own contract, and brought in" --> a
    m["a path to a peer: on meta, in a contract, in the Bootstrap"] -. "none" .-> a
```

### The start, and the translator

```mermaid
flowchart LR
    t["the translator, started before the Nexus or after it"] -- "Listening" --> n["the Nexus"]
    n -- "Acknowledged, then what its start emits, at each Listening" --> t
    n -. "no emission before Listening, and none sent again after Unsubmitted" .-> t
    e["an emission made while no translator listens"] --> u["Unsubmitted, at once"]
    g["this gate"] -- "once, in the nexus library" --> l["the lane every emission goes by"]
```

### The pair's launcher

```mermaid
flowchart LR
    l["the pair's launcher: source-pair"] -- "starts" --> p["the Nexus, and its translator"]
    l -- "dies" --> e["both are ended with it"]
    o["a Nexus that outlives its launcher"] -. "never: a second writer of its Matrix file" .-> p
```

### The bounds of serving

```mermaid
flowchart TB
    s["signal's own maxima, written once, in signal: the bytes of a frame, its depth"] -- "the frame a Nexus, a translator, a CLI admits" --> k["all alike, as the schema is"]
    s -- "the depth and the nodes a text is read to" --> t["the translator"]
    s -- "the bytes of a call's return that are read" --> t
    t -- "a return that outgrows them" --> u["Unanswered, and no more of it held"]
    a["Admission, two times: how long a frame once begun may take, how long an accept waits after it failed"] -- "data, in the Bootstrap, to the Nexus and its translator alike" --> g["changed by starting the pair anew"]
    a -. "in no Nexus's contract, on no meta" .-> c["declared once, for every Nexus"]
```

### One datom to the CLI, one value to the meta CLI

```sh
source 'Track.{ https://example.org/ethos.git main }'
source-meta 'Configure.Git./example/bin/git'
```

### A value set on meta

```mermaid
sequenceDiagram
    participant M as the meta CLI
    participant N as the Nexus
    participant T as the translator
    M->>N: Configure.Git, on meta
    Note over N: in the Matrix
    N->>T: Resolve, Git inside
    Note over T: nothing kept
```

### Between two Nexuses

```mermaid
sequenceDiagram
    participant A as a Nexus
    participant B as another Nexus
    A->>B: one connection, dialed
    A->>B: Signal
    B-->>A: Signal, on that connection
    Note over A,B: never text
```

### The greeting

```mermaid
flowchart LR
    s["a Signal: its inputs, its outputs"] --> r["every type they reach, its own or brought in"]
    r -- "digested" --> g["its greeting, first on a connection"]
    g -- "a peer whose greeting differs" --> x["refused"]
    o["a type of a contract it brings from, that the Signal does not reach"] -. "no part of" .-> g
    o -- "changes" --> k["the greeting stays, and no peer moves"]
```

### A signal file

```mermaid
flowchart LR
    p["one piece, in signal, beside the frame"] -- "writes the digest, then the value: reads the digest, then the value" --> f["a signal file: a Nexus's Matrix file"]
    f -- "begins with" --> g["the digest of the type it holds, as a connection begins with its greeting"]
    g -- "the Nexus's own" --> r["read"]
    g -- "any other" --> x["refused, as a peer is: the Nexus does not start"]
    b["bytes after its value"] --> x
    t["read as one type, then as another, to see which fits"] -. "never" .-> f
```

### A subscription

```mermaid
flowchart LR
    s["Subscribe"] -- "answered once" --> a["Subscribed: the state, whole"]
    c["an output for a subscriber, about a thing: Changed of a session, Failed of a session"] --> m["the subscriber's mailbox, once, in the nexus library"]
    m -- "holds" --> n["the newest of each: one Changed of a session, one Failed of a session"]
    c -- "a newer one of the same" --> e["takes the older's place, at the end"]
    n -- "told in the order each newest arrived, as fast as the subscriber reads" --> d["the subscriber"]
    m -. "no queue, no capacity" .-> q["bounded by the things there are: a slow subscriber misses what was between, never the newest"]
```
