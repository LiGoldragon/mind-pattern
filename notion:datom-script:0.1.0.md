---
type: notion
name: datom-script
version: 0.1.0
status: proposed
description: A tool that takes one datom, answers one, and keeps nothing running.
---

### A datom script

```mermaid
flowchart TB
    c["a caller: the living, a thread, a unit"] -- "one call, its argument one datom: a request" --> t["a datom script"]
    t -- "one datom: a reply, or Refused and why" --> c
    t -- "keeps nothing running: what lasts is in" --> s["what it acts on, or a datom file"]
    t -- "declares its requests and replies as" --> g["a Signal, in Ethos, as a Nexus does"]
```

### Beside a Nexus

```mermaid
kanban
  script[A datom script]
    s1[one call, then gone]
    s2[a program Nix declares, no unit]
  nexus[A Nexus]
    n1[runs, one unit per version]
    n2[holds state in its Matrix between requests]
```

### A call, its names an example

```sh
output-group 'Delay.{ together hdmi 200 }'
```

```datom
Delayed.{ together hdmi 200 }
```
