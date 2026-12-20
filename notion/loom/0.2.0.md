---
type: notion
name: loom
version: 0.2.0
status: integrated
dependencies: [vision:nexus:1, notion:translator:0, notion:capsule-nexus:1, notion:harness-nexus:1]
description: Keeps faculties and manages their threads. Drawn again from his words of 26 November to 19 December 2026, on the Capsule and Harness Nexuses as proposed beside it. Left until a part carries them, a faculty's frame, its effort, and how a thread is given its modules, with the start that fails on a missing dependency and the forced start above a size.
---

### Faculty, thread, fiber, frame

| | elsewhere | |
|---|---|---|
| a faculty | an agent | one power of the machine, under one name |
| a thread | a session | one run of a faculty; it ends in a crystallization, which starts the next |
| a fiber | a subagent | one piece of a thread's work; it has no name |
| a frame | a sandbox | an isolated environment that threads run in |

### Around it

```mermaid
flowchart TB
    y["the living, or a thread, by hand: the loom command, one datom"] --> l["the Loom: the faculties, and their threads"]
    l -- "Signal" --> a["the Claude Harness Nexus"]
    l -- "Signal" --> x["the Codex Harness Nexus"]
    a -- "Signal" --> c["the Capsule Nexus"]
    m["the Message Nexus: every message"] --> c
    m --> x
```

### Gained from other nexuses

```mermaid
flowchart LR
    l["the Loom"] -- "holds, of each nexus it uses, only" --> c["its signal contract"]
    c -- "gains through it" --> f["what that nexus does"]
    f -- "so that" --> k["a fault is fixed in one nexus, and not in a monolith"]
```

| what | whose |
|---|---|
| a session: its start, its stop, its state, its tokens | the Harness Nexus of its harness |
| Herdr and its panes | the Capsule Nexus |
| every message between threads | the Message Nexus |
| a module | the Pattern Nexus |

### The name of a thread

```ethos
Types
[ Faculty.String
  ThreadName.{
    Domain.String
    Aspect.[
      Spiritual.Faculty
      Psychic.Faculty
      Somatic.Faculty ] } ]
```

```datom
{ Cosmology Spiritual.Higher }
```

```mermaid
flowchart TB
    d["the domain"] -- "what the faculty works on" --> n["the faculty's name, whatever its model"]
    a["the aspect, carrying the faculty's own name"] -- "what it does there" --> n
    n -- "is the name of" --> t["each of its threads"]
    w["a faculty that works on no one thing"] -- "has the domain" --> m["Main"]
    s["a second model on the same work"] -- "is" --> q["another faculty, named for what it does there"]
```

### A faculty belongs to its aspect

```mermaid
flowchart LR
    subgraph sp["Spiritual"]
        a["Higher"]
    end
    subgraph ps["Psychic"]
        b["Higher"]
    end
    a -. "not the same faculty" .- b
```

### The name of a module

```ethos
Types
[ Module.{
    ModuleType.String
    ModuleName.String
    ModuleNumber.String } ]
```

```datom
{ Vision loom 0 }
```

### Declared once

```mermaid
flowchart LR
    t["ThreadName and Module: the Loom's library"] -- "brought in by" --> c["every contract that names a thread or a module"]
```

### By hand

```sh
loom 'Start.{ Loom Spiritual.Higher }'
Started.0b9f3c1e-5a7d-4e2b-9c41-7d2a6f8e1b30
loom 'Start.{ Loom Spiritual.Higher }'
Busy.{ Loom Spiritual.Higher }
loom List
Listed.[
  { { Cosmology Spiritual.Higher }
    «The three aspects, their kinds, and the words for them.»
    None }
  { { Loom Spiritual.Higher }
    «The faculties, and the managing of their threads.»
    Some.{ 0b9f3c1e-5a7d-4e2b-9c41-7d2a6f8e1b30 Flowing.Rested 84210 Up } } ]
loom 'Stop.{ Loom Spiritual.Higher }'
Stopped
loom 'Resume.{ Loom Spiritual.Higher }'
Resumed
loom 'End.{ Loom Spiritual.Higher }'
Ended
loom 'Adopt.{
  { Cosmology Spiritual.Higher }
  5c81d2f7-3a06-4e9b-b1d4-08f7a2c6e935
  Some.{ main 7 } }'
Adopted
```

