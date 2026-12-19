---
type: notion
name: media-center
version: 0.1.0
status: proposed
dependencies: [vision:media-center:0, notion:datom-script:0]
description: A media center is a capability of a node; an auxiliary one is not started at boot.
---

### A node in the cluster data, its names an example

```datom
{ builder
  OnPremise
  [ RemoteBuilder MediaCenter.Auxiliary ] }
```

### What it does

```mermaid
flowchart TB
    m["a media center"] -- "carries, on the node's outputs" --> s["the sound of whatever plays there: the sound server"]
    m -- "plays on several outputs at once, in sync" --> g["an output group"]
    m -- "Resident" --> b["started at boot, with the user's manager"]
    m -- "Auxiliary" --> e["started when something tells it: a player that connects, or a command by hand"]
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
    participant P as the sound server
    participant F as his datom file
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

### Built from, in PipeWire 1.6.11, tentative

```mermaid
flowchart TB
    g["the group: a virtual sink made by combine-stream"] -- "one stream for each output, matched by its SinkName" --> d["a delay of its own: the builtin delay of filter-chain"]
    d -- "its Delay (s) control, set while it plays: pw-cli set-param, Props" --> o["the output"]
    g -- "made the default by" --> w["WirePlumber: wpctl set-default"]
```

### Where it is kept

```mermaid
flowchart TB
    f["his datom file: the groups and their delays"] -- "lives outside Nix" --> k["kept across restarts and deploys"]
    s["media-center.target starts"] -- "the tool makes each group again from" --> f
    n["Nix, on a node with a media center"] -- "declares" --> t["the tool, and no delay"]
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
