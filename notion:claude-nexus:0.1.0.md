---
type: notion
name: claude-nexus
version: 0.1.0
status: proposed
dependencies: [notion:nexus:1, notion:capsule-nexus:1, notion:harness-nexus:1, notion:loom:0]
description: A minimal version. Setup's list is a first cut.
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
    e["everything in Claude that can be turned on or off"] -- "each, typed" --> s["Setup, in Start"]
    f["what Flow sets today, where it starts a Claude"] -- "first" --> s
    s -- "a feature, a plugin, a server listed" --> on["is on"]
    s -- "one not listed" --> off["is off"]
    s -- "kept with its session" --> r["Resume: the same Setup"]
```

### By hand

```sh
claude-nexus 'Start.{
  { Harness Spiritual.Design }
  Fable.High
  /home/li/primary
  { Only.[ Read Edit Write ]
    [ { flow { /example/bin/flow-mcp [ serve ] } } ]
    [ rust-analyzer-lsp ]
    Bypassed
    [ Skills ]
    Some./example/flow/f9a1f3/context.md } }'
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
  :capsule:signal:[ Pane Model Directory Command ] ]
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
  Refused.Integer
  Unobserved ]
[ Tool.String
  Tools.[
    Every
    Only.⟦Tool⟧
    Without.⟦Tool⟧ ]
  ServerName.String
  Server.{ ServerName Command }
  Plugin.String
  Permission.[ Asked Edits Plan Bypassed ]
  Feature.[ Memory IdleCompaction Skills Voice Inbound Notifications ]
  Instructions.String
  Setup.{
    Tools
    ⟦Server⟧
    ⟦Plugin⟧
    Permission
    ⟦Feature⟧
    Option<Instructions> }
  Observed.{ SessionId ThreadName Model State Tokens Option<Pane> } ]
```

### Setup

| Type | What it sets in Claude |
|---|---|
| `Tools` | the tools it may use: every one, only those named, or all but those named |
| `Server` | an MCP server: its name, and the command line that runs it |
| `Plugin` | a plugin, by its name |
| `Permission` | whether it asks before it acts |
| `Feature` | its own memory, compaction while idle, skills, voice, messages from other sessions, notifications |
| `Instructions` | the file added to its system prompt |

### From the switches to the pane

```mermaid
flowchart LR
    s["Start: the Setup, typed"] -- "Compose, an emission" --> t["the translator: Claude's own command line, each flag written once there"]
    t -- "Composed: a Command, a typed value" --> n["the Claude Nexus: passes it on, reads none of its words"]
    n -- "the Capsule's Start: a pane, and the command line that runs in it" --> c["the Capsule Nexus"]
    c --> h["herdr"]
    c -- "knows" --> k["no flag of any harness"]
```

```ethos sketch
Types
[ Program.String
  Word.String
  Command.{ Program ⟦Word⟧ } ]
```

### How its state is known

```mermaid
flowchart LR
    c["a Claude: what it tells of a session, not in signal"] -- "a stream, set up through the translator" --> t["the translator"]
    t -- "each event, as signal" --> n["the Claude Nexus: the session's state, its tokens"]
    n -- "Changed" --> s["a subscriber"]
    d["the translated stream, for an external application that sends events"] -- "its design" --> x["the Nexus's own"]
```