### Signal

```ethos
Signal
[ :nexus:[ Unobserved ]
  :loom:[ ThreadName Module ]
  :harness:[ SessionId State Tokens ]
  :capsule:signal:[ Harness Model Directory Pane ] ]
[ Start.ThreadName
  Stop.ThreadName
  Resume.ThreadName
  End.ThreadName
  Adopt.{ ThreadName SessionId Option<Pane> }
  Resolve.ThreadName
  List ]
[ Started.SessionId
  Stopped
  Resumed
  Ended
  Adopted
  Resolved.Definition
  Listed.⟦Listing⟧
  Unknown.ThreadName
  Busy.ThreadName
  Threadless.ThreadName
  Refused.Integer
  Unobserved ]
[ Definition.{
    ThreadName
    Description.String
    Harness
    Model
    Directory
    ⟦Module⟧ }
  Registration.{
    FacultyId.String
    Definition }
  Change.[
    ThreadName
    Description
    Harness
    Model
    Directory
    Add.Module
    Remove.Module ]
  File.String
  Presence.[ Up Down ]
  Observed.{ SessionId State Tokens Presence }
  Listing.{ ThreadName Description Option<Observed> } ]
```

### Started by Start alone

```mermaid
stateDiagram-v2
    direction LR
    state "no thread" as None
    state "a thread, its harness up" as Up
    state "a thread, its harness down" as Down
    None --> Up: Start, or Adopt
    Up --> Down: Stop
    Down --> Up: Resume, on the same session
    Up --> None: End
    Down --> None: End
```

```mermaid
flowchart LR
    s["Start, given by hand"] -- "alone starts" --> n["a faculty's thread"]
    e["a thread ended"] -- "stays ended" --> d["no thread, until the next Start"]
    l["the Loom"] -. "starts none on its own" .-> n
```

### What Start gives the Harness Nexus

```mermaid
flowchart TB
    d["the definition, as it then stands"] -- "its harness, a variant matched on" --> w["the Harness Nexus of that harness"]
    d -- "its name, written by the translator as its datom" --> g["Label"]
    d -- "its model, its directory" --> m["Model, Directory"]
    g --> w
    m --> w
    w -- "Started: the session's id" --> t["Threads: that session, under the faculty's identity"]
```

### The Harness Nexuses are the masters of Threads

```mermaid
flowchart LR
    h["each Harness Nexus, at each List"] -- "every session it keeps: its state, its tokens, whether its harness is up" --> l["what the Loom lists of each thread"]
    h -- "a session it keeps no more" --> d["leaves Threads"]
    m["the Matrix"] -- "keeps of a thread only" --> b["its session, its faculty's identity, its harness"]
```

### What each is about

```mermaid
flowchart LR
    f["a faculty"] -- "carries, in its definition" --> d["a short description"]
    d -- "is shown" --> l["where the faculties are listed"]
    l -- "so that another thread, or the living, can tell" --> w["what each is about, and where a matter belongs"]
```

### How an input ends

```mermaid
flowchart LR
    i["an input"] -- "done" --> a["its own output"]
    i -- "names a faculty not defined" --> u["Unknown"]
    i -- "Start, Adopt or Remove, and the faculty has a thread" --> b["Busy"]
    i -- "Stop, Resume or End, and it has none" --> t["Threadless"]
    i -- "its Harness Nexus refused it" --> r["Refused, with the code it gave"]
    i -- "no outcome came" --> o["Unobserved"]
```

### Meta signal

```ethos
Signal
[ :nexus:[ Unobserved ]
  :loom:[ ThreadName ]
  signal:[ Definition Registration Change File ] ]
[ Define.Definition
  Amend.{ ThreadName Change }
  Remove.ThreadName
  Write.File ]
[ Defined.Registration
  Amended.Definition
  Removed.Registration
  Written
  Unknown.ThreadName
  Taken.ThreadName
  Busy.ThreadName
  Unwritten.Integer
  Unobserved ]
[]
```

