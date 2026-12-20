---
type: notion
name: codex-harness-nexus
version: 1.7.0
status: integrated
dependencies: [notion:harness-nexus:1.5, notion:nexus:1.6, notion:translator:0, notion:capsule-nexus:1.6, notion:loom:0]
description: The Codex Harness Nexus, changed from 1.6.0 on the design questions of the audit of the tranche 2 fixes. A socket that gives no answer in time leaves its sessions as they were; only one that cannot be reached puts them Down. A Follow that ends Unobserved reads Down, and Following gains no outcome for it. A session is Working from Sent. A reset done at once whose resume fails is Refused. No type, input or output changes, so no greeting moves. Message is declared by another module's contract; Model, ModelId, Latest, Latests, Directory and Milliseconds by the Capsule's.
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
  1 }
codex-harness Redeem
Redeemed
codex-harness Redeem
Unredeemable
```

### Signal

```ethos
Signal
[ :nexus:[ Unobserved ]
  :harness:[ SessionId State Tokens Failure ]
  :loom:[ ThreadName ]
  :capsule:signal:[ Model Directory Milliseconds ]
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
  Unredeemable
  Refused.Integer
  Unobserved ]
[ Socket.String
  Server.{ Socket Milliseconds }
  Presence.[ Up Down ]
  Observed.{ SessionId ThreadName Model State Tokens Presence }
  Minutes.Integer
  Percent.Integer
  ResetsAt.Integer
  Credits.Integer
  Window.{ Minutes Percent ResetsAt }
  Quota.{ ⟦ Window ⟧ Credits } ]
```

### The quota

```mermaid
flowchart LR
    q["Quota"] -- "each" --> w["Window: its length in minutes, the percent used, when it resets"]
    q --> r["Credits: how many resets are left to redeem"]
    d["Redeem"] -- "one is used" --> a["Redeemed"]
    d -- "there is none to redeem: Codex gives no code" --> n["Unredeemable"]
    d -- "Codex refuses it" --> x["Refused, with Codex's code"]
```

### Meta signal

```ethos
Signal
[ signal:[ Server ]
  :harness:[ Transcripts ]
  :capsule:signal:[ Latest Milliseconds ] ]
[ Configure.Set ]
[ Configured.Set
  Unconfigured ]
[ Set.[ Server Transcripts Latest FollowTime.Milliseconds ] ]
```

```sh
codex-harness-meta 'Configure.Server.{ /example/run/codex.sock 60000 }'
Configured.Server.{ /example/run/codex.sock 60000 }
codex-harness-meta 'Configure.Transcripts./example/codex/sessions'
Configured.Transcripts./example/codex/sessions
codex-harness-meta 'Configure.Latest.{ Astra.Medium gpt-6.4-astra }'
Configured.Latest.{ Astra.Medium gpt-6.4-astra }
codex-harness-meta 'Configure.FollowTime.600000'
Configured.FollowTime.600000
codex-harness-meta 'Configure.FollowTime.0'
Unconfigured
```

```mermaid
flowchart LR
    c["Configure"] -- "kept, in the file and then in the Configuration" --> k["Configured"]
    c -- "the file cannot be written" --> u["Unconfigured: nothing changed"]
    c -- "a FollowTime of zero or less" --> u
```

### The server, the model and its effort

```mermaid
flowchart LR
    s["Configure.Server: its socket, and how long a call to it may take"] -- "a session started from now" --> n["starts on that socket"]
    k["a session already kept"] -- "stays on" --> o["the socket it was started on, kept with it; the time is the one configured now"]
    v["Astra.Medium: the model, carrying its effort"] -- "kept with the session; read into ThreadStart and ThreadResume" --> i["the model and the effort a session runs on"]
    l["Configure.Latest: the model, written at any one of its efforts, and its id"] -- "set in place of that model's, by the Capsule's Latests" --> c["Latests"]
    c -- "a model's id, found by the Capsule's Latests and not written again here" --> i
    x["Start, Resume, or the HarnessReset of a harness that is up, of a model with no Latest"] --> u["Unlaunchable: no emission is made"]
    h["HarnessReset, its harness down"] --> r["Reset: nothing is done, and no Latest is looked up"]
```

### One lasting connection

```mermaid
flowchart LR
    t["the translator"] -- "one lasting connection to each socket" --> c["Codex"]
    c -- "a thread stays loaded while that connection holds it" --> u["ThreadUnload: the connection lets it go"]
    t -- "starts every session so that Codex asks nothing of it" --> c
    c -- "a request Codex still makes, an approval among them" --> d["declined at once: no turn waits on an answer no one gives"]
    t -- "a call that outlasts the Server's Milliseconds" --> o["Unobserved, Unanswered: the call may have been made"]
