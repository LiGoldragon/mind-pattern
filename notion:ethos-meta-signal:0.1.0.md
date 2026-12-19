---
type: notion
name: ethos-meta-signal
edition: "{ Ethos First Main }"
version: 0.1.0
status: integrated
topic: ethos
dependencies: [notion:ethos-signal:0]
description: The meta signal file of a Nexus, in the syntax that runs now.
---

### A meta signal file

```mermaid
flowchart LR
    f["meta.ethos"] -- "is" --> s["a signal file"]
    f -- "is" --> c["a second contract of the same Nexus, on its own socket"]
    f -- "its inputs" --> g["configure the Nexus"]
    g -- "what is set" --> m["is kept in its Matrix"]
```

### `meta.ethos`, of the Source Nexus

```ethos
Signal
[ signal:[ Git ] ]
[ Configure.Git ]
[ Configured.Git ]
[]
```

```sh
source-meta 'Configure.«/example/bin/git»'
Configured.«/example/bin/git»
```

### Two sockets

```mermaid
flowchart LR
    r["to ask, to be answered"] --> a["the regular socket: signal.ethos"]
    c["to add, to set, to change how it runs"] --> b["the meta socket: meta.ethos"]
```

### Several settings: an enum of them

```ethos
Signal
[ claude_harness:[ RowCount ] ]
[ Configure.Set ]
[ Configured.Set ]
[ HookName.String
  Hooks.⟦ HookName ⟧
  HookClient.String
  Set.[
    Hooks
    RemoveHook.HookName
    HookClient
    RowCount ] ]
```

```datom sketch
Configure.RemoveHook.stop
```
