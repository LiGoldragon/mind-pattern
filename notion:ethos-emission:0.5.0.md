---
type: notion
name: ethos-emission
version: 0.5.0
status: integrated
dependencies: [notion:ethos-signal:0]
description: The emission file of a Nexus, and how an emission wraps signal; in 0.5.0, a bare emission named for a built-in is refused as one named for a type brought in is, and a unit emission's variant carries nothing.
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
```

### An emission is a type of its own; an outcome is not

```mermaid
flowchart LR
    e["an emission: Resolve"] -- "generates" --> t["a type of its own name"]
    t -- "bears, as its outcome" --> c["what its outcome carries"]
    u["an outcome: Resolution"] -- "is" --> v["a variant of Outcome, and no type"]
    v --> n["it may bear the name of its emission, or of a trait written by hand"]
    t --> k["two emissions may carry one type"]
    t --> b["a type of another contract is carried, under the emission's own head"]
```

### The Rust wanted from that file

```rust
pub struct Resolve { pub git: signal::Git, pub repository: signal::Repository, pub reference: signal::Reference }
pub enum Resolution_Data { Resolved(signal::Revision), Unresolved(i64) }
pub enum Outcome { Resolution(Resolution_Data) }
impl Emitted for Resolve { type Outcome = Resolution_Data; }
```

### One head, an emission and its outcome: Flow's `emission.ethos`, cut short

```ethos
Emission
[]
[ Herdr.HerdrCommand
  Git.GitCommand ]
[ Herdr.ProcessReply
  Git.ProcessReply ]
[ HerdrCommand.[ ListSessions Snapshot ]
  GitCommand.[ ShowsWorkTree Add.ArchivePath ]
  ArchivePath.String
  Printout.{ Stdout.String Stderr.String }
  ProcessReply.[ Unstarted.String Succeeded.Printout Failed.Printout Cancelled TimedOut ] ]
```

### The Rust wanted from it

```rust
pub struct Herdr(pub HerdrCommand);
pub struct Git(pub GitCommand);
pub enum Outcome { Herdr(ProcessReply), Git(ProcessReply) }
impl Emitted for Herdr { type Outcome = ProcessReply; }
impl Emitted for Git { type Outcome = ProcessReply; }
```

### A bare emission

```mermaid
flowchart LR
    b["a bare emission"] -- "no type of that name in its file" --> u["a unit of its own: ClaudeUsage"]
    b -- "a type its own file declares" --> d["is that type: Send"]
    b -- "a type that is not its file's: brought in, or built in" --> r["refused"]
    r -- "wanted" --> w["a head of its own, carrying it: Print.Output, Count.Integer"]
```

### Bare: energy-nexus's `emission.ethos`, cut short

```ethos
Emission
[ :signal_energy_nexus:[ Recipient Provider Level Reading ] ]
[ ClaudeUsage
  Send ]
[ ClaudeUsageObserved.Observation
  ReminderSent.Delivery ]
[ Send.{ Recipient Provider Level }
  Observation.[ Observed.Reading Down ]
  Delivery.[ Sent Down ] ]
```

### A unit emission

```mermaid
flowchart LR
    u["a unit emission: ClaudeUsage"] -- "its type" --> t["bears its outcome"]
    u -- "its variant, in Emission" --> v["carries nothing"]
    v --> d["its datom: its head alone"]
```

```rust
pub struct ClaudeUsage {}
pub enum Emission { ClaudeUsage, Send(Send) }
impl Emitted for ClaudeUsage { type Outcome = Observation; }
```

```datom
ClaudeUsage
```

### Refused: a type brought in

```ethos
Emission
[ :flow:signal:[ Output ] ]
[ Output ]
[ Printed.Integer ]
```

### Wanted

```ethos
Emission
[ :flow:signal:[ Output ] ]
[ Print.Output ]
[ Printed.Integer ]
```

```rust
pub struct Print(pub flow::signal::Output);
impl Emitted for Print { type Outcome = i64; }
```

### Refused: a built-in

```ethos
Emission
[]
[ Integer ]
[ Counted ]
```

### Wanted

```ethos
Emission
[]
[ Count.Integer ]
[ Counted ]
```

```rust
pub struct Count(pub i64);
impl Emitted for Count { type Outcome = (); }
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
