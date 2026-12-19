---
type: notion
name: claude-nexus
version: 0.1.0
status: proposed
dependencies: [notion:nexus:1, notion:capsule-nexus:1.8, notion:harness-nexus:1, notion:loom:0]
description: A minimal version.
---

### Its name

```mermaid
flowchart LR
    o["the Claude Harness Nexus"] -- "is called" --> n["the Claude Nexus"]
    n -- "its commands" --> c["claude-nexus, claude-nexus-meta"]
    h["claude, the harness's own command"] -. "no clash" .-> c
```

### What it exposes

```mermaid
flowchart LR
    e["a thing Claude can turn on or off"] -- "declared on meta, as data" --> f["a Feature: its name, and what is written where it is on, or off"]
    f -- "Claude gains one" --> k["one Configure.Feature, nothing compiled"]
    s["Setup, in Start"] -- "a feature named" --> on["is on"]
    s -- "every other one declared" --> off["is off"]
    s -- "kept with its session" --> r["Resume: the same Setup"]
```

### What Flow sets today, and where each goes

| Flow sets | In the Claude Nexus |
|---|---|
| `--model`, `--effort` | `Model`, its id by its `Latest` |
| `--session-id`, `--resume` | `Launch`, the Nexus's own |
| `--name` | the thread's name |
| `--system-prompt-file` | `SystemPrompt` |
| `--tools`, `--disallowedTools` | `Tools` |
| `--mcp-config` | `Server` |
| `permissions.defaultMode`, in `--settings` | `Permission` |
| `--remote-control`, `--strict-mcp-config`, `--setting-sources`, `attribution` in `--settings`, `ENABLE_CLAUDEAI_MCP_SERVERS`, each `CLAUDE_CODE_DISABLE_` variable, each further flag configured | a `Feature` each |
| `FLOW_ID`, `FLOW_SOCKET`, `PATH` | `Variable`, in `Setup` |
| five hooks, in `--settings` | how its state is known |

### By hand

```sh
claude-nexus-meta 'Configure.Feature.{ BundledSkills Off.[ Environment.{ CLAUDE_CODE_DISABLE_BUNDLED_SKILLS 1 } ] }'
Configured.Feature.{ BundledSkills Off.[ Environment.{ CLAUDE_CODE_DISABLE_BUNDLED_SKILLS 1 } ] }
claude-nexus-meta 'Configure.Feature.{ ConfiguredServers Off.[ Flag.[ --strict-mcp-config ] ] }'
Configured.Feature.{ ConfiguredServers Off.[ Flag.[ --strict-mcp-config ] ] }
claude-nexus-meta 'Configure.Feature.{ RemoteControl On.[ Flag.[ --remote-control ] ] }'
Configured.Feature.{ RemoteControl On.[ Flag.[ --remote-control ] ] }
claude-nexus 'Start.{
  { Harness Spiritual.Design }
  Fable.High
  /home/li/primary
  { Without.[ Workflow ScheduleWakeup ReportFindings ]
    [ { flow { /example/bin/flow-mcp [ /example/run/links/f9a1f3.sock ] } } ]
    Bypass
    [ RemoteControl ]
    [ { FLOW_ID f9a1f3 } ]
    Some./example/run/f9a1f3/system-prompt.md } }'
Started.0b9f3c1e-5a7d-4e2b-9c41-7d2a6f8e1b30
claude-nexus List
Listed.[
  { 0b9f3c1e-5a7d-4e2b-9c41-7d2a6f8e1b30
    { Harness Spiritual.Design }
    Fable.High
    Flowing.Working
    48210
    Some.{ main 3 } } ]
claude-nexus 'Stop.0b9f3c1e-5a7d-4e2b-9c41-7d2a6f8e1b30'
Stopped
claude-nexus 'Resume.0b9f3c1e-5a7d-4e2b-9c41-7d2a6f8e1b30'
Resumed
claude-nexus 'End.0b9f3c1e-5a7d-4e2b-9c41-7d2a6f8e1b30'
Ended
```

### Signal

```ethos
Signal
[ :nexus:[ Unobserved ]
  :harness:[ SessionId State Tokens ]
  :loom:[ ThreadName ]
  :capsule:signal:[ Pane Model Directory Word Command Variable ] ]
[ Start.{ ThreadName Model Directory Setup }
  Stop.SessionId
  Resume.SessionId
  End.SessionId
  List
  Subscribe ]
[ Started.SessionId
  Stopped
  Resumed
  Ended
  Listed.⟦Observed⟧
  Subscribed.⟦Observed⟧
  Changed.Observed
  Unknown
  Unlaunchable
  Refused.Integer
  Unobserved ]
[ Tool.String
  Tools.[
    Every
    Only.⟦Tool⟧
    Without.⟦Tool⟧ ]
  ServerName.String
  Server.{ ServerName Command }
  Permission.[ Manual AcceptEdits Auto DontAsk Plan Bypass ]
  FeatureName.String
  SystemPrompt.String
  Setup.{
    Tools
    ⟦Server⟧
    Permission
    ⟦FeatureName⟧
    ⟦Variable⟧
    Option<SystemPrompt> }
  SettingName.String
  Literal.String
  Effect.[
    Flag.⟦Word⟧
    Environment.Variable
    Setting.{ SettingName Literal } ]
  Written.[
    On.⟦Effect⟧
    Off.⟦Effect⟧ ]
  Feature.{ FeatureName Written }
  Observed.{ SessionId ThreadName Model State Tokens Option<Pane> } ]
```