```sh
loom-meta 'Define.{
  { Loom Spiritual.Higher }
  «The faculties, and the managing of their threads.»
  Claude
  Fable
  /home/li/primary
  [ { Vision loom 0 }
    { Vision ethos 0 } ] }'
Defined.{
  q7m2
  { { Loom Spiritual.Higher }
    «The faculties, and the managing of their threads.»
    Claude
    Fable
    /home/li/primary
    [ { Vision loom 0 }
      { Vision ethos 0 } ] } }
loom-meta 'Amend.{
  { Loom Spiritual.Higher }
  Model.Opus }'
Amended.{
  { Loom Spiritual.Higher }
  «The faculties, and the managing of their threads.»
  Claude
  Opus
  /home/li/primary
  [ { Vision loom 0 }
    { Vision ethos 0 } ] }
loom-meta 'Amend.{
  { Cosmology Spiritual.Higher }
  ThreadName.{ Loom Spiritual.Higher } }'
Taken.{ Loom Spiritual.Higher }
loom-meta 'Write./example/loom/faculties.datom'
Written
```

### A faculty is its definition

```mermaid
flowchart TB
    f["a faculty"] -- "is" --> d["its definition, one datom, kept in the Matrix"]
    r["the Rust"] -. "holds nothing of it" .-> d
```

### Its identity

```mermaid
flowchart TB
    d["Define"] -- "Forge: the translator, at random" --> i["the faculty's identity"]
    i -- "never changes" --> n["though its name may"]
    t["each thread"] -- "is kept under" --> i
```

### Amend

```mermaid
flowchart TB
    a["Amend"] -- "changes" --> v["one value of a definition alone, its name among them"]
    v -- "a rename" --> n["the next thread starts under the new name"]
    v -- "a rename onto a name in use" --> t["refused, Taken"]
```

### The configuration, whole

```mermaid
flowchart TB
    f["the configuration signal file: every Registration"] -- "read at the start" --> r["Registrations"]
    m["Define, Amend, Remove, on meta"] -- "each changes one faculty alone" --> r
    r -- "Write, on meta" --> f
```

### Matrix

```ethos
Matrix
[ signal:[ Registration FacultyId ]
  :harness:[ SessionId ]
  :capsule:signal:[ Harness ] ]
[ Registrations.⟦Registration⟧
  Threads.⟦Thread⟧
  Thread.{ FacultyId Harness SessionId } ]
[]
[]
[]
```

### Emission

```ethos
Emission
[ :loom:[ ThreadName ]
  :capsule:signal:[ Label ]
  signal:[ FacultyId Registration File ] ]
[ Forge
  NameWrite.ThreadName
  ConfigurationWrite.{ File ⟦Registration⟧ } ]
[ Forging.[
    Forged.FacultyId
    Unforged.Integer ]
  Naming.[
    Named.Label ]
  Writing.[
    Written
    Unwritten.Integer ] ]
[]
```

### Each input, its calls

| Input | Emissions | To the faculty's Harness Nexus | In the Matrix | Output |
|---|---|---|---|---|
| `Define`, on meta | `Forge` | | the faculty joins `Registrations` | `Defined` |
| `Amend`, on meta | | | one value of its definition is replaced | `Amended` |
| `Remove`, on meta | | | the faculty leaves `Registrations` | `Removed` |
| `Write`, on meta | `ConfigurationWrite` | | | `Written` |
| `Start` | `NameWrite` | `Start` | the session joins `Threads` | `Started` |
| `Stop` | | `Stop` | | `Stopped` |
| `Resume` | | `Resume` | | `Resumed` |
| `End` | | `End` | the thread leaves `Threads` | `Ended` |
| `Adopt` | `NameWrite` | `Adopt` | the session joins `Threads` | `Adopted` |
| `Resolve` | | | | `Resolved` |
| `List` | | `List`, to each | a thread whose session is kept no more leaves `Threads` | `Listed` |