```

### A socket, asked which sessions are loaded

```mermaid
flowchart LR
    s["the Nexus starts, its Matrix read: before any input is answered"] --> q["LoadedList, to each socket a session is kept on"]
    i["List"] --> q
    q -- "Loaded" --> l["each session: Up where Codex lists it loaded, Down where it does not"]
    q -- "the socket cannot be reached: nothing is loaded there" --> d["its sessions are Down"]
    q -- "refused, or no answer in time" --> k["its sessions stay as they were"]
    l & k -- "each session Up, and not followed" --> f["Follow, from the offset kept"]
```

### A Follow, and its time

```mermaid
flowchart LR
    c["Configure.FollowTime"] -- "read into each Follow" --> f["Follow, its time inside it"]
    f -- "the rollout grows" --> a["Followed, at once: its events, the new offset"]
    f -- "the time passes with no growth" --> q["Quiet: nothing changes, and no offset is kept"]
    a -- "its harness is up" --> f
    q -- "its harness is up" --> f
    q -- "its harness is down, or the session is kept no more" --> e["no Follow is emitted: none waits longer than its time"]
    f -- "Unobserved: the connection that held its thread is gone, as it is where the translator itself is gone" --> d["the session is Down, until a List finds it loaded"]
    d -. "no outcome of its own in Following" .-> f
```

### The rollout, under any day

```mermaid
flowchart LR
    f["a Follow, its session's rollout not yet written"] -- "waits on" --> w["every day's directory of the transcripts, the newest and the older"]
    w -- "the rollout is created, under whichever day" --> s["seen while that Follow waits: Followed, at once"]
```

### Matrix

```ethos
Matrix
[ signal:[ Socket Server Observed ]
  :harness:[ SessionId Transcripts Offset WorkId ]
  :capsule:signal:[ Latests Directory Milliseconds ] ]
[ Configuration.{ Server Transcripts Latests Milliseconds }
  Sessions.⟦ Kept ⟧
  Kept.{ Observed Socket Directory Offset ⟦ WorkId ⟧ }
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
  :capsule:signal:[ Directory Model ModelId Milliseconds ]
  :message:signal:[ Message ] ]
[ ThreadStart.{ Server Directory Model ModelId }
  ThreadUnload.{ Server SessionId }
  ThreadResume.{ Server SessionId Model ModelId }
  ThreadArchive.{ Server SessionId }
  LoadedList.{ Server }
  TurnStart.{ Server SessionId Message }
  TurnInterrupt.{ Server SessionId }
  RateLimitsRead.{ Server }
  ResetConsume.{ Server }
  Follow.{ Transcripts SessionId Offset Milliseconds } ]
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
    Unredeemable
    Unredeemed.Integer ]
  Following.[
    Followed.{ ⟦ Event ⟧ Offset }
    Quiet
    Unfollowed.Integer ] ]
[]
```

### Each input, its emissions

| Input | Emissions, in order | Codex's method | In the Matrix | Output |
|---|---|---|---|---|
| `Start` | `ThreadStart`, then `Follow` | `thread/start` | the session joins `Sessions`: Dry, Up, on the socket configured now | `Started` |
| `Adopt` | `Follow`, from offset 0 | | the session joins `Sessions`: Down, on the socket configured now | `Adopted` |
| `Stop` | `ThreadUnload` | `thread/unsubscribe` | it is Down | `Stopped` |
| `Resume` | `ThreadResume`, then `Follow` | `thread/resume` | it is Up | `Resumed` |
| `HarnessReset` | at its next Rested: `ThreadUnload`, `ThreadResume`, then `Follow` | | it is in `Resets` until then; it is Down where the resume fails | `Reset`, when it is done or kept; `Refused` where it is done at once and the resume fails |
| `End` | `ThreadArchive` | `thread/archive` | the session leaves `Sessions` | `Ended` |
| `List` | `LoadedList`, to each socket a session is kept on | `thread/loaded/list` | as a socket asked which sessions are loaded tells | `Listed`, every session kept |
| `Subscribe` | | | | `Subscribed`, then `Changed` and `Failed` |
| `Send` | `TurnStart` | `turn/start` | it is Working from `Sent`, before the rollout tells it | `Sent`; `Down` where its harness is down |
| `Interrupt` | `TurnInterrupt` | `thread/read`, for the turn that runs, then `turn/interrupt` | | `Interrupted`; `Down` where its harness is down |
| `Meter` | `RateLimitsRead` | `account/rateLimits/read` | | `Metered` |
| `Redeem` | `ResetConsume` | `account/rateLimitResetCredit/consume` | | `Redeemed`; `Unredeemable` where there is none |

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
| the row that tells a turn failed; which one it is has not been found | `Failed` |