### Setup

| Type | What it sets in Claude |
|---|---|
| `Tools` | the tools it may use: every one, only those named, or all but those named |
| `Server` | an MCP server: its name, and the command line that runs it |
| `Permission` | its permission mode |
| `FeatureName` | a feature that is on |
| `Variable` | a variable of its environment |
| `SystemPrompt` | the file that is its system prompt, whole |

### A feature

```mermaid
flowchart LR
    f["a Feature"] -- "On: what is written where it is on, nothing where it is off" --> e["its effects"]
    f -- "Off: what is written where it is off, nothing where it is on" --> e
    e -- "Flag" --> w["words of the command line"]
    e -- "Environment" --> v["a variable"]
    e -- "Setting" --> s["a key of Claude's settings, and its literal"]
    n["the Claude Nexus"] -- "matches on" --> x["none of it: a feature passes through to Compose"]
```

### Meta signal

```ethos
Signal
[ signal:[ Feature ]
  :capsule:signal:[ Program Session Latest ] ]
[ Configure.Set ]
[ Configured.Set
  Unconfigured ]
[ Set.[ Program Session Latest Feature ] ]
```

```sh
claude-nexus-meta 'Configure.Program./example/bin/claude'
Configured.Program./example/bin/claude
claude-nexus-meta 'Configure.Session.main'
Configured.Session.main
claude-nexus-meta 'Configure.Latest.{ Fable.High claude-fable-5-2 }'
Configured.Latest.{ Fable.High claude-fable-5-2 }
```

### Matrix

```ethos
Matrix
[ signal:[ Setup Feature Observed ]
  :capsule:signal:[ Program Session Latests Directory ] ]
[ Configuration.{ Program Session Latests ⟦Feature⟧ }
  Sessions.⟦Kept⟧
  Kept.{ Observed Directory Setup } ]
[]
[]
[]
```

### Emission

```ethos
Emission
[ signal:[ Setup Feature ]
  :harness:[ SessionId Launch ]
  :loom:[ ThreadName ]
  :capsule:signal:[ Program Model ModelId Command Variable ] ]
[ Mint
  Compose.{ Program Launch ThreadName Model ModelId Setup ⟦Feature⟧ } ]
[ Minting.[
    Minted.SessionId
    Unminted.Integer ]
  Composing.[ Composed.{ Command ⟦Variable⟧ } ] ]
[]
```

### From the switches to the pane

```mermaid
flowchart LR
    s["Start: the Setup, typed"] --> e["Compose, an emission"]
    m["the Configuration: Claude's program, the id of the model by its Latest, every Feature"] --> e
    l["Launch: the session begun, or resumed"] --> e
    e --> t["the translator: Claude's own command line, each flag written once there; each feature's effects, as declared"]
    t -- "Composed: a Command and its environment, typed values" --> n["the Claude Nexus: passes them on, reads none of their words"]
    n -- "the Capsule's Start: the Session configured, Claude, the Command, its environment" --> c["the Capsule Nexus"]
    m -- "the model has no Latest" --> u["Unlaunchable: no emission is made"]
```

### Each input, its calls

| Input | Emissions | To the Capsule | In the Matrix | Output |
|---|---|---|---|---|
| `Start` | `Mint`, then `Compose` with `Begin` | `Start` | the session joins `Sessions`: Dry, with its pane and its `Setup` | `Started` |
| `Stop` | | `Close` | its pane becomes `None` | `Stopped` |
| `Resume` | `Compose` with `Resume`, the `Setup` kept | `Start` | its new pane is kept | `Resumed` |
| `End` | | `Close`, where it has a pane | the session leaves `Sessions` | `Ended` |
| `List` | | `List` | a session whose pane the Capsule no longer lists: its pane becomes `None` | `Listed` |
| `Subscribe` | | | | `Subscribed`, then `Changed` |

### How its state is known

```mermaid
flowchart LR
    c["a Claude: what it tells of a session, not in signal"] -- "a stream, set up through the translator" --> t["the translator"]
    t -- "each event, as signal" --> n["the Claude Nexus: the session's state, its tokens"]
    n -- "Changed" --> s["a subscriber"]
    d["the translated stream, for an external application that sends events"] -- "its design" --> x["the Nexus's own"]
```
