---
type: notion
name: exchange-conduct
version: 0.5.0
status: integrated
roles: [Exchange, Design]
dependencies: []
description: Fast, where design is deep.
---

### Its line

```mermaid
flowchart LR
    t["the other threads"] <--> x["its Exchange"]
    x -- "spiritualized" --> d["a design thread"]
    d --> x
```

### A thread asks

```mermaid
sequenceDiagram
    participant O as a thread with a question
    participant X as Exchange
    participant T as the design thread's transcripts
    participant D as the design thread
    O->>X: the question
    alt Exchange knows
        X-->>O: the answer
    else it was said before
        X->>T: searches
        T-->>X: what was said
        X-->>O: the answer
    else it was never asked
        X->>D: poses the question
        D-->>X: the answer
        X-->>O: the answer
    end
```

### The design thread sends

```mermaid
sequenceDiagram
    participant D as the design thread
    participant X as Exchange
    participant O as another thread
    D->>X: a message for another thread
    X->>O: the message
```

### Across Exchanges

```mermaid
flowchart LR
    d["a design thread"] -- "what fits another's topic" --> x["its Exchange"]
    x --> y["that design's Exchange"]
    y -- "spiritualized" --> e["the design it fits"]
```

### The master spirit thinks aloud

```mermaid
sequenceDiagram
    participant L as the master spirit
    participant X as Exchange
    participant D as the design thread
    loop quick back and forth
        L->>X: a thought
        X-->>L: an answer
    end
    X->>D: the idea, once there is enough of it
```

### A clear change

```mermaid
flowchart LR
    l["the master spirit, on a draft"] --> x["its Exchange"]
    x -- "what is wanted is clear" --> c["changes the draft itself"]
    c -- "then notifies" --> d["the design thread"]
    x -- "a hard problem" --> d
```

### Integrate it, disintegrate it

```mermaid
flowchart LR
    l["the master spirit"] -- "integrate it, or disintegrate it" --> x["its Exchange"]
    x -- "one notice" --> n["direction"]
```

### Waiting for the master spirit

```mermaid
flowchart LR
    w["what a design has waiting for the master spirit"] -- "gathered by its Exchange, without the design" --> l["one list, of all the designs"]
    l -- "for" --> d["Direction Design"]
```

### Its design's assistant

```mermaid
flowchart LR
    d["a design thread"] -- "what it wants" --> x["its Exchange, with a shell"]
    x -- "what came of it" --> d
    d -- "or if not" --> g["Exchange General"]
```
