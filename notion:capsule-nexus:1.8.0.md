---
type: notion
name: capsule-nexus
version: 1.8.0
status: proposed
dependencies: [notion:nexus:1, notion:translator:0]
description: The Capsule Nexus, changed from 1.7.0 on his word of 19 December. Start takes a command line call, a typed Command, for what runs in its pane, and the variables of its environment. So the Capsule's translator writes no harness's command line, and Launch, the Latests it kept and Unlaunchable leave it. Message and ThreadName are declared by other modules' contracts, and how an emission wraps a signal is translator's.
---

### Around it

```mermaid
flowchart TB
    y["the living, or a thread, by hand: the capsule command, one datom"] --> c["the Capsule Nexus"]
    l["the Loom"] -- "its Signal" --> a["the Claude Nexus"]
    a -- "Start: a pane, the command line that runs in it, and its environment" --> c
    m["the Message Nexus"] -- "a message to a Claude thread" --> c
    m -- "a message to a Codex thread" --> x["the Codex Harness Nexus"]
    x --> k["Codex's own socket"]
    c -- "its translator" --> h["herdr"]
    h --> p["the panes of a Herdr session"]
    e["every other part"] -. "never calls" .-> h
```

### By hand

```sh
capsule 'Start.{
  main
  { Capsule Spiritual.Design }
  Claude
  Fable.ExtraHigh
  /home/li/primary
  { /example/bin/claude [ --model claude-fable-5-2 --session-id 0b9f3c1e-5a7d-4e2b-9c41-7d2a6f8e1b30 ] }
  [ { FLOW_ID b4fcd8 } ] }'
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
  :loom:[ ThreadName ] ]
[ Start.{ Session ThreadName Harness Model Directory Command ⟦Variable⟧ }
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
[ Program.String
  Milliseconds.Integer
  Herdr.{ Program Milliseconds }
  Word.String
  Command.{ Program ⟦Word⟧ }
  VariableName.String
  VariableValue.String
  Variable.{ VariableName VariableValue }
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

### The command line a pane runs, and its environment

```mermaid
flowchart LR
    w["whoever starts a pane: the Claude Nexus, or a hand"] -- "Start: a Command, its program and its words in order" --> c["the Capsule Nexus: passes them on, reads none of their words"]
    w -- "Start: its variables, each a name and a value" --> c
    c -- "WorkspaceCreate, the variables inside it as they came" --> t["its translator"]
    c -- "AgentStart, the Command inside it as it came" --> t
    t -- "each variable, set where the pane is created" --> h["herdr"]
    t -- "the program, then each word, one argument each, unworked" --> h
    h --> r["the command line runs in the pane, in that environment"]
    s["the session a harness begins or resumes, its model's id, its switches"] -- "words of the Command and variables, written by whoever composed them" --> w
    c -- "knows" --> k["no flag and no variable of any harness"]
```

### What Start still says, typed

```mermaid
flowchart LR
    h["Harness, Model: variants, beside the Command"] -- "written into the name herdr knows the harness by" --> l["the listing: told again at each List"]
    c["the Command's words"] -. "never read for them" .-> l
```

### A model: the variant, its effort, its id

```mermaid
flowchart LR
    v["Astra, a variant: listed once, in Model"] -- "matched on, in Start and in a listing" --> s["the Signal"]
    e["its effort, in the range that model has: Astra.Medium"] -- "carried by the variant" --> s
    l["a Latest: the model, written at any one of its efforts, and its id, gpt-6.4-astra"] -- "set on the meta of a Harness Nexus, kept by the variant alone" --> c["that Nexus's Latests: one Latest for a model"]
    c -- "read where that Nexus has a harness started" --> t["the id the harness is given"]
    k["the Capsule Nexus"] -- "declares Model, Latest and Latests" --> d["keeps no Latest, finds no id"]
```

### By the variant alone, written once

```mermaid
flowchart LR
    f["on Latests, in the Capsule's contract, beside Model and Latest: the id of a model, by its variant; a Latest set, in place of that model's"] -- "written once" --> o["one fact"]
    x["a Harness Nexus, which brings Latests in: the Claude Nexus, the Codex Harness Nexus"] -- "calls" --> f
```

### Meta signal

```ethos
Signal
[ signal:[ Herdr ] ]
[ Configure.Set ]
[ Configured.Set
  Unconfigured ]
[ Set.[ Herdr ] ]
```

```sh
capsule-meta 'Configure.Herdr.{ /example/bin/herdr 60000 }'
Configured.Herdr.{ /example/bin/herdr 60000 }
```

### Matrix

```ethos
Matrix
[ signal:[ Herdr ] ]
[ Configuration.{ Herdr } ]
[]
[]
[]
```

### The Configuration, whole

```mermaid
flowchart TB
    f["the configuration signal file: Herdr"] -- "read at the start" --> c["Configuration"]
    n["no file"] --> x["the Nexus does not start"]
    s["Configure, on meta"] -- "replaces Herdr, in the file and then in the Configuration: Configured" --> c
    s -- "the file cannot be written" --> u["Unconfigured: nothing changed"]
```

### A word, or a value

```mermaid
flowchart LR
    w["a word of a program's own interface: a herdr verb, herdr's limit on a name"] -- "written once, in the translator's function for that call" --> t["changes only when that program changes"]
    g["a harness's flag, a harness's variable"] -- "written once, in the translator of that harness's own Nexus, never in the Capsule's" --> t
    e["a word more than one translator writes: an effort's word"] -- "written once, beside Model in the Capsule's contract, which each already brings in" --> t
    v["a value that changes while the interface stays: the herdr program, its time, a session, a command line, a variable"] -- "data: configured, or carried in the Signal" --> d["changes while the system runs"]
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
[ signal:[ Herdr Session Pane Directory Harness Model Command Variable Key Known ]
  :message:signal:[ Message ]
  :loom:[ ThreadName ] ]
[ WorkspaceCreate.{ Herdr Session Directory ThreadName ⟦Variable⟧ }
  PaneReport.{ Herdr Pane ThreadName }
  AgentStart.{ Herdr Pane Harness Model Command }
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
