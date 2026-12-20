---
type: notion
name: claude-harness-nexus
version: 0.5.0
status: integrated
dependencies: [notion:harness-nexus:1.3, notion:nexus:1, notion:translator:0, notion:capsule-nexus:1.6, notion:loom:0]
description: The Claude Harness Nexus, changed from 0.4.0 in one place. A Follow carries its own time, set on meta, and one whose time passes with no growth ends Quiet, so no Follow waits for good on a session that is down. Pane, Session, Model, Directory and Milliseconds are declared by the Capsule's contract, and Launch by the harness library.
---

### By hand

```sh
claude-harness 'Start.{
  { Harness Spiritual.Design }
  Fable.ExtraHigh
  /home/li/primary }'
Started.0b9f3c1e-5a7d-4e2b-9c41-7d2a6f8e1b30
claude-harness 'Adopt.{
  5c81d2f7-3a06-4e9b-b1d4-08f7a2c6e935
  { Capsule Spiritual.Design }
  Opus.High
  /home/li/primary
  Some.{ main 7 } }'
Adopted
claude-harness List
Listed.[
  { 0b9f3c1e-5a7d-4e2b-9c41-7d2a6f8e1b30
    { Harness Spiritual.Design }
    Fable.ExtraHigh
    Dry
    0
    Some.{ main 3 } }
  { 5c81d2f7-3a06-4e9b-b1d4-08f7a2c6e935
    { Capsule Spiritual.Design }
    Opus.High
    Flowing.Rested
    84210
    Some.{ main 7 } } ]
claude-harness 'HarnessReset.5c81d2f7-3a06-4e9b-b1d4-08f7a2c6e935'
Reset
claude-harness 'Stop.0b9f3c1e-5a7d-4e2b-9c41-7d2a6f8e1b30'
Stopped
claude-harness 'Resume.0b9f3c1e-5a7d-4e2b-9c41-7d2a6f8e1b30'
Resumed
```

### Signal

```ethos
Signal
[ :nexus:[ Unobserved ]
  :harness:[ SessionId State Tokens Failure ]
  :loom:[ ThreadName ]
  :capsule:signal:[ Pane Model Directory ] ]
[ Start.{ ThreadName Model Directory }
  Adopt.{ SessionId ThreadName Model Directory Option< Pane > }
  Stop.SessionId
  Resume.SessionId
  HarnessReset.SessionId
  End.SessionId
  List
  Subscribe ]
[ Started.SessionId
  Adopted
  Stopped
  Resumed
  Reset
  Ended
  Listed.⟦ Observed ⟧
  Subscribed.⟦ Observed ⟧
  Changed.Observed
  Failed.{ SessionId Failure }
  Unknown
  Unlaunchable
  Refused.Integer
  Unobserved ]
[ Observed.{ SessionId ThreadName Model State Tokens Option< Pane > } ]
```

### Where a session is, in the Capsule

```mermaid
flowchart LR
    k["a session kept"] -- "its pane, in Listed and in Changed" --> m["whoever sends to it: the Capsule's Prompt and Press, to that pane"]
    k -- "no pane" --> d["its harness is down: Resume first"]
```

### Meta signal

```ethos
Signal
[ :harness:[ Transcripts ]
  :capsule:signal:[ Session Milliseconds ] ]
[ Configure.Set ]
[ Configured.Set
  Unconfigured ]
[ Set.[ Transcripts Session FollowTime.Milliseconds ] ]
```

```sh
claude-harness-meta 'Configure.Transcripts./example/claude/projects'
Configured.Transcripts./example/claude/projects
claude-harness-meta 'Configure.Session.main'
Configured.Session.main
claude-harness-meta 'Configure.FollowTime.60000'
Configured.FollowTime.60000
```

### What is set, and what is not

