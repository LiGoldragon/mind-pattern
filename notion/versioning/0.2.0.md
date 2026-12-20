---
type: notion
name: versioning
version: 0.2.0
status: proposed
---

### The three numbers

```mermaid
flowchart LR
    a["any change that leaves the Matrix format alone"] --> r["a new revision"]
    d["its dependencies updated, none of its own code changed"] --> r
    f["a change of the Matrix format"] --> s["a new subversion"]
    w["a complete rewrite"] --> v["a new version"]
```

### A new format

```mermaid
flowchart LR
    s["a new subversion"] -- "carries" --> u["the upgrade from the previous format"]
    u --> o["the old store is upgraded to the new format on open"]
    u -- "where a format cannot be upgraded in code" --> i["its data is migrated by interpretation"]
    n["a Nexus"] -- "is never crippled" --> c["to run on an old format"]
```

### Every change is a new version

```mermaid
flowchart LR
    c["every change to a source"] -- "is" --> n["a new version: the patch number at least"]
    c -- "lands with its number" --> k["in the same commit"]
    k -- "so that" --> b["two builds that differ in any byte differ in number"]
    p["a deployment of software whose number did not change"] -- "is" --> f["a fault"]
    e["each release"] -- "tells the living" --> t["its number and what changed"]
    d["a day"] -- "ships" --> x["one or two revisions"]
```

### A full rewrite

```mermaid
flowchart LR
    w["a full rewrite"] -- "is" --> v["the next version"]
    w -- "is built from" --> a["the vision alone, reusing nothing of the implementation it replaces"]
    w -- "may live in" --> r["the same repository: a branch forked from the root commit, starting empty"]
    r -- "one way of doing it, in Git or Jujutsu alike" --> e["the rule is the empty start, not the tool"]
    w -- "runs" --> m["beside the stable, in a metaflow of its own"]
    m -- "when it has proved itself" --> s["it is switched to"]
```

### While two versions live

```mermaid
flowchart LR
    t["each version"] -- "has" --> o["its own vision module, named by its number"]
    r["the running version"] -- "keeps its number, and goes on taking fixes" --> z["its vision at 0, as vision:flow-nexus:0"]
    w["the rewrite"] -- "is designed in the next" --> n["its vision at 1, as vision:flow-nexus:1"]
    s["the rewrite is the stable"] --> a["the old module is archived"]
```

### One source

```mermaid
flowchart LR
    p["every part of a Nexus: its daemon and its clients"] -- "is built from" --> o["one source at one version"]
    o -- "so that" --> n["none diverges"]
```
