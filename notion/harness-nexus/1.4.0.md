---
type: notion
name: harness-nexus
version: 1.4.0
status: integrated
dependencies: [notion:nexus:1.6, notion:translator:0, notion:capsule-nexus:1.6]
description: The Harness Nexuses, changed from 1.3.0 in three places, on what tranche 2 left. The transcript followed shows the Follow time and Quiet. A FollowTime of zero or less is not kept, in either Nexus. The subscriber's mailbox is the nexus library's, of vision nexus 1.6.0, and no Harness Nexus writes one. The four Ethos files of each are in vision claude-harness-nexus and vision codex-harness-nexus.
---

### Around them

```mermaid
flowchart TB
    l["the Loom"] -- "Signal" --> a["the Claude Harness Nexus"]
    l -- "Signal" --> x["the Codex Harness Nexus"]
    m["the Message Nexus"] -- "a message to a Claude thread" --> c["the Capsule Nexus"]
    m -- "a message to a Codex thread" --> x
    a -- "Signal: a pane started, a pane closed" --> c
    c -- "its translator" --> h["herdr"]
    a -- "its translator" --> t["Claude's transcripts"]
    x -- "its translator" --> k["Codex's own socket"]
    x -- "its translator" --> r["Codex's transcripts"]
```

### What a harness exposes

```mermaid
flowchart LR
    e["what a harness exposes"] -- "each, typed" --> i["an input of its Harness Nexus"]
    i -- "Claude: its command line, in a pane" --> c["through the Capsule"]
    i -- "Codex: its socket" --> d["directly"]
    e -- "its transcript" --> s["the state of each session"]
```

### A session, and its harness

```mermaid
stateDiagram-v2
    direction LR
    state "kept, its harness up" as Up
    state "kept, its harness down" as Down
    [*] --> Up: Start, or Adopt
    Up --> Down: Stop
    Down --> Up: Resume, on the same session
    Up --> Up: HarnessReset, on the same session
    Up --> [*]: End
    Down --> [*]: End
```

### Each input, in each harness

| Input | Does | In Claude | In Codex |
|---|---|---|---|
| `Start` | begins a session, its harness up | a pane, started by the Capsule | on the server configured now |
| `Adopt` | keeps a session begun elsewhere | given its id and its pane | given its id |
| `Stop` | takes its harness down; the session is kept | its pane is closed | it is unloaded from its server |
| `Resume` | brings a harness up on the same session | in a new pane | on its server again |
| `HarnessReset` | at the session's next Rested, takes its harness down and brings it up on the same session | its pane is closed, and a new one started | it is unloaded, then loaded again |
| `End` | ends the session; it is kept no more | its pane is closed | it is archived |
| `List` | tells every session kept: its state, its tokens, whether its harness is up | | |
| `Subscribe` | tells the same, then every change | | |
| `Send`, `Interrupt` | put a message into a session | the Capsule's `Prompt` and `Press` | inputs of its own |
| `Meter`, `Redeem` | tell the subscription's quota, use one of its resets | | inputs of its own |

### HarnessReset, Stop and Resume

```mermaid
flowchart LR
    h["HarnessReset"] -- "the session is Rested or Dry" --> a["at once: its harness down, then up on the same session, its tools loaded anew"]
    h -- "it is neither" --> q["kept, for the session's next Rested"]
    h -- "its harness is down" --> n["nothing is done"]
    a --> o["Reset"]
    q --> o
    n --> o
    q -- "and then the harness cannot be brought up" --> x["it stays down: told by Changed"]
    i["a session left idle"] -- "Stop; Resume when a message is for it" --> b["no harness in memory for it"]
    p["the panes, or the Codex server, lost"] -- "Resume, each session kept" --> c["every thread back on its own session"]
```

### The harness library

