---
type: notion
name: nexus
version: 1.8.0
status: proposed
description: The general architecture of a Nexus. Changed from 1.7.0 in three places, each on a question from the building of it. The name in a Place is written PlaceName, as the code declares it. A Nexus emits nothing before its translator's Listening, and sends nothing again after Unsubmitted. The pair's launcher ends its children when it dies. How a type is digested is Ethos's.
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
    before the start : configuration, in datom : compiled to configuration.signal, in the state of the Nexus's place
    at the start : one signal frame, handed to the Nexus, its Bootstrap : configuration.signal, read : no datom read : no argument, nothing from the environment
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
source-pair '{ { source /example/run/source /example/state/source } { 70000 25 } }'
```

### One name, for every Nexus

```mermaid
flowchart LR
    p["the place, already the Nexus's own: /example/state/source"] --> f["configuration.signal, in it"]
    w["that name"] -- "written once, in the serving library" --> f
    x["the Nexus's name, in the file's name"] -. "said twice, so gone" .-> f
```

### The start, and the translator

```mermaid
flowchart LR
    t["the translator, started before the Nexus or after it"] -- "Listening" --> n["the Nexus"]
    n -- "Acknowledged, then what its start emits" --> t
    n -. "no emission before Listening, and none sent again after Unsubmitted" .-> t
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
    p["one piece, in signal, beside the frame"] -- "writes the digest, then the value: reads the digest, then the value" --> f["a signal file: a Matrix, configuration.signal"]
    f -- "begins with" --> g["the digest of the type it holds, as a connection begins with its greeting"]
    g -- "the Nexus's own" --> r["read"]
    g -- "any other" --> x["refused, as a peer is: the Nexus does not start"]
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
