---
type: notion
name: codex-harness-nexus
version: 1.0.0
status: integrated
topic: harness
dependencies: [notion:harness-nexus:1, vision:nexus:1, notion:translator:0, notion:capsule-nexus:1]
description: The Codex Harness Nexus, drawn again whole in place of 0.1.0, which read Codex through its hook. Codex's method names are as our tools and logs use them, not checked against Codex's own protocol. Message is declared by another module's contract; Label, Model, ModelId, Latest and Directory by the Capsule's.
---

### By hand

```sh
codex-harness 'Start.{ «{ Code Capsule }» Astra /home/li/primary }'
Started.019b2f6e-8c41-7d2a-9e55-3f0a6c1d4b72
codex-harness 'Send.{ 019b2f6e-8c41-7d2a-9e55-3f0a6c1d4b72 Notice.«The fix is landed.» }'
Sent
codex-harness List
Listed.[
  { 019b2f6e-8c41-7d2a-9e55-3f0a6c1d4b72 «{ Code Capsule }» Astra Flowing.Working 48210 Up }
  { 019a77d0-2e19-7c3b-8f04-51b9d6e2a3c8 «{ Code Loom }» Sol Flowing.Rested 131540 Down } ]
codex-harness 'Stop.019b2f6e-8c41-7d2a-9e55-3f0a6c1d4b72'
Stopped
codex-harness 'Resume.019b2f6e-8c41-7d2a-9e55-3f0a6c1d4b72'
Resumed
codex-harness Meter
Metered.{ [ { 300 42 1797638400 } { 10080 81 1798156800 } ] 2 }
codex-harness Redeem
Redeemed
```

### Signal

```ethos
Signal
[ :nexus:[ Unobserved ]
  :harness:[ SessionId State Tokens Failure ]
  :capsule:signal:[ Label Model Directory ]
  :message:signal:[ Message ] ]
[ Start.{ Label Model Directory }
  Adopt.{ SessionId Label Model Directory }
  Stop.SessionId
  Resume.SessionId
  End.SessionId
  List
  Subscribe
  Send.{ SessionId Message }
  Interrupt.SessionId
  Meter
  Redeem ]
[ Started.SessionId
  Adopted
  Stopped
  Resumed
  Ended
  Listed.⟦ Observed ⟧
  Subscribed.⟦ Observed ⟧
  Sent
  Interrupted
  Metered.Quota
  Redeemed
  Changed.Observed
  Failed.{ SessionId Failure }
  Unknown
  Down
  Refused.Integer
  Unobserved ]
[ Server.String
  Presence.[ Up Down ]
  Observed.{ SessionId Label Model State Tokens Presence }
  Minutes.Integer
  Percent.Integer
  ResetsAt.Integer
  Resets.Integer
  Window.{ Minutes Percent ResetsAt }
  Quota.{ ⟦ Window ⟧ Resets } ]
```

### The quota

```mermaid
flowchart LR
    q["Quota"] -- "each" --> w["Window: its length in minutes, the percent used, when it resets"]
    q --> r["Resets: how many are left to redeem"]
```

### Meta signal

```ethos
Signal
[ signal:[ Server ]
  :harness:[ Transcripts ]
  :capsule:signal:[ Latest ] ]
[ Configure.Set ]
[ Configured.Set ]
[ Set.[ Server Transcripts Latest ] ]
```

```sh
codex-harness-meta 'Configure.Server./example/run/codex.sock'
Configured.Server./example/run/codex.sock
codex-harness-meta 'Configure.Transcripts./example/codex/sessions'
Configured.Transcripts./example/codex/sessions
codex-harness-meta 'Configure.Latest.{ Astra gpt-6.4-astra }'
Configured.Latest.{ Astra gpt-6.4-astra }
```

### The server, and the model's id

```mermaid
flowchart LR
    s["Configure.Server"] -- "a session started from now" --> n["starts on it"]
    k["a session already kept"] -- "stays on" --> o["the server it was started on, kept with it"]
    v["Astra, the variant"] -- "matched on, in Start and in a listing" --> g["the Signal"]
    l["Configure.Latest: Astra, its id"] -- "read into ThreadStart" --> i["the model a session starts on"]
```

