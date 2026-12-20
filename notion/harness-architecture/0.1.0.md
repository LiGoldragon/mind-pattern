---
type: notion
name: harness-architecture
version: 0.1.0
status: proposed
dependencies: [notion:nexus:1, notion:translated-stream:0, notion:capsule-nexus:1, notion:claude-nexus:0]
---

### A harness, and its Nexus

```mermaid
flowchart LR
    w["whoever asks: the Loom, the Message Nexus, a hand"] -- "Signal" --> n["a Harness Nexus: the state of every session"]
    n -- "what is set where a session starts" --> t["its translator"]
    n -- "what is asked of a session that runs" --> t
    t -- "the harness's own interface" --> h["the harness"]
    h -- "what it tells" --> t
    t -- "events, as signal, through the translated stream" --> n
    n -- "Changed, Failed" --> s["a subscriber"]
```

### Built on what each harness documents

| | Claude 2.1.353 | Codex 0.179.0 |
|---|---|---|
| set where a session starts | its flags, its variables, its settings in one inline document | the fields of `thread/start` and `turn/start`, the keys of `config` |
| asked of a session that runs | a line typed into its pane; the answer of a hook | a request on its socket; the answer to a server request |
| told as it happens | its hooks, each a command Claude runs; its status line command | the notifications on the lasting connection; its server requests |
| asked for whole | `claude agents --json` | `thread/loaded/list`, `thread/read`, `thread/turns/list` |
| the files it writes, its transcript and its rollout | read by no Nexus | read by no Nexus |

### How much there is

| | Claude | Codex |
|---|---|---|
| set where a session starts | 450 variables, 264 settings keys, its flags | the fields of two requests, and every `config` key |
| asked of a session that runs | about 150 slash commands | 110 requests, and 86 experimental |
| told | 35 hook events | 90 notifications, 10 server requests |

### Typed, or data

```mermaid
flowchart TB
    q{"the system decides by it"}
    q -- "yes: a session's life, a message in, a stop, an answer, the events that move its state" --> t["typed: a variant, written once, in the harness library and in each Signal"]
    q -- "no: every other switch, function and event" --> d["data, declared on meta: its name, and how the harness writes it"]
    d --> f["a Feature: set where a session starts"]
    d --> u["a Function: asked of a session that runs, or of the harness itself"]
    d --> e["a Named event: told by its name"]
    d -- "the harness gains one" --> c["one Configure, nothing compiled"]
    d -- "the system comes to decide by one" --> t
```

### A harness's functions

| Function | In Claude | In Codex | In its Nexus |
|---|---|---|---|
| a session's life | a process in a pane, with `--session-id` or `--resume` | `thread/start`, `thread/resume`, `thread/unsubscribe`, `thread/archive` | `Start`, `Resume`, `Stop`, `HarnessReset`, `End`, `Adopt` |
| what is set at its start | a flag, a variable, a settings key | a field of `thread/start`, a `config` key | `Setup`, typed; a `Feature` for every other |
| a message in | typed into its pane by the Capsule | `turn/start`, which steers a turn that runs | `Send` |
| a stop | Escape, pressed in its pane | `turn/interrupt` | `Interrupt` |
| a permission answered | the output of its `PermissionRequest` hook | the result of a server request | `Answer` |
| the quota | the status line's `rate_limits` | `account/rateLimits/read` | `Meter` |
| a reset redeemed | | `account/rateLimitResetCredit/consume` | `Redeem` |
| every session, whole | `claude agents --json` | `thread/loaded/list`, `thread/read` | `List` |
| every other function of a session | a slash command, typed into its pane | a request on its socket | `Invoke`, of a `Function` |
| every other function of the harness itself | a subcommand of `claude`: `auth`, `mcp`, `plugin`, `update` | a request with no thread: `account/`, `config/`, `plugin/`, `model/` | `Invoke`, of a `Function`, with no session |

### A Function

```ethos sketch
Types
[ FunctionName.String
  Line.String
  Method.String
  Reach.[
    Typed.Line
    Called.Method
    Run.Command ]
  Function.{ FunctionName Reach }
  Invoke.{ FunctionName Option<SessionId> ⟦Word⟧ }
  Invoked.Option<Literal> ]
```

```sh
claude-nexus-meta 'Configure.Function.{ Rename Typed./rename }'
Configured.Function.{ Rename Typed./rename }
claude-nexus 'Invoke.{ Rename Some.0b9f3c1e-5a7d-4e2b-9c41-7d2a6f8e1b30 [ «Harness design» ] }'
Invoked.None
codex-harness-meta 'Configure.Function.{ Compact Called.thread/compact/start }'
Configured.Function.{ Compact Called.thread/compact/start }
```

| Reach | The words given with `Invoke` |
|---|---|
| `Typed`: a line typed into the session's pane | follow the line |
| `Called`: a method of the socket | are its parameters, as their literal |
| `Run`: a command of the harness's own program | follow the command's |

