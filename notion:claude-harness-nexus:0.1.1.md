---
type: notion
name: claude-harness-nexus
version: 0.1.1
status: integrated
topic: harness
dependencies: [notion:harness-nexus:1.1, vision:nexus:1, notion:translator:0, notion:capsule-nexus:1.1]
description: Pane, Session, Label, Model and Directory are declared by the Capsule's contract, and Launch by the harness library.
---

### By hand

```sh
claude-harness 'Start.{ «{ Design Harness }» Fable /home/li/primary }'
Started.0b9f3c1e-5a7d-4e2b-9c41-7d2a6f8e1b30
claude-harness 'Adopt.{ 5c81d2f7-3a06-4e9b-b1d4-08f7a2c6e935 «{ Direction Design }» Fable /home/li/primary Some.{ main 7 } }'
Adopted
claude-harness List
Listed.[
  { 0b9f3c1e-5a7d-4e2b-9c41-7d2a6f8e1b30 «{ Design Harness }» Fable Dry 0 Some.{ main 3 } }
  { 5c81d2f7-3a06-4e9b-b1d4-08f7a2c6e935 «{ Direction Design }» Fable Flowing.Working 212400 Some.{ main 7 } }
  { 7e2a40c6-1d58-4b93-a6f0-92c3e5d7b114 «{ Design Capsule }» Opus Flowing.Rested 84210 None } ]
claude-harness 'Resume.7e2a40c6-1d58-4b93-a6f0-92c3e5d7b114'
Resumed
claude-harness 'Stop.0b9f3c1e-5a7d-4e2b-9c41-7d2a6f8e1b30'
Stopped
```

### Signal

```ethos
Signal
[ :nexus:[ Unobserved ]
  :harness:[ SessionId State Tokens Failure ]
  :capsule:signal:[ Pane Label Model Directory ] ]
[ Start.{ Label Model Directory }
  Adopt.{ SessionId Label Model Directory Option< Pane > }
  Stop.SessionId
  Resume.SessionId
  End.SessionId
  List
  Subscribe ]
[ Started.SessionId
  Adopted
  Stopped
  Resumed
  Ended
  Listed.⟦ Observed ⟧
  Subscribed.⟦ Observed ⟧
  Changed.Observed
  Failed.{ SessionId Failure }
  Unknown
  Refused.Integer
  Unobserved ]
[ Observed.{ SessionId Label Model State Tokens Option< Pane > } ]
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
  :capsule:signal:[ Session ] ]
[ Configure.Set ]
[ Configured.Set ]
[ Set.[ Transcripts Session ] ]
```

```sh
claude-harness-meta 'Configure.Transcripts./example/claude/projects'
Configured.Transcripts./example/claude/projects
claude-harness-meta 'Configure.Session.main'
Configured.Session.main
```

### What is set

```mermaid
flowchart LR
    t["Configure.Transcripts"] -- "read into Follow" --> f["where Claude keeps each session's transcript"]
    s["Configure.Session"] -- "read into the Capsule's Start" --> h["the Herdr session a pane started from now is in"]
```

### Matrix

```ethos
Matrix
[ signal:[ Observed ]
  :harness:[ Transcripts Offset WorkId ]
  :capsule:signal:[ Session Directory ] ]
[ Configuration.{ Transcripts Session }
  Sessions.⟦ Kept ⟧
  Kept.{ Observed Directory Offset ⟦ WorkId ⟧ } ]
[]
[]
[]
```

### Emission

```ethos
Emission
[ :harness:[ SessionId Transcripts Offset Event ] ]
[ Mint
  Follow.{ Transcripts SessionId Offset } ]
[ Minting.[
    Minted.SessionId
    Unminted.Integer ]
  Following.[
    Followed.{ ⟦ Event ⟧ Offset }
    Unfollowed.Integer ] ]
[]
```

### The session Claude begins or resumes

```mermaid
flowchart LR
    s["Start: a session id, minted by the translator"] -- "Some, Launch, Begin" --> c["the Capsule's Start, its harness Claude"]
    r["Resume: the session's own id"] -- "Some, Launch, Resume" --> c
    c -- "the Capsule's translator" --> p["Claude's own command line, in the pane"]
```

### Each input, its calls

| Input | To the Capsule | Emissions | In the Matrix | Output |
|---|---|---|---|---|
| `Start` | `Start`, in the `Session` configured, with `Begin` | `Mint` before it, `Follow` after | the session joins `Sessions`: Dry, with its pane | `Started` |
| `Adopt` | | `Follow`, from offset 0 | the session joins `Sessions`, with the pane given | `Adopted` |
| `Stop` | `Close` | | its pane becomes `None` | `Stopped` |
| `Resume` | `Start`, in the `Session` configured, with `Resume` | `Follow` | its new pane is kept | `Resumed` |
| `End` | `Close`, where it has a pane | | the session leaves `Sessions` | `Ended` |
| `List` | `List` | | a session whose pane the Capsule no longer lists: its pane becomes `None` | `Listed` |
| `Subscribe` | | | | `Subscribed`, then `Changed` and `Failed` |
