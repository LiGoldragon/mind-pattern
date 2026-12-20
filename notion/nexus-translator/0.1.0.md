---
type: notion
name: nexus-translator
edition: "{ Nexus First Main }"
version: 0.1.0
status: proposed
dependencies: [notion:nexus:2]
---

### All the string logic, in the translator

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
    Note over N: no string logic
    C->>T: Track, a datom
    T->>N: Track, an input
    N->>T: Resolve, an emission
    T->>G: its call
    G-->>T: its return
    T-->>N: Resolution, its outcome
    N-->>T: Tracked, an output
    T-->>C: Tracked, a datom
```

### One library, in every translator

```mermaid
flowchart TB
    subgraph one["written once"]
        l["the translator library"]
    end
    subgraph each["written for one Nexus, here the Source Nexus"]
        g["the code generated from its Emission, in Ethos: Resolve, Resolution"]
        f["one function for each emission, by hand: emit, for Resolve"]
    end
    l -- "built into" --> s["the Source translator, a program"]
    g --> s
    f --> s
    l -- "built into" --> c["the Capsule translator, a program"]
    l -- "built into" --> m["the Message translator, a program"]
```

### What the library does, in each

```mermaid
flowchart LR
    l["the translator library"] --> a["the sockets: where a CLI reaches the translator, where its Nexus does"]
    l --> b["a datom, read into signal; signal, written as a datom"]
    l --> d["an emission taken from the Nexus, its emit called, its outcome sent back"]
```

### The one function, for Resolve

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
