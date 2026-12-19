---
type: notion
name: media-center
version: 0.8.0
status: proposed
dependencies: [notion:media-center-display:0]
---

### A variant of NodeCapability

```ethos
Types
[ MediaCenterStart.[
    Resident
    Auxiliary ]
  MediaCenter.{
    MediaCenterStart
    MediaCenterDisplay } ]
```

```ethos
NodeCapability.[
  MediaCenter ]
```

### A full-screen media center, and nothing else

```mermaid
flowchart TB
    m["a media center"] -- "is" --> f["a full-screen media center: the screen and the sound, its own player"]
    m -- "is not" --> d["an application on a desktop"]
    m -- "runs as" --> u["a user of its own, apart from every other user of the node"]
    u -- "plays" --> p["its media, in a directory of its own"]
    u -- "exposes" --> o["the media center alone: no desktop, no shell, no other UI"]
    u -- "reaches" --> n["no other user's Home: sandboxed"]
```

### Main or auxiliary

```mermaid
flowchart TB
    c{"its MediaCenterStart, in the cluster data"} -- "Resident: its main function" --> r["started at boot, and on the screen from then on"]
    c -- "Auxiliary: beside what the node does" --> a["not started at boot: started by hand, and stopped by hand"]
    a -- "while it runs" --> o["it exposes the media center alone, as a Resident one does"]
```

### Built from

```mermaid
flowchart TB
    s["the media center's user"] -- "its one session: the compositor its MediaCenterDisplay asks for" --> k["Kodi, full screen"]
```

### What Nix declares

```mermaid
flowchart TB
    n["Nix, on a node with a media center"] -- "declares" --> t["its user, its session and the player"]
```
