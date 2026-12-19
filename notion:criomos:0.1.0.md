---
type: notion
name: criomos
version: 0.1.0
status: proposed
dependencies: [vision:criomos:0]
description: CriomOS, its hosts, fixes, hardware, services, Nix code or desktop.
---

### Everything is declarative

```mermaid
flowchart TB
    w["what a host and each of its users have, their packages among it"] -- "all of it" --> d["declared"]
    w -- "none of it" --> s["state, even state kept through Nix: a profile that a command changes"]
    b["an activation, a boot"] -- "runs" --> n["no Nix command that builds or changes anything: a build belongs before activation, never after"]
    n -- "the code for one, and every workaround around one" --> g["gone for good"]
    h["a package or a unit put on a host by hand"] -- "is" --> t["taken out"]
```

### Starting and stopping

```mermaid
flowchart TB
    b["a host's boot"] -- "waits on nothing beyond the host" --> o["not the internet, not another host"]
    f["what a service would fetch to start"] -- "is" --> d["declared instead"]
    s["a service, the system's or a user's"] -- "starts on the event that what it needs is there" --> e["not at a time that an ordering or a session picks"]
    r["a restart, a retry or a timeout standing in for that event"] --> x["there is none"]
    p["a running process"] -- "keeps what lasts as it goes" --> q["told to stop, it ends at once: no shutdown waits on it"]
```

### The Listener's keys

| key | the signal it sends to the Listener |
|---|---|
| Mod+C | `Begin` |
| Mod+V | `End` |
| Mod+Z | `Cancel` |
| Mod+Alt+V | `Recall` |

### The Listener in the bar

```mermaid
flowchart TB
    l["the Listener's Level"] --> bars["its bars: the decibel levels of this instant, in a rounded oval, nothing scrolling, no text"]
    j["the Listener's Subscribed"] --> col["their colour: one for each state of the job"]
```