```mermaid
flowchart LR
    t["Configure.Transcripts"] -- "read into Follow" --> f["where Claude keeps each session's transcript"]
    s["Configure.Session"] -- "read into the Capsule's Start" --> h["the Herdr session a pane started from now is in"]
    c["Configure"] -- "the file cannot be written" --> u["Unconfigured: nothing changed"]
    p["the place the Nexus runs in"] -- "its Capsule is the one of that place, and is not set apart" --> k["the Capsule it calls"]
```

### A Follow, and its time

```mermaid
flowchart LR
    c["Configure.FollowTime"] -- "read into each Follow" --> f["Follow, its time inside it"]
    f -- "the transcript grows" --> a["Followed, at once: its events, the new offset"]
    f -- "the time passes with no growth" --> q["Quiet: nothing changes, and no offset is kept"]
    a -- "its harness is up" --> f
    q -- "its harness is up" --> f
    q -- "its harness is down, or the session is kept no more" --> e["no Follow is emitted: none waits longer than its time"]
```

### Matrix

```ethos
Matrix
[ signal:[ Observed ]
  :harness:[ SessionId Transcripts Offset WorkId ]
  :capsule:signal:[ Session Directory Milliseconds ] ]
[ Configuration.{ Transcripts Session Milliseconds }
  Sessions.⟦ Kept ⟧
  Kept.{ Observed Directory Offset ⟦ WorkId ⟧ }
  Resets.⟦ SessionId ⟧ ]
[]
[]
[]
```

### Emission

```ethos
Emission
[ :harness:[ SessionId Transcripts Offset Event ]
  :capsule:signal:[ Milliseconds ] ]
[ Mint
  Follow.{ Transcripts SessionId Offset Milliseconds } ]
[ Minting.[
    Minted.SessionId
    Unminted.Integer ]
  Following.[
    Followed.{ ⟦ Event ⟧ Offset }
    Quiet
    Unfollowed.Integer ] ]
[]
```

### What Claude's transcript tells

| In the transcript | Event |
|---|---|
| a prompt is submitted | `PromptSubmitted` |
| a turn's tokens | `ContextSize` |
| a turn ends | `TurnEnded` |
| a turn is interrupted | `Interrupted` |
| work is begun in the background; that work ends | `WorkStarted`; `WorkEnded`. The rows are not read yet, and are to be found |
| a turn fails | `Failed`. The row is to be found |
| a permission is asked | none: no row tells it, so the session reads Working, and no hook is brought back for it |

### What the Capsule's Start is given

```mermaid
flowchart LR
    s["Start: a session id, minted by the translator"] -- "Some, Launch, Begin" --> c["the Capsule's Start, its harness Claude"]
    r["Resume and HarnessReset: the session's own id"] -- "Some, Launch, Resume" --> c
    k["the session's name, its model with its effort, its directory, as kept"] --> c
    c -- "the Capsule's translator" --> p["Claude's own command line, in the pane"]
    c -- "the model has no Latest in the Capsule" --> u["Unlaunchable, passed on"]
```

### Each input, its calls

| Input | To the Capsule | Emissions | In the Matrix | Output |
|---|---|---|---|---|
| `Start` | `Start`, in the `Session` configured, with `Begin` | `Mint` before it, `Follow` after | the session joins `Sessions`: Dry, with its pane | `Started` |
| `Adopt` | | `Follow`, from offset 0 | the session joins `Sessions`, with the pane given | `Adopted` |
| `Stop` | `Close` | | its pane becomes `None` | `Stopped` |
| `Resume` | `Start`, in the `Session` configured, with `Resume` | `Follow` | its new pane is kept | `Resumed` |
| `HarnessReset` | at its next Rested: `Close`, then `Start` with `Resume` | `Follow` | it is in `Resets` until then; its new pane is kept, or `None` where that `Start` fails, which `Changed` tells | `Reset`, when it is done or kept |
| `End` | `Close`, where it has a pane | | the session leaves `Sessions` | `Ended` |
| `List` | `List` | | a session whose pane the Capsule no longer lists: its pane becomes `None` | `Listed` |
| `Subscribe` | | | | `Subscribed`, then `Changed` and `Failed` |