### Matrix

```ethos
Matrix
[ signal:[ Server Observed ]
  :harness:[ Transcripts Offset WorkId ]
  :capsule:signal:[ Latest Directory ] ]
[ Configuration.{ Server Transcripts ⟦ Latest ⟧ }
  Sessions.⟦ Kept ⟧
  Kept.{ Observed Server Directory Offset ⟦ WorkId ⟧ } ]
[]
[]
[]
```

### Emission

```ethos
Emission
[ signal:[ Server Quota ]
  :harness:[ SessionId Transcripts Offset Event ]
  :capsule:signal:[ Directory ModelId ]
  :message:signal:[ Message ] ]
[ ThreadStart.{ Server Directory ModelId }
  ThreadUnload.{ Server SessionId }
  ThreadResume.{ Server SessionId }
  ThreadArchive.{ Server SessionId }
  LoadedList.Server
  TurnStart.{ Server SessionId Message }
  TurnInterrupt.{ Server SessionId }
  RateLimitsRead.Server
  ResetConsume.Server
  Follow.{ Transcripts SessionId Offset } ]
[ Starting.[
    Started.SessionId
    Unstarted.Integer ]
  Stopping.[
    Stopped
    Unstopped.Integer ]
  Resuming.[
    Resumed
    Unresumed.Integer ]
  Ending.[
    Ended
    Unended.Integer ]
  Listing.[
    Loaded.⟦ SessionId ⟧
    Unlisted.Integer ]
  Sending.[
    Sent
    Unsent.Integer ]
  Interrupting.[
    Interrupted
    Uninterrupted.Integer ]
  Metering.[
    Metered.Quota
    Unmetered.Integer ]
  Redeeming.[
    Redeemed
    Unredeemed.Integer ]
  Following.[
    Followed.{ ⟦ Event ⟧ Offset }
    Unfollowed.Integer ] ]
[]
```

### Each input, its emissions

| Input | Emissions, in order | Codex's method | In the Matrix | Output |
|---|---|---|---|---|
| `Start` | `ThreadStart`, then `Follow` | `thread/start` | the session joins `Sessions`: Dry, Up, on the `Server` configured now | `Started` |
| `Adopt` | `Follow`, from offset 0 | | the session joins `Sessions`: Down, on the `Server` configured now | `Adopted` |
| `Stop` | `ThreadUnload` | none seen yet | it is Down | `Stopped` |
| `Resume` | `ThreadResume`, then `Follow` | `thread/resume` | it is Up | `Resumed` |
| `End` | `ThreadArchive` | `thread/archive` | the session leaves `Sessions` | `Ended` |
| `List` | `LoadedList`, to each `Server` a session is kept on | `thread/loaded/list` | each session is Up where Codex lists it loaded, Down where it does not | `Listed` |
| `Subscribe` | | | | `Subscribed`, then `Changed` and `Failed` |
| `Send` | `TurnStart` | `turn/start` | | `Sent`; `Down` where its harness is down |
| `Interrupt` | `TurnInterrupt` | `turn/interrupt` | | `Interrupted`; `Down` where its harness is down |
| `Meter` | `RateLimitsRead` | `account/rateLimits/read` | | `Metered` |
| `Redeem` | `ResetConsume` | `account/rateLimitResetCredit/consume` | | `Redeemed` |

### A message goes out as its datom

```mermaid
flowchart LR
    s["Send: a session, a Message"] -- "wrapped with the session's Server" --> e["TurnStart"]
    e -- "the translator writes the Message as its datom" --> t["the text of a turn, on Codex's socket"]
    t -- "what Codex answered, read" --> o["Sent, or Unsent with Codex's code"]
```

### The rollout's rows

| Row, by `payload.type` | Event |
|---|---|
| `task_started` | `PromptSubmitted` |
| `token_count`, with `payload.info.last_token_usage.input_tokens` | `ContextSize` |
| `task_complete` | `TurnEnded` |
| `turn_aborted` | `Interrupted` |
