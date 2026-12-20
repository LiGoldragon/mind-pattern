---
type: notion
name: capsule-nexus
version: 1.7.0
status: integrated
dependencies: [notion:nexus:1, notion:translator:0]
description: The Capsule Nexus, changed from 1.6.0 in one place, on Q10 of the audit of the tranche 2 fixes. A word that two translators write, as an effort's word and the key Codex takes an effort under, is written once, beside Model in the Capsule's contract. Message, Launch and ThreadName are declared by other modules' contracts, and how an emission wraps a signal is vision translator's.
---

### Around it

```mermaid
flowchart TB
    y["the living, or a thread, by hand: the capsule command, one datom"] --> c["the Capsule Nexus"]
    l["the Loom"] -- "its Signal" --> c
    m["the Message Nexus"] -- "a message to a Claude thread" --> c
    m -- "a message to a Codex thread" --> x["the Codex Harness Nexus"]
    x --> k["Codex's own socket"]
    c -- "its translator" --> h["herdr"]
    h --> p["the panes of a Herdr session"]
    e["every other part"] -. "never calls" .-> h
```

### By hand

```sh
capsule 'Start.{ main { Capsule Spiritual.Design } Claude Fable.ExtraHigh /home/li/primary None }'
Started.{ main 3 }
capsule 'Prompt.{ { main 3 } Notice.«The fix is landed.» }'
Prompted
capsule 'Press.{ { main 3 } [ Escape ] }'
Pressed
capsule 'List.main'
Listed.[
  { { main 3 } Claude Some.{ Capsule Spiritual.Design } Some.Fable.ExtraHigh }
  { { main 4 } Codex Some.{ Capsule Somatic.Code } Some.Astra.Medium }
  { { main 5 } Claude None None } ]
capsule 'Close.{ main 3 }'
Closed
```

### Signal

```ethos
Signal
[ :nexus:[ Unobserved ]
  :message:signal:[ Message ]
  :harness:[ Launch ]
  :loom:[ ThreadName ] ]
[ Start.{ Session ThreadName Harness Model Directory Option<Launch> }
  Prompt.{ Pane Message }
  Press.{ Pane ⟦Key⟧ }
  Close.Pane
  List.Session ]
[ Started.Pane
  Prompted
  Pressed
  Closed
  Listed.⟦Known⟧
  Unstarted.Integer
  Unprompted.Integer
  Unpressed.Integer
  Unclosed.Integer
  Unlisted.Integer
  Unlaunchable
  Unobserved ]
[ Program.String
  Milliseconds.Integer
  Herdr.{ Program Milliseconds }
  Session.String
  PaneId.String
  Pane.{ Session PaneId }
  Directory.String
  Harness.[ Claude Codex ]
  QuintupleEffort.[ Low Medium High ExtraHigh Max ]
  SextupleEffort.[ Low Medium High ExtraHigh Max Ultra ]
  Model.[
    Fable.QuintupleEffort
    Opus.QuintupleEffort
    Sonnet.QuintupleEffort
    Haiku.QuintupleEffort
    Astra.SextupleEffort
    Sol.SextupleEffort
    Luna.QuintupleEffort
    Terra.SextupleEffort ]
  ModelId.String
  Latest.{ Model ModelId }
  Latests.⟦Latest⟧
  Key.[ Escape Enter Tab Up Down ControlC ]
  Known.{ Pane Harness Option<ThreadName> Option<Model> } ]
```

### A model: the variant, its effort, its id

```mermaid
flowchart LR
    v["Astra, a variant: listed once, in Model"] -- "matched on, in Start and in a listing" --> s["the Signal"]
    e["its effort, in the range that model has: Astra.Medium"] -- "carried by the variant" --> s
    e -- "kept with its session, so a resumed session runs on the effort it ran on" --> r["Resume"]
    l["a Latest: the model, written at any one of its efforts, and its id, gpt-6.4-astra"] -- "set on meta, kept by the variant alone" --> c["Latests: one Latest for a model"]
    c -- "read into AgentStart" --> t["the harness's own command line"]
    n["a new model comes out"] -- "one Configure.Latest, nothing compiled" --> c
```

### By the variant alone, written once

```mermaid
flowchart LR
    f["on Latests, in the Capsule's contract, beside Model and Latest: the id of a model, by its variant; a Latest set, in place of that model's"] -- "written once" --> o["one fact"]
    c["the Capsule Nexus"] -- "calls" --> f
    x["the Codex Harness Nexus, which brings Latests in"] -- "calls" --> f
```

### The session a harness begins or resumes

```mermaid
flowchart LR
    n["None"] -- "the harness begins a session of its own" --> c["the harness's own command line, written by the translator"]
    b["Launch, Begin: a session id"] -- "the harness begins that session" --> c
    r["Launch, Resume: a session id"] -- "the harness resumes that session" --> c
    b -- "a harness that takes no id to begin, as Codex" --> x["Unlaunchable: no emission is made"]
```

### Meta signal

