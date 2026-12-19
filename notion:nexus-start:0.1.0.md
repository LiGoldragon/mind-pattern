---
type: notion
name: nexus-start
edition: "{ Nexus First Main }"
version: 0.1.0
status: proposed
dependencies: [notion:nexus:2]
---

### The start of a Nexus

```mermaid
timeline
    before the start : configuration, in datom : compiled to the Nexus's Matrix file, in the state of its place
    at the start : one signal frame, handed to the Nexus, its Bootstrap : its Matrix file, read : no datom read : no argument, nothing from the environment
```

```ethos
Types
[ PlaceName.String
  Runtime.String
  State.String
  Place.{ PlaceName Runtime State }
  FrameDeadline.Integer
  RetryDelay.Integer
  Admission.{ FrameDeadline RetryDelay }
  Bootstrap.{ Place Admission } ]
```

```sh
source-pair '{ { main /example/run/nexus/main /example/state/nexus/main } { 70000 25 } }'
```

### The start, and the translator

```mermaid
flowchart LR
    t["the translator, started before the Nexus or after it"] -- "Listening" --> n["the Nexus"]
    n -- "Acknowledged, then what its start emits, at each Listening" --> t
    n -. "no emission before Listening, and none sent again after Unsubmitted" .-> t
    e["an emission made while no translator listens"] --> u["Unsubmitted, at once"]
    g["this gate"] -- "once, in the nexus library" --> l["the lane every emission goes by"]
```

### The pair's launcher

```mermaid
flowchart LR
    l["the pair's launcher: source-pair"] -- "starts" --> p["the Nexus, and its translator"]
    l -- "dies" --> e["both are ended with it"]
    o["a Nexus that outlives its launcher"] -. "never: a second writer of its Matrix file" .-> p
```
