---
type: notion
name: ethos-emission
edition: "{ Ethos First Main }"
version: 0.1.0
status: integrated
topic: ethos
dependencies: [notion:ethos-signal:0]
description: The emission file of a Nexus, in the syntax that runs now, and how an emission wraps signal.
---

### An emission file

```mermaid
flowchart LR
    f["emission.ethos"] -- "is" --> c["a contract of its own: what the Nexus sends out"]
    f -- "first" --> i["its imports"]
    f -- "second" --> e["its emissions"]
    f -- "third" --> o["its outcomes"]
    o -- "at the place of an emission" --> p["what the translator observed of it: Resolution, of Resolve"]
    f -- "fourth" --> t["its types"]
```

### An emission wraps signal

```mermaid
flowchart TB
    s["signal types: Repository, Reference"] -- "brought in by its imports" --> e["an emission: Resolve"]
    w["what the call needs besides: Git"] --> e
    e -- "to the translator" --> c["one call"]
    c -- "what returned, as signal types" --> o["its outcome: Resolution"]
```

### `emission.ethos`, of the Source Nexus

```ethos
Emission
[ signal:[ Git Repository Reference Revision ] ]
[ Resolve.{ Git Repository Reference } ]
[ Resolution.[
    Resolved.Revision
    Unresolved.Integer ] ]
[]
```

### The signal types of another contract

```mermaid
flowchart LR
    a["another contract: the signal of Flow"] -- "declares, once" --> t["FlowName"]
    t -- "brought in" --> e["this contract: the emission of the Nexus that wraps Herdr"]
    e -. "never declares it again" .-> n["no redundancy"]
```

```ethos
Emission
[ :flow:signal:[ FlowName ] ]
[ Rename.{ Pane FlowName } ]
[ Renaming.[
    Renamed
    Unrenamed.Integer ] ]
[ Pane.String ]
```

### The type itself goes out

```mermaid
flowchart LR
    n["the Nexus"] -- "Rename, the FlowName inside it as it came" --> t["the translator"]
    t -- "writes the FlowName as its datom" --> p["the title of the pane"]
    n -. "never" .-> s["makes the string"]
```

### The emission, as data

```datom sketch
Rename.{ w7 { Psyche ethos Fable } }
```

### The title the pane then shows

```datom sketch
{ Psyche ethos Fable }
```

### Going out only

```mermaid
flowchart LR
    o["going out"] --> e["an emission: the signal, wrapped in where it goes"]
    i["coming in"] --> s["the signal itself: nothing to wrap"]
```
