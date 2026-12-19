---
type: notion
name: harness-nexus
version: 1.7.0
status: proposed
dependencies: [notion:nexus:1.7, notion:translator:0, notion:capsule-nexus:1.7]
description: Changed from 1.6.0 on the design questions freed as dio4. No type changes.
---

### Around them

```mermaid
flowchart TB
    l["the Loom"] -- "Signal" --> a["the Claude Nexus"]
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

### The start, and the translator

```mermaid
flowchart LR
    t["the translator, started before the Nexus or after it"] -- "Listening" --> n["the Nexus"]
    n -- "Acknowledged, then what its start emits: each socket asked, each Follow" --> t
    n -. "no emission before Listening, and none sent again after Unsubmitted" .-> t
```

### HarnessReset, Stop and Resume

```mermaid
flowchart LR
    h["HarnessReset"] -- "the session is Rested or Dry" --> a["at once: its harness down, then up on the same session, its tools loaded anew"]
    h -- "it is neither" --> q["kept, for the session's next Rested"]
    h -- "its harness is down" --> n["nothing is done"]
    a -- "brought up" --> o["Reset"]
    q --> o
    n --> o
    a -- "the harness cannot be taken down: the Close, or the unload, is refused" --> ru["Refused, with the code it gave: it stays up as it was, and no Changed tells it"]
    a -- "the harness cannot be brought up" --> rf["Refused, with the code it gave: it stays down, told by Changed as well"]
    q -- "and then the harness cannot be brought up" --> x["it stays down: told by Changed"]
    i["a session left idle"] -- "Stop; Resume when a message is for it" --> b["no harness in memory for it"]
    p["the panes, or the Codex server, lost"] -- "Resume, each session kept" --> c["every thread back on its own session"]
```

### A reset, and what crosses it

```mermaid
flowchart LR
    r["a reset, begun: its harness down, then up"] -- "a Stop or an End crosses it" --> k["the Stop or the End holds: once both are done the session is Down, or kept no more"]
    r -- "a Send of the Nexus's own crosses it, as Codex's" --> s["sent to the harness brought up: no turn is begun on the one going down"]
    t["a turn the Nexus itself began, by its own Send"] -- "the session is Working from Sent, before the transcript tells it" --> w["a reset kept waits for the Rested after that turn"]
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
    w & g & b -- "its harness goes down: nothing is in flight any more" --> r
    d -- "End" --> e["Ended"]
    f -- "End" --> e
```

### What Claude's transcript tells

| Row | Event |
|---|---|
| a prompt is submitted | `PromptSubmitted` |
| a turn's tokens | `ContextSize` |
| a turn ends | `TurnEnded` |
| a turn is interrupted | `Interrupted` |
| `assistant`, `isApiErrorMessage` true, `message.stop_reason` other than `tool_use` | `Failed`: the turn's end, with no `TurnEnded` after it. Its Failure is `message.content[0].text`; or `message.content`, where that is a string; or empty, where neither is there |
| `user`, its `toolUseResult` an object with `backgroundTaskId` | `WorkStarted`, that id |
| `user`, its `toolUseResult` an object whose `status` is `async_launched` | `WorkStarted`, its `agentId` |
| `user`, its `toolUseResult` an object of `taskId`, `persistent` and `timeoutMs` alone | `WorkStarted`, its `taskId` |
| `queue-operation`, `operation` `enqueue`, its `content` opening `<task-notification>` and holding a `<status>` | `WorkEnded`, each `<task-id>` in it |
| a permission is asked | none: no row tells it, so the session reads Working |

### What Codex's rollout tells

| Row, by `payload.type` | Event |
|---|---|
| `task_started` | `PromptSubmitted` |
| `token_count`, with `payload.info.last_token_usage.input_tokens` | `ContextSize` |
| `task_complete`, no `payload.error` | `TurnEnded` |
| `task_complete`, with `payload.error` | `Failed`: the turn's end. Its Failure is `payload.error.message`; or empty, where there is none |
| `turn_aborted` | `Interrupted` |

### Work ended

```mermaid
flowchart LR
    e["WorkEnded, an id"] -- "work this session has in flight" --> o["it is in flight no more"]
    e -- "any other id" --> d["dropped: no id is told apart by how it is written"]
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
    n -- "a Followed is taken whole" --> j["a reset kept is due where the state after its last event is Rested"]
    n -- "a Followed is taken whole" --> c["a subscriber is told one Changed, the session as it is after its last event, and each Failed in it"]
    n -- "after Followed or Quiet, while its harness is up" --> f["Follow, again"]
    a["Adopt"] -- "Follow, from the transcript's start: its state is read again" --> t
```

### A time, above zero

```mermaid
flowchart LR
    c["Configure.FollowTime, or Codex's Configure.Server, its time above zero"] --> k["Configured"]
    z["either, its time zero or less"] --> u["Unconfigured: what was kept stays"]
    f["a first configuration with either time zero or less"] --> x["the Nexus does not start"]
    m["a Matrix file that holds either time zero or less"] -- "no time is put in its place" --> x
```

### What the Follow time bounds

```mermaid
flowchart LR
    g["growth"] -- "answered at once, whatever the time" --> s["nothing is seen later for a longer time"]
    t["the Follow time"] -- "bounds only" --> l["how long a Follow outlasts a session let go: stopped, reset or ended"]
    t -- "so it is set long" --> q["a quiet session: one wake each time it passes"]
    q -- "its transcript, once found" --> w["is not searched for again"]
```

### A Follow that ends on its own

```mermaid
flowchart LR
    f["a Follow ends Unfollowed or Unobserved"] --> e["its session is followed no more, its harness still up"]
    e -- "the next List, Resume, HarnessReset or Configure.Transcripts, and nothing sooner" --> a["Follow, again"]
```

### The Matrix file, written

```mermaid
flowchart LR
    c["what cannot be read again: a session kept or kept no more, its harness up or down, a reset kept or done, a Configure"] -- "the Matrix, whole as it then is" --> f["the Matrix file"]
    r["a row: the session's state, its tokens, its work in flight, its offset"] -- "moves the Matrix in memory alone" --> m["no file is written"]
    f -- "at the start: each session's rows after the offset written are read again" --> s["the same state"]
    s -- "a subscriber told them again" --> n["is given each session's newest: nothing is written to spare it"]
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

### A List, where one does not answer

```mermaid
flowchart LR
    l["List"] -- "asks each Codex socket, each Herdr session" --> a["each answers for its own sessions alone"]
    a -- "a Codex socket not reached: the connect fails, or does not complete in its time; the connection that held its threads is gone" --> d["its sessions are Down, until a List reaches it"]
    a -- "one reached, that refuses or gives no answer in time, to its handshake or to the list" --> k["its sessions are told as they were"]
    a -- "every other" --> r["its sessions are read anew"]
    d & k & r --> o["Listed: every session kept"]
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
