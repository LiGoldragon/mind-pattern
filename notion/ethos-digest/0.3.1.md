---
type: notion
name: ethos-digest
version: 0.3.1
status: integrated
dependencies: [notion:ethos-signal:0, notion:ethos-meta-signal:0, notion:nexus:1]
description: What the digest of a type is, and so what the greeting of a Signal covers; in 0.3.1, said of types that reach each other, and of what bears the greeting.
---

### The digest of a type

```mermaid
flowchart LR
    t["a type"] -- "its declaration, as it prints" --> d["its digest"]
    t -- "each type it names, in the order written" --> n["that type's digest"]
    n --> d
    c["a type it is already inside of"] -- "is named, not entered again" --> d
    w["a type reached by two ways"] -- "gives its one digest, each time" --> d
```

### Inside itself: Lock names Lock

```ethos
Library
[]
[ LockId.Integer
  LockName.String
  Lock.{
    LockId
    LockName
    ⟦ String ⟧
    Option<Lock> } ]
```

### By two ways: Output reaches LockId through Lock, and through Unknown

```ethos
Signal
[]
[ Release.LockId
  Observe ]
[ Released.Lock
  Observed.⟦ Lock ⟧
  Unknown.LockId ]
[ LockId.Integer
  LockName.String
  Lock.{ LockId LockName } ]
```

### Types that reach each other

```mermaid
flowchart LR
    a["Alpha, digested"] -- "enters" --> b["Beta, where Alpha is named and not entered"]
    b --> g["what Beta gives inside Alpha"]
    g -. "is not" .-> h["the digest Beta bears, where Beta enters Alpha"]
    o["outside such a group"] --> e["what a type gives is the digest it bears"]
```

```ethos
Library
[]
[ Alpha.{ Option<Beta> }
  Beta.{ ⟦ Alpha ⟧ } ]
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

### What it reaches

```mermaid
flowchart LR
    i["Input"] --> t["Track"]
    t --> a["Repository"]
    t --> b["Reference"]
    o["Output"] --> k["Tracked"]
    k --> c["Revision"]
    o --> u["Unresolved"]
    o --> v["Unobserved, brought in"]
    g["Git"] -. "reached by neither" .- i
```

### The greeting is the Signal's

```mermaid
flowchart LR
    i["Input"] -- "bears, as every type does" --> d["its own digest, the same wherever it is named"]
    o["Output"] -- "bears" --> e["its own digest"]
    d --> g["the greeting, borne apart: the Signal's alone"]
    e --> g
    f["the digest of a whole file, and of every contract it names"] -. "in its place" .-> g
```

### What bears the greeting

```mermaid
flowchart LR
    c["a connection"] -- "is opened to send" --> i["Input"]
    i -- "so, in the Rust, it bears" --> g["the greeting, apart from its digest"]
    s["a type made for the Signal, to bear it"] -. "none" .-> g
```

### A type that names Input takes in Input's digest, never the greeting: Flow's `invocation.ethos`

```ethos
Library
[ flow_ethos:OrdinarySocketPath
  signal_flow:Input ]
[ Invocation.{ OrdinarySocketPath Input }
  HookConfiguration.{ OrdinarySocketPath } ]
```

### Git changes

```mermaid
flowchart LR
    c["Git, declared anew"] --> s["signal.ethos does not reach it: its greeting stays"]
    c --> m["meta.ethos reaches it: its greeting moves"]
```

```ethos
Signal
[ signal:[ Git ] ]
[ Configure.Git ]
[ Configured.Git ]
```

### A type brought in

```mermaid
flowchart LR
    u["Unobserved, of nexus"] -- "bears" --> d["its own digest, made where it is declared"]
    d --> g["the greeting of the Signal that reaches it"]
    r["the rest of nexus"] -. "no part of" .-> g
```

### A type of a layer below signal

```mermaid
flowchart LR
    s["signal"] -- "holds" --> w["what a digest is"]
    l["the layers below it: protos, datom codec"] -. "cannot bear one" .-> w
    e["a type of theirs: Error, of protos"] -- "its name stands for it" --> b["as a built-in's does"]
```

```ethos
Library
[]
[ Failure.{ :protos:Error String } ]
```

### A type written by hand

```mermaid
flowchart LR
    h["a type written by hand, named by a declaration"] -- "bears its digest" --> b["by hand"]
    h -- "of this crate, or of another" --> s["alike"]
    n["one that bears none"] --> r["does not build"]
    n -. "never" .-> q["left out in silence"]
```

```ethos sketch
Library
[ :crate:clock:[ Instant ] ]
[ Stamped.{ Instant String } ]
```
