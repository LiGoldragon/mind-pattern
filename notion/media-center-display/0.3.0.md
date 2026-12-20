---
type: notion
name: media-center-display
version: 0.3.0
status: proposed
---

### Where it shows

```mermaid
flowchart TB
    p["a display plugged in"] -- "the kernel's event, nothing polled" --> n["the media center shows on it: the newest display, alone"]
    u["that display unplugged"] --> b["it shows again on the one plugged in before"]
    z["no display at all"] --> w["it waits for one: nothing ends, nothing restarts"]
```

### Built from

```mermaid
flowchart TB
    c["cage, -m last"] --> k["Kodi on Wayland, full screen"]
```
