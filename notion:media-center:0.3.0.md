---
type: notion
name: media-center
version: 0.3.0
status: proposed
dependencies: [notion:datom-script:0]
description: A media center is a capability of a node; an auxiliary one is not started at boot.
---

### A variant of NodeCapability

```ethos
MediaCenter.[
  Resident
  Auxiliary ]
```

```ethos
NodeCapability.[
  MediaCenter ]
```

### A node in the cluster data, its names an example

```datom
{ builder
  OnPremise
  [ RemoteBuilder MediaCenter.Auxiliary ] }
```

### A full-screen media center, and nothing else

```mermaid
flowchart TB
    m["a media center"] -- "is" --> f["a full-screen media center: the screen and the sound, its own player"]
    m -- "is not" --> d["an application on a desktop"]
    m -- "runs as" --> u["a user of its own, apart from every other user of the node"]
    u -- "exposes" --> o["the media center alone: no desktop, no shell, no other UI"]
    u -- "reaches" --> n["no other user's Home: sandboxed"]
```

### Main or auxiliary

```mermaid
flowchart TB
    c{"its function on the node, configured in the cluster data"} -- "Resident: its main function" --> r["started at boot, and on the screen from then on"]
    c -- "Auxiliary: beside what the node does" --> a["not started at boot: started by hand, and stopped by hand"]
    a -- "while it runs" --> o["it exposes the media center alone, as a Resident one does"]
```

### An output group

```mermaid
flowchart TB
    g["an output group: a virtual output, chosen as the default"] -- "plays to" --> o["each of its outputs: HDMI, an Auracast transmitter on USB"]
    o -- "each with" --> d["its own delay: the HDMI held back by the lag of the Auracast headphones, so both are heard together"]
    d -- "tuned while the music plays" --> t["nothing restarts"]
```

### The output group tool, a datom script

```ethos
Signal
[]
[ Group.OutputGroup
  Delay.OutputDelay
  Ungroup.GroupName
  Show ]
[ Grouped.OutputGroup
  Delayed.OutputDelay
  Ungrouped.GroupName
  Shown.⟦ OutputGroup ⟧
  Refused.String ]
[ GroupName.String
  OutputName.String
  SinkName.String
  Milliseconds.Integer
  Output.{ OutputName SinkName Milliseconds }
  OutputGroup.{ GroupName ⟦ Output ⟧ }
  OutputDelay.{ GroupName OutputName Milliseconds } ]
```

### Its requests: his short name for an output, then the sound server's, the names an example

```datom
Group.{
  together
  [ { hdmi alsa_output.example.hdmi-stereo 180 }
    { auracast alsa_output.example.usb-auracast 0 } ] }
```

```datom
Delay.{ together hdmi 200 }
```

### Tuning

```mermaid
sequenceDiagram
    participant L as the living
    participant T as the output group tool
    participant P as the media center's sound server
    participant F as the media center's datom file
    L->>T: Group, the outputs and their delays
    T->>P: a virtual output, made the default
    T->>F: the group
    T-->>L: Grouped
    loop until both are heard together
        L->>T: Delay, one output and a new time
        T->>P: the new delay, the music still playing
        T->>F: the new delay
        T-->>L: Delayed
    end
```

### Built from, tentative

```mermaid
flowchart TB
    s["the media center's user"] -- "its one session: a kiosk compositor, cage" --> k["Kodi, full screen"]
    g["the group, in PipeWire 1.6.11: a virtual sink made by combine-stream"] -- "one stream for each output, matched by its SinkName" --> d["a delay of its own: the builtin delay of filter-chain"]
    d -- "its Delay (s) control, set while it plays: pw-cli set-param, Props" --> o["the output"]
    g -- "made the default by" --> w["WirePlumber: wpctl set-default"]
```

### Where it is kept

```mermaid
flowchart TB
    f["the media center's datom file: the groups and their delays"] -- "lives outside Nix" --> k["kept across restarts and deploys"]
    s["media-center.target starts"] -- "the tool makes each group again from" --> f
    n["Nix, on a node with a media center"] -- "declares" --> t["its user, its session, the player and the tool, and no delay"]
```

### From the cluster data to CriomOS

```mermaid
flowchart TB
    c["the cluster data: Resident or Auxiliary"] -- "read under the same names by" --> h["Horizon, in Rust: decides"]
    h -- "gives Nix" --> n["two booleans, ready to use"]
    n -- "used as they are by" --> o["CriomOS: it searches no list of capabilities and compares no names"]
```

### What Nix receives, tentative

```json
{
  "node": {
    "behavesAs": { "mediaCenter": true },
    "mediaCenter": { "startsAtBoot": false }
  }
}
```
