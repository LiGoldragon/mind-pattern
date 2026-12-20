---
type: notion
name: ethos-emission
version: 0.2.0
status: integrated
dependencies: [notion:ethos-signal:0]
description: The emission file of a Nexus, and how an emission wraps signal; in 0.2.0, an emission is a type of its own.
---

### An emission file

```mermaid
flowchart LR
    f["emission.ethos"] -- "is" --> c["a contract of its own: what the Nexus sends out"]
    f -- "first" --> i["its imports"]
    f -- "second" --> e["its emissions"]
    f -- "third" --> o["its outcomes"]
    o -- "at the place of an emission" --> p["what the translator observed of it: Resolution, of Resolve"]
    f -- "fourth" --> t["its types"]
```

### An emission wraps signal

```mermaid
flowchart TB
    s["signal types: Repository, Reference"] -- "brought in by its imports" --> e["an emission: Resolve"]
    w["what the call needs besides: Git"] --> e
    e -- "to the translator" --> c["one call"]
    c -- "what returned, as signal types" --> o["its outcome: Resolution"]
```

### `emission.ethos`, of the Source Nexus

```ethos
Emission
[ signal:[ Git Repository Reference Revision ] ]
[ Resolve.{ Git Repository Reference } ]
[ Resolution.[
    Resolved.Revision
    Unresolved.Integer ] ]
[]
```

### An emission is a type of its own

```mermaid
flowchart LR
    e["an emission: Resolve"] -- "generates" --> t["a type of its own name"]
    u["an outcome: Resolution"] -- "generates" --> v["a type of its own name"]
    t -- "bears" --> v
    c["what an emission carries"] -. "bears no outcome" .-> v
    t --> k["two emissions may carry one type"]
    t --> b["a type of another contract is carried bare"]
```

### The Rust wanted from that file

```rust
pub struct Resolve { pub git: signal::Git, pub repository: signal::Repository, pub reference: signal::Reference }
pub enum Resolution { Resolved(signal::Revision), Unresolved(i64) }
impl Emitted for Resolve { type Outcome = Resolution; }
```

### The Rust ethos-zero 32.2.2 generates from it

```rust
pub struct Resolve_Data { pub git: signal::Git, pub repository: signal::Repository, pub reference: signal::Reference }
pub enum Resolution_Data { Resolved(signal::Revision), Unresolved(i64) }
impl Emitted for Resolve_Data { type Outcome = Resolution_Data; }
```

### A type of another contract, carried bare

```ethos
Emission
[ :flow:signal:[ Output ] ]
[ Print.Output ]
[ Printed.Integer ]
[]
```

### The Rust wanted from it

```rust
pub struct Print(pub flow::signal::Output);
pub struct Printed(pub i64);
impl Emitted for Print { type Outcome = Printed; }
```

### The Rust ethos-zero 32.2.2 generates from it: the outcome, bound on the other contract's type

```rust
impl Emitted for flow::signal::Output { type Outcome = i64; }
```

### The signal types of another contract

```mermaid
flowchart LR
    a["another contract: the signal of Flow"] -- "declares, once" --> t["FlowName"]
    t -- "brought in" --> e["this contract: the emission of the Nexus that wraps Herdr"]
    e -. "never declares it again" .-> n["no redundancy"]
```

```ethos
Emission
[ :flow:signal:[ FlowName ] ]
[ Rename.{ Pane FlowName } ]
[ Renaming.[
    Renamed
    Unrenamed.Integer ] ]
[ Pane.String ]
```

### The type itself goes out

```mermaid
flowchart LR
    n["the Nexus"] -- "Rename, the FlowName inside it as it came" --> t["the translator"]
    t -- "writes the FlowName as its datom" --> p["the title of the pane"]
    n -. "never" .-> s["makes the string"]
```

### The emission, as data

```datom sketch
Rename.{ w7 { Psyche ethos Fable } }
```

### The title the pane then shows

```datom sketch
{ Psyche ethos Fable }
```

### Going out only

```mermaid
flowchart LR
    o["going out"] --> e["an emission: the signal, wrapped in where it goes"]
    i["coming in"] --> s["the signal itself: nothing to wrap"]
```
