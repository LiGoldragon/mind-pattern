---
type: notion
name: nexus-start
edition: "{ Nexus First Main }"
version: 0.7.0
status: proposed
dependencies: [notion:nexus:2, notion:nexus-signal-file:0]
description: "In 0.7.0, a change is written before it is told, and what an end leaves in a Nexus's place is cleared by its next start."
---

### The start of a Nexus

```mermaid
timeline
    before the start : configuration, in datom : compiled to a signal archive, the Nexus's Matrix file, in the state of its place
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

### Configured as it starts

```mermaid
flowchart LR
    a["the archive, read at the start"] --> c["the Nexus is configured as it starts"]
    c --> b["its two sockets are bound at once"]
    w["a public socket that waits for a Configure on meta"] -. "never: what would give it is ordered after the pair is ready" .-> b
    v["an input it has no value for"] --> o["answered, by an output of its own"]
```

### An archive refused, a value not there

```mermaid
flowchart LR
    a["the archive, at the start"] -- "read, as a signal file is" --> s["the start is made"]
    s -- "an input needs a value that is not in it" --> o["that input is answered, by an output of the Nexus's own"]
    a -- "refused, as a signal file is" --> x["the start is not made"]
    x --> n["nothing bound, nothing told: the launcher announces nothing"]
    x --> k["the file stays as it was: the Nexus, its one writer, never starts over it as if it were empty"]
    x --> r["reported by the child, as it ends"]
    v["to validate, in the library's texts"] -- "is" --> w["this reading, and no more: never a check that a value is there"]
```

### The start, and the translator

```mermaid
flowchart LR
    t["the translator, started before the Nexus or after it"] -- "dials the Nexus's meta socket, and says Listening" --> n["the Nexus"]
    n -- "Acknowledged, then what its start emits, at each Listening" --> t
    n -. "no emission before Listening, and none sent again after Unsubmitted" .-> t
    e["an emission made while no translator listens"] --> u["Unsubmitted, at once"]
```

### While the translator listens

```mermaid
flowchart LR
    c["the connection Listening came on"] -- "kept open by the translator" --> r["while it lasts, the translator listens"]
    c -- "it ends" --> x["no translator listens, until the next Listening"]
    u["an emission that ends Unsubmitted"] -. "ends nothing: the connection alone tells" .-> r
    m["an emission"] -- "goes by its own lane, as before" --> t["the translator"]
    g["Listening and Acknowledged"] -- "declared once, in the nexus library, around each Nexus's own meta input and output" --> o["no meta Signal names them"]
    o --> a["a Nexus is handed its own meta input alone"]
    o --> b["the meta CLI cannot write one: the translator alone says Listening"]
```

### The pair's launcher

```mermaid
flowchart LR
    l["the pair's launcher: source-pair"] -- "starts" --> p["the Nexus, and its translator"]
    l -- "dies" --> e["both are ended with it"]
    o["a Nexus that outlives its launcher"] -. "never: a second writer of its Matrix file" .-> p
```

### A stop

```mermaid
flowchart LR
    s["the launcher, told to stop, or finding one member ended"] -- "ends each member still running, at once" --> e["the pair is ended"]
    g["a member asked first, and given a grace"] -. "none: no time to configure, no second end" .-> s
    n["a Nexus"] -- "has one end" --> o["the one it must bear when its launcher dies"]
```

### Written before it is told

```mermaid
flowchart LR
    k["a change a Nexus says it made: Configured, Tracked"] -- "is written first" --> m["its Matrix file, whole or as it was"]
    k -- "could not be written" --> r["not made: its input is answered so, by an output of the Nexus's own"]
    t["told as made, and not written"] -. "never" .-> k
    h["what a Nexus holds and has not written"] -- "is lost at any end" --> y["its next start is right without it"]
    w["a write kept for the end"] -. "none: nothing waits for the end" .-> m
```

### What an end leaves

```mermaid
flowchart LR
    c["outside: an exchange cut, a call perhaps made"] --> x["borne by the other side, as a connection closed"]
    d["in its place: a socket file nobody answers at, a file its writing left unfinished"] --> z["cleared by its own next start, before it tells"]
    z -- "the socket file" --> l["by what binds it: once, in the nexus library"]
    z -- "the file left unfinished" --> p["by what writes it: once, in signal"]
```

### Ready, to the outside

```mermaid
flowchart LR
    r["the pair is ready: its four sockets listen, and Acknowledged is given"] -- "each child tells, in one signal frame, on the channel its Bootstrap came on" --> l["the launcher"]
    y["what a child tells"] -- "declared in Ethos, beside Bootstrap" --> r
    l -- "announces it, once" --> h["what started the pair: the host's service manager"]
    h -- "orders after the pair what depends on it" --> d["a dependent: it dials once, and waits for nothing itself"]
    n["the Nexus"] -. "announces nothing outside: it reads nothing from the environment, and holds no string" .-> h
    l -- "keeps the manager's address" --> c["out of both children's environment"]
    l -- "the manager gave no address, or one that cannot be used" --> g["reported, and the pair starts all the same"]
```

### Always told

```mermaid
flowchart LR
    b["the Bootstrap, and what a child tells"] -- "are" --> e["a signal asked and its answer, on one connection, as between two Nexuses"]
    e --> a["a child that was handed a Bootstrap, once it is ready, tells: always"]
    a -- "to" --> s["the one that sent the Bootstrap, and no other"]
    m["a mark that an answer is wanted: a descriptor passed beside the frame, a field inside it"] -. "none: no signal carries one" .-> e
    k["what a child is told at its start"] -- "is" --> o["its Bootstrap, the one frame, and nothing beside it"]
    w["a way to serve that reads no Bootstrap"] -. "none: a Nexus has one start" .-> a
    f["a Bootstrap that came where no answer can go: a file, a pipe"] --> g["the answer not sent is reported, and the child starts all the same"]
    u["a child whose start is not made, or that lets go of its answer untold"] --> v["reports it itself, and tells nothing: its channel ends, and the launcher takes that end for no answer"]
```
