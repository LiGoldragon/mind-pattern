---
type: notion
name: media-center-display
version: 0.1.0
status: proposed
dependencies: [vision:media-center:0]
---

### Where it shows

```mermaid
flowchart TB
    p["a display plugged in"] -- "the kernel's event, nothing polled" --> n["the media center shows on it: the newest display"]
    u["that display unplugged"] --> b["it shows again on the one plugged in before"]
    z["no display at all"] --> w["it waits for one: nothing ends, nothing restarts"]
```

### Several displays

```ethos
MediaCenterDisplay.[
  Newest
  Mirrored ]
```

```mermaid
flowchart TB
    d{"its MediaCenterDisplay, in the cluster data"} -- "Newest" --> n["the newest display alone; the others dark"]
    d -- "Mirrored" --> m["the same picture on every display plugged in"]
```

### The TV

```mermaid
flowchart TB
    s["the media center starts"] -- "over HDMI-CEC" --> t["the TV turns on and switches to the media center"]
    o["the TV switched off"] --> p["playback pauses; the node stays up"]
    c["a CEC adapter, a part of the node in the cluster data"] -- "where there is one" --> s
    c -- "where there is none" --> x["nothing of CEC"]
```

### In the cluster data

```ethos
Types
[ MediaCenterStart.[
    Resident
    Auxiliary ]
  MediaCenterDisplay.[
    Newest
    Mirrored ]
  MediaCenter.{
    MediaCenterStart
    MediaCenterDisplay } ]
```

### Built from

```mermaid
flowchart TB
    n["Newest"] --> c["cage, -m last, with Kodi on Wayland"]
    m["Mirrored"] --> f["Wayfire, each output in mode mirror, with Kodi full screen"]
    v["either"] -- "its own unit, on the VT Horizon gives it: the NixOS cage module holds tty1 alone" --> u["started as the media center's user"]
    k["Kodi's display and CEC settings"] -- "declared by Nix" --> w["written fresh before each start, since Kodi writes them back"]
    t["CEC"] --> a["a Pulse-Eight USB adapter: an ordinary PC drives no CEC pin of its own"]
```