```ethos
Signal
[ signal:[ Herdr Latest ] ]
[ Configure.Set ]
[ Configured.Set
  Unconfigured ]
[ Set.[ Herdr Latest ] ]
```

```sh
capsule-meta 'Configure.Herdr.{ /example/bin/herdr 60000 }'
Configured.Herdr.{ /example/bin/herdr 60000 }
capsule-meta 'Configure.Latest.{ Astra.Medium gpt-6.4-astra }'
Configured.Latest.{ Astra.Medium gpt-6.4-astra }
```

### Matrix

```ethos
Matrix
[ signal:[ Herdr Latests ] ]
[ Configuration.{ Herdr Latests } ]
[]
[]
[]
```

### The Configuration, whole

```mermaid
flowchart TB
    f["the configuration signal file: Herdr, and the Latests"] -- "read at the start" --> c["Configuration"]
    n["no file"] --> x["the Nexus does not start"]
    s["Configure, on meta"] -- "replaces one value, Herdr or the Latest of that model, in the file and then in the Configuration: Configured" --> c
    s -- "the file cannot be written" --> u["Unconfigured: nothing changed"]
    c -- "a Start whose model has its Latest" --> a["finds its id"]
    c -- "a Start whose model has none" --> l["Unlaunchable: no emission is made"]
```

### A word, or a value

```mermaid
flowchart LR
    w["a word of a program's own interface: a herdr verb, a harness's flag, herdr's limit on a name"] -- "written once, in the translator's function for that call" --> t["changes only when that program changes"]
    e["a word two translators write, the Capsule's and the Codex Harness Nexus's: an effort's word, the key Codex takes an effort under"] -- "written once, beside Model in the Capsule's contract, which both already bring in" --> t
    v["a value that changes while the interface stays: the herdr program, its time, a session, a model's id"] -- "data: configured, or carried in the Signal" --> d["changes while the system runs"]
```

### Herdr holds every pane

```mermaid
flowchart LR
    s["Start"] -- "the thread's name, written as its datom and reported to herdr; the model and its effort, in the name herdr knows the harness by" --> h["herdr"]
    h -- "at each List, read back as types" --> k["Known: the pane, its harness, its thread's name, its model"]
    o["a harness started outside the Capsule"] -- "listed with its harness alone" --> k
    r["a Capsule Nexus started anew"] -- "lists the same" --> k
    k -- "counted by matching" --> q["how many panes run Codex, and on which models"]
```

### Emission

```ethos
Emission
[ signal:[ Herdr Session Pane Directory Harness Model ModelId Key Known ]
  :message:signal:[ Message ]
  :harness:[ Launch ]
  :loom:[ ThreadName ] ]
[ WorkspaceCreate.{ Herdr Session Directory ThreadName }
  PaneReport.{ Herdr Pane ThreadName }
  AgentStart.{ Herdr Pane Harness Model ModelId Option<Launch> }
  AgentPrompt.{ Herdr Pane Message }
  SendKeys.{ Herdr Pane ⟦Key⟧ }
  PaneClose.{ Herdr Pane }
  AgentList.{ Herdr Session } ]
[ Creating.[
    Created.Pane
    Uncreated.Integer ]
  Reporting.[
    Reported
    Unreported.Integer ]
  Starting.[
    Started
    Unstarted.Integer ]
  Prompting.[
    Prompted
    Unprompted.Integer ]
  Pressing.[
    Pressed
    Unpressed.Integer ]
  Closing.[
    Closed
    Unclosed.Integer ]
  Listing.[
    Listed.⟦Known⟧
    Unlisted.Integer ] ]
[]
```

### Each input, its emissions

| Input | Emissions, in order | Output | Where herdr refuses |
|---|---|---|---|
| `Start` | `WorkspaceCreate`, `PaneReport`, `AgentStart` | `Started` | `PaneClose` of the pane it made, then `Unstarted` |
| `Prompt` | `AgentPrompt` | `Prompted` | `Unprompted` |
| `Press` | `SendKeys` | `Pressed` | `Unpressed` |
| `Close` | `PaneClose` | `Closed` | `Unclosed` |
| `List` | `AgentList` | `Listed` | `Unlisted` |

### How a herdr call ends

```mermaid
flowchart LR
    c["a herdr call"] -- "herdr exited 0" --> d["the emission's own outcome: Prompted"]
    c -- "herdr exited otherwise" --> r["its refusal, with herdr's exit status and no other number: Unprompted.1"]
    c -- "herdr could not be run" --> u["Unobserved, Rejected.Unadmitted: nothing was done"]
    c -- "herdr exited 0, and a reply the outcome needs cannot be read" --> v["Unobserved, Unanswered: the call may have been made"]
    c -- "herdr outlasted the Milliseconds configured, and was stopped" --> v
```

### What a harness exposes

```mermaid
flowchart LR
    f["what a harness exposes: its quota, its reset"] -- "becomes a function of" --> n["its Harness Nexus"]
    n -- "exposed through" --> k["a special kind of Signal in the Capsule Nexus"]
```