```ethos
Types
[ SessionId.String
  Launch.[ Begin.SessionId Resume.SessionId ]
  Transcripts.String
  Offset.Integer
  Tokens.Integer
  WorkId.String
  Failure.String
  Flow.[ Working Rested Waiting Blocked ]
  State.[ Dry Flowing.Flow Ended ]
  Event.[
    PromptSubmitted
    ToolUsed
    PermissionAsked
    WorkStarted.WorkId
    WorkEnded.WorkId
    TurnEnded
    Interrupted
    Failed.Failure
    ContextSize.Tokens ] ]
```

### Launch, into a pane

```mermaid
flowchart LR
    b["Begin: a session id"] -- "the harness begins that session" --> s["the Capsule's Start"]
    r["Resume: a session id"] -- "the harness resumes that session" --> s
```

### The state, from the events

```mermaid
flowchart TB
    s["Start"] --> d["Dry: nothing submitted"]
    d -- "PromptSubmitted" --> w
    subgraph f["Flowing"]
        w["Working"]
        r["Rested"]
        g["Waiting"]
        b["Blocked"]
    end
    r -- "PromptSubmitted" --> w
    w & b -- "TurnEnded, Interrupted or Failed, nothing in flight" --> r
    w & b -- "TurnEnded, Interrupted or Failed, work in flight" --> g
    g -- "PromptSubmitted: the harness woke itself" --> w
    g -- "WorkEnded, the last of it" --> r
    g -- "Interrupted: no turn runs, and its work is still in flight" --> g
    w -- "PermissionAsked" --> b
    b -- "ToolUsed: the permission was given" --> w
    w & g & b -- "its harness goes down" --> r
    d -- "End" --> e["Ended"]
    f -- "End" --> e
```

### The transcript, followed

```mermaid
flowchart TB
    n["the Nexus"] -- "Follow: the transcripts, the session, the offset read so far, its time" --> t["its translator"]
    t -- "the session's transcript grows longer than the offset" --> r["reads to the last whole line"]
    t -- "the time passes with no growth" --> q["Quiet: nothing changes, and no offset is kept"]
    r -- "each row, read as a type of the translator's own, then dropped" --> e["its events, signal"]
    e -- "Followed: the events, the new offset" --> n
    q --> n
    n -- "each event moves the session's state and tokens; the offset is kept" --> m["the Matrix"]
    n -- "after Followed or Quiet, while its harness is up" --> f["Follow, again"]
    a["Adopt"] -- "Follow, from the transcript's start: its state is read again" --> t
```

### The Follow time, above zero

```mermaid
flowchart LR
    c["Configure.FollowTime, above zero"] --> k["Configured: read into each Follow from now"]
    z["Configure.FollowTime, zero or less"] --> u["Unconfigured: the time kept stays"]
    f["a first configuration whose FollowTime is zero or less"] --> x["the Nexus does not start"]
```

### What a subscriber is told

```mermaid
flowchart LR
    s["Subscribe, once on a connection"] --> a["Subscribed, once: every session kept, as it is now"]
    a --> c["Changed: a session, when its state, its tokens or its harness changes"]
    a --> f["Failed: a session, and the error its harness exposed"]
    c -- "through the subscriber's mailbox, the nexus library's" --> n["each session's newest alone: nothing queues, and no number bounds it"]
    l["the mailbox"] -- "written once, in the nexus library" --> o["used by both Harness Nexuses, written in neither"]
    f -- "from whoever subscribed" --> w["the thread configured to hear of it"]
```

### One writer of a Matrix file

```mermaid
flowchart LR
    n["the Nexus"] -- "alone writes" --> f["its Matrix file"]
    t["the configuration tool"] -- "writes one only where there is none: the first configuration" --> f
    c["Configure, on meta"] -- "every change after" --> n
```

### How an input ends

```mermaid
flowchart LR
    i["an input"] -- "done" --> a["its own output"]
    i -- "names a session not kept here" --> u["Unknown"]
    i -- "the harness, or the Capsule, refused it" --> r["Refused, with the code it gave"]
    i -- "no outcome came" --> o["Unobserved"]
```
