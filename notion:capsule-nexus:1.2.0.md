---
type: notion
name: capsule-nexus
version: 1.2.0
status: integrated
topic: capsule
dependencies: [vision:nexus:1, notion:translator:0]
description: The Capsule Nexus, made simpler than 1.1.0 under his word of 18 December 2026 to simplify what is unreliable. Herdr holds every pane, so the Matrix keeps none and a listing survives a new start; a Start that fails leaves no pane behind. Message and Launch are declared by other modules' contracts, and how an emission wraps a signal is vision translator's.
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
capsule 'Start.{ main «{ Design Capsule }» Claude Fable /home/li/primary None }'
Started.{ main 3 }
capsule 'Prompt.{ { main 3 } Notice.«The fix is landed.» }'
Prompted
capsule 'Press.{ { main 3 } [ Escape ] }'
Pressed
capsule 'List.main'
Listed.[
  { { main 3 } Claude Some.«{ Design Capsule }» Some.Fable }
  { { main 4 } Codex Some.«{ Code Capsule }» Some.Astra }
  { { main 5 } Claude None None } ]
capsule 'Close.{ main 3 }'
Closed
```

### Signal

```ethos
Signal
[ :nexus:[ Unobserved ]
  :message:signal:[ Message ]
  :harness:[ Launch ] ]
[ Start.{ Session Label Harness Model Directory Option<Launch> }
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
  Unobserved ]
[ Herdr.String
  Session.String
  PaneId.String
  Pane.{ Session PaneId }
  Label.String
  Directory.String
  Harness.[ Claude Codex ]
  Model.[ Fable Opus Sonnet Haiku Astra Sol Luna Terra ]
  ModelId.String
  Latest.{ Model ModelId }
  Key.[ Escape Enter Tab Up Down ControlC ]
  Known.{ Pane Harness Option<Label> Option<Model> } ]
```

### A model: the variant, and its id

```mermaid
flowchart LR
    v["Astra, a variant"] -- "matched on, in Start and in a listing" --> s["the Signal"]
    i["gpt-6.4-astra, its id"] -- "set on meta, read into AgentStart" --> t["the harness's own command line"]
    n["a new model comes out"] -- "one Configure.Latest, nothing compiled" --> i
```

### The session a harness begins or resumes

```mermaid
flowchart LR
    n["None"] -- "the harness begins a session of its own" --> c["the harness's own command line, written by the translator"]
    b["Launch, Begin: a session id"] -- "the harness begins that session" --> c
    r["Launch, Resume: a session id"] -- "the harness resumes that session" --> c
```

### Meta signal

```ethos
Signal
[ signal:[ Herdr Latest ] ]
[ Configure.Set ]
[ Configured.Set ]
[ Set.[ Herdr Latest ] ]
```

```sh
capsule-meta 'Configure.Herdr./example/bin/herdr'
Configured.Herdr./example/bin/herdr
capsule-meta 'Configure.Latest.{ Astra gpt-6.4-astra }'
Configured.Latest.{ Astra gpt-6.4-astra }
```

### Matrix

```ethos
Matrix
[ signal:[ Herdr Latest ] ]
[ Configuration.{ Herdr ⟦Latest⟧ } ]
[]
[]
[]
```

### The Configuration, whole

```mermaid
flowchart TB
    f["the configuration signal file: Herdr, and one Latest for each Model"] -- "read at the start" --> c["Configuration"]
    n["no file, or a Model without its Latest"] --> x["the Nexus does not start"]
    s["Configure.Latest, on meta"] -- "replaces the Latest of its Model" --> c
    c --> a["every Start finds its model's id"]
```

### Herdr holds every pane

```mermaid
flowchart LR
    s["Start"] -- "the label, reported to herdr; the model, in the name herdr knows the harness by" --> h["herdr"]
    h -- "at each List, read back as types" --> k["Known: the pane, its harness, its label, its model"]
    o["a harness started outside the Capsule"] -- "listed with its harness alone" --> k
    r["a Capsule Nexus started anew"] -- "lists the same" --> k
    k -- "counted by matching" --> q["how many panes run Codex, and on which models"]
```

### Emission

```ethos
Emission
[ signal:[ Herdr Session Pane Label Directory Harness Model ModelId Key Known ]
  :message:signal:[ Message ]
  :harness:[ Launch ] ]
[ WorkspaceCreate.{ Herdr Session Directory Label }
  PaneReport.{ Herdr Pane Label }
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
```

### What a harness exposes

```mermaid
flowchart LR
    f["what a harness exposes: its quota, its reset"] -- "becomes a function of" --> n["its Harness Nexus"]
    n -- "exposed through" --> k["a special kind of Signal in the Capsule Nexus"]
```