### A message in, the same for both

```mermaid
flowchart LR
    m["the Message Nexus"] -- "Send: a session, a Message" --> a["the Claude Nexus"]
    m -- "Send: a session, a Message" --> x["the Codex Harness Nexus"]
    a -- "Prompt, to the session's pane" --> c["the Capsule Nexus"]
    x -- "turn/start" --> k["Codex's socket"]
    a & x --> w["the session is Working from Sent; a Send that crosses a reset goes to the harness brought up"]
```

### What a harness tells

| Event | Claude's hook | Codex's notification |
|---|---|---|
| `Started` | `SessionStart` | `thread/started` |
| `PromptSubmitted` | `UserPromptSubmit` | `turn/started` |
| `ToolUsed` | `PostToolUse`, `PostToolUseFailure`, `PermissionDenied` | `item/completed`; `serverRequest/resolved` |
| `PermissionAsked` | `PermissionRequest` | a server request that asks approval or input |
| `InFlight`, the work still running at a turn's end | `Stop`, its `background_tasks` | |
| `WorkStarted`, `WorkEnded` | | `item/started`, `item/completed`, of a command that runs on |
| `TurnEnded` | `Stop` | `turn/completed`, its status `completed` |
| `Interrupted` | `Interrupt` | `turn/completed`, its status `interrupted` |
| `Failed` | `StopFailure`, its `error` and `error_details` | `turn/completed`, its status `failed`, and its `error` |
| `Compacted` | `PostCompact` | `item/completed`, of a context compaction |
| `Ended` | `SessionEnd` | `thread/closed` |
| `ContextSize` | the status line command, its `context_window` | `thread/tokenUsage/updated` |
| `Named` | each other hook event listened for | each other notification |

### The harness library

```ethos sketch
Types
[ EventName.String
  Literal.String
  Decision.[ Allow Deny ]
  Event.[
    Started
    PromptSubmitted
    ToolUsed
    PermissionAsked
    InFlight.⟦WorkId⟧
    WorkStarted.WorkId
    WorkEnded.WorkId
    TurnEnded
    Interrupted
    Failed.Failure
    Compacted
    Ended
    ContextSize.Tokens
    Named.{ EventName Literal } ] ]
```

### The hooks listened for

```sh
claude-nexus-meta 'Configure.Hooks.[
  SessionStart
  UserPromptSubmit
  PermissionRequest
  PostToolUse
  Stop
  StopFailure
  Interrupt
  PostCompact
  SessionEnd ]'
```

```mermaid
flowchart LR
    c["Configure.Hooks: the events listened for, data"] -- "read into Compose" --> s["the settings document of each session, at its start"]
    s -- "each event runs" --> k["the Nexus's own hook command, one for all"]
    k -- "what Claude gave it, through the translator" --> e["an Event: its variant, or Named"]
    l["the status line command"] -- "set the same way" --> s
```

### Three sources, one state

```mermaid
flowchart TB
    t["told: a hook, a notification"] -- "as it happens" --> m["moves the session's state"]
    a["asked: every session, whole"] -- "at the Nexus's start, at each List, where the telling broke" --> s["sets each session as the harness says it is"]
    n["the numbers: the status line, the token and the rate limit notifications"] --> k["the session's tokens; the quota"]
    m & s & k --> o["Observed, and Changed to a subscriber"]
```

| The harness says | Claude: `claude agents --json` | Codex: `thread/loaded/list`, `thread/read` | The session is |
|---|---|---|---|
| it is not there | no entry | not loaded | Down |
| a turn runs | `busy` | `active` | Working |
| it waits on an answer | `waiting`, and what for | `active`, with `waitingOnApproval` or `waitingOnUserInput` | Blocked |
| no turn runs | `idle` | `idle` | Rested |

### An event that waits for an answer

```mermaid
sequenceDiagram
    participant H as the harness
    participant T as the translator
    participant N as the Nexus
    participant W as whoever answers
    H->>T: asks: a hook that waits, or a server request
    T->>N: PermissionAsked
    Note over N: Blocked
    N-->>W: Changed
    W->>N: Answer, Allow or Deny
    N->>T: the Decision
    T->>H: the hook's output, or the request's result
    Note over N: Working
```

```mermaid
flowchart LR
    n["no Answer comes"] -- "Claude" --> c["its own dialog stays in the pane, answered by hand"]
    n -- "Codex, when the Server's time passes" --> x["declined"]
```

### The quota, of both

```mermaid
flowchart LR
    c["Claude's status line: rate_limits, its five_hour and its seven_day"] --> q["Quota: each Window, its minutes, the percent used, when it resets"]
    x["Codex: account/rateLimits/read, and account/rateLimits/updated as it changes"] --> q
    q -- "Meter, of either Harness Nexus" --> m["Metered"]
    r["Redeem"] -- "Codex alone" --> k["a reset credit used"]
```
