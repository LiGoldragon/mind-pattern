---
type: notion
name: translator
version: 0.2.0
status: integrated
topic: nexus
dependencies: [vision:nexus:1]
description: The Capsule Nexus is cut here to two of its calls, as the example; the Capsule whole, and the contract that declares Message, are other modules'.
---

### One translator, for one Nexus

```mermaid
flowchart LR
    w["the world"] <-- "datom, system calls" --> t["translator A, a program beside Nexus A"]
    t <-- "signal" --> a["Nexus A: signal only, no string logic"]
    a <-- "signal, directly, never a translator" --> b["Nexus B"]
    f["a string in a field"] -- "passes through, unworked" --> a
```

### Coming in: the signal itself, as its datom

```mermaid
flowchart LR
    c["a CLI"] <-- "datom" --> t["the Capsule translator"]
    m["an MCP server: forwards the datom, nothing more"] <-- "datom" --> t
    m <-- "datom" --> o["another translator: another Nexus, or another socket of this one"]
    t <-- "the signal, nothing wrapped" --> n["the Capsule Nexus"]
```

```sh
capsule 'Prompt.{ { main 3 } Notice.«The fix is landed.» }'
Prompted
capsule 'List.main'
Listed.[ { { main 3 } Claude } { { main 4 } Codex } ]
```

### The Capsule signal

```ethos
Signal
[ nexus:[ Unobserved ]
  :message:signal:[ Message ] ]
[ Prompt.{ Pane Message }
  List.Session ]
[ Prompted
  Listed.⟦Known⟧
  Unprompted.Integer
  Unlisted.Integer
  Unobserved ]
[ Herdr.String
  Session.String
  PaneId.String
  Pane.{ Session PaneId }
  Harness.[ Claude Codex ]
  Known.{ Pane Harness } ]
```

### Message, in the contract that declares it

```ethos sketch
Types
[ Message.[ Notice.String Question.String ] ]
```

### The Capsule meta signal

```ethos
Signal
[ signal:[ Herdr ] ]
[ Configure.Herdr ]
[ Configured.Herdr ]
[]
```

```sh
capsule-meta 'Configure./example/bin/herdr'
Configured./example/bin/herdr
```

### The Capsule matrix

```ethos
Matrix
[ signal:[ Herdr Known ] ]
[ Configuration.{ Herdr }
  Panes.⟦Known⟧ ]
[]
[]
[]
```

### The Capsule emission

```ethos
Emission
[ signal:[ Herdr Session Pane Known ]
  :message:signal:[ Message ] ]
[ AgentPrompt.{ Herdr Pane Message }
  AgentList.{ Herdr Session } ]
[ Prompting.[
    Prompted
    Unprompted.Integer ]
  Listing.[
    Listed.⟦Known⟧
    Unlisted.Integer ] ]
[]
```

### The Capsule Nexus, prompting and listing

```mermaid
flowchart TB
    subgraph si["Signal, input"]
        p["Prompt"]
        l["List"]
    end
    subgraph em["Emission"]
        ap["AgentPrompt"]
        al["AgentList"]
    end
    subgraph ma["Matrix"]
        c["Configuration"]
        k["Panes"]
    end
    subgraph so["Signal, output"]
        pd["Prompted"]
        up["Unprompted"]
        ld["Listed"]
        ul["Unlisted"]
    end
    p --> ap
    l --> al
    c -- "Herdr" --> ap
    c -- "Herdr" --> al
    ap -- "Prompted" --> pd
    ap -- "Unprompted" --> up
    al -- "Listed" --> k
    k --> ld
    al -- "Unlisted" --> ul
```

### Going out: an emission wraps a signal

```mermaid
flowchart LR
    s["a signal type, brought in from its contract: Message"] -- "the payload" --> e["an emission: AgentPrompt"]
    h["where it goes: Pane here, elsewhere a file path"] -- "the header" --> e
    e --> t["the translator"]
    t -- "writes the payload as" --> d["its datom"]
    d -- "inside" --> c["the herdr call, composed"]
    c -- "what returned, read" --> o["an outcome, signal: Prompting"]
```

```rust
impl Emittable for AgentPrompt {
    type Outcome = Prompting;
    fn emit(&self) -> Result<Prompting, Unobserved> { self.herdr.agent_prompt(&self.pane, self.message.datom()) }
}
```

```datom
Notice.«The fix is landed.»
```

### The gate

```mermaid
flowchart LR
    w["what herdr returned"] -- "deserialized" --> r["a type of the translator's own: HerdrAgents"]
    r -- "its methods" --> s["a signal type, exactly and only what the Nexus needs: Listing"]
    r -- "then" --> x["dropped, its memory freed"]
    s --> n["the Nexus: matches on Claude, on Codex, never on a string"]
```

```rust
impl Emittable for AgentList {
    type Outcome = Listing;
    fn emit(&self) -> Result<Listing, Unobserved> {
        let returned = self.herdr.agent_list(&self.session)?;
        if returned.status != 0 { return Ok(Listing::Unlisted(returned.status)) }
        let agents = HerdrAgents::read(returned.text)?;
        Ok(agents.into_listing())
    }
}
```

### How a call ends

```mermaid
flowchart LR
    c["a system call"] -- "its program exited 0, its return read" --> o["Ok, the emission's own outcome: Listed"]
    c -- "its program exited otherwise" --> r["Ok, the emission's own outcome, with that exit status and no other number: Unlisted.1"]
    c -- "its program could not be run" --> u["Err, Unobserved: Rejected.Unadmitted, nothing was done"]
    c -- "its program exited 0, its return could not be read" --> a["Err, Unobserved: Unanswered, the call may have been made"]
```
