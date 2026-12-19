---
type: notion
name: codex-harness-nexus
version: 1.2.0
status: integrated
dependencies: [notion:harness-nexus:1.2, notion:nexus:1, notion:translator:0, notion:capsule-nexus:1.5, notion:loom:0]
description: The Codex Harness Nexus, changed from 1.1.0 in one place, to follow the Capsule's Latest as capsule-nexus 1.5.0 declares it. A Latest is kept by its model's variant alone, and a session whose model has none is refused, Unlaunchable. Codex's method names are as our tools and logs use them, not checked against Codex's own protocol. Message is declared by another module's contract; Model, ModelId, Latest and Directory by the Capsule's.
---

### By hand

```sh
codex-harness 'Start.{
  { Capsule Somatic.Code }
  Astra.Medium
  /home/li/primary }'
Started.019b2f6e-8c41-7d2a-9e55-3f0a6c1d4b72
codex-harness 'Send.{ 019b2f6e-8c41-7d2a-9e55-3f0a6c1d4b72 Notice.«The fix is landed.» }'
Sent
codex-harness List
Listed.[
  { 019b2f6e-8c41-7d2a-9e55-3f0a6c1d4b72
    { Capsule Somatic.Code }
    Astra.Medium
    Flowing.Working
    48210
    Up }
  { 019a77d0-2e19-7c3b-8f04-51b9d6e2a3c8
    { Loom Somatic.Code }
    Sol.High
    Flowing.Rested
    131540
    Down } ]
codex-harness 'HarnessReset.019b2f6e-8c41-7d2a-9e55-3f0a6c1d4b72'
Reset
codex-harness 'Stop.019b2f6e-8c41-7d2a-9e55-3f0a6c1d4b72'
Stopped
codex-harness 'Resume.019b2f6e-8c41-7d2a-9e55-3f0a6c1d4b72'
Resumed
codex-harness Meter
Metered.{
  [ { 300 42 1797638400 }
    { 10080 81 1798156800 } ]
  2 }
codex-harness Redeem
Redeemed
```

### Signal

```ethos
Signal
[ :nexus:[ Unobserved ]
  :harness:[ SessionId State Tokens Failure ]
  :loom:[ ThreadName ]
  :capsule:signal:[ Model Directory ]
  :message:signal:[ Message ] ]
[ Start.{ ThreadName Model Directory }
  Adopt.{ SessionId ThreadName Model Directory }
  Stop.SessionId
  Resume.SessionId
  HarnessReset.SessionId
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
  Reset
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
  Unlaunchable
  Refused.Integer
  Unobserved ]
[ Server.String
  Presence.[ Up Down ]
  Observed.{ SessionId ThreadName Model State Tokens Presence }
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
codex-harness-meta 'Configure.Latest.{ Astra.Medium gpt-6.4-astra }'
Configured.Latest.{ Astra.Medium gpt-6.4-astra }
```

### The server, the model and its effort

```mermaid
flowchart LR
    s["Configure.Server"] -- "a session started from now" --> n["starts on it"]
    k["a session already kept"] -- "stays on" --> o["the server it was started on, kept with it"]
    v["Astra.Medium: the model, carrying its effort"] -- "kept with the session; read into ThreadStart and ThreadResume" --> i["the model and the effort a session runs on"]
    l["Configure.Latest: the model, written at any one of its efforts, and its id"] -- "kept by the variant alone, one for a model" --> c["the Latest of Astra"]
    c -- "its id, read into ThreadStart and ThreadResume" --> i
    x["Start, Resume or HarnessReset, of a model with no Latest"] --> u["Unlaunchable: no emission is made"]
```

### Matrix

```ethos
Matrix
[ signal:[ Server Observed ]
  :harness:[ SessionId Transcripts Offset WorkId ]
  :capsule:signal:[ Latest Directory ] ]
[ Configuration.{ Server Transcripts ⟦ Latest ⟧ }
  Sessions.⟦ Kept ⟧
  Kept.{ Observed Server Directory Offset ⟦ WorkId ⟧ }
  Resets.⟦ SessionId ⟧ ]
[]
[]
[]
```

### Emission

```ethos
Emission
[ signal:[ Server Quota ]
  :harness:[ SessionId Transcripts Offset Event ]
  :capsule:signal:[ Directory Model ModelId ]
  :message:signal:[ Message ] ]
[ ThreadStart.{ Server Directory Model ModelId }
  ThreadUnload.{ Server SessionId }
  ThreadResume.{ Server SessionId Model ModelId }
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
| `Stop` | `ThreadUnload` | `thread/unsubscribe` or `thread/park`, both in the codex 0.179.0 binary; which unloads is not checked | it is Down | `Stopped` |
| `Resume` | `ThreadResume`, then `Follow` | `thread/resume` | it is Up | `Resumed` |
| `HarnessReset` | at its next Rested: `ThreadUnload`, `ThreadResume`, then `Follow` | | it is in `Resets` until then | `Reset` |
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
