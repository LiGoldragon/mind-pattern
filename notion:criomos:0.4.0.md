---
type: notion
name: criomos
version: 0.4.0
status: proposed
dependencies: [vision:nix-builds:0]
---

### CriomOS

CriomOS is a declarative operating system: every host is built from its declaration.

A problem in CriomOS is fixed in CriomOS by a proper fix and a proper deploy.
Every hotfix in place is removed and replaced by that fix.

CriomOS is made more modular; an anatomy of it shows what should be taken out. What CriomOS and CriomOS-home share lives in criomos-core, which supersedes CriomOS-lib and exports the namespaces both use.

### Everything is declarative

```mermaid
flowchart TB
    w["what a host and each of its users have, their packages among it"] -- "all of it" --> d["declared"]
    w -- "none of it" --> s["state, even state kept through Nix: a profile that a command changes"]
    b["an activation, a boot"] -- "runs" --> n["no Nix command that builds or changes anything: a build belongs before activation, never after"]
    n -- "the code for one, and every workaround around one" --> g["gone for good"]
    hm["Home Manager's own checks at its activation: nix-build of an empty expression, nix-env -q"] -- "his word: it is okay" --> k["they stay: Home Manager is not patched"]
    h["a package or a unit put on a host by hand"] -- "is" --> t["taken out"]
```

### Gone from CriomOS

```mermaid
flowchart TB
    x["DroidCam, and the ALSA Loopback nodes in WirePlumber"] -- "on every host" --> g["gone: no gate, no option to enable them, no trace of them"]
```

### Nix code

Every store path in Nix code is the output of evaluating a package, a flake input or an option.

### What Nix declares

Nix sets up the host and the user: programs, units, keys. Cluster data is the data that sets the hosts and the users up. Nix holds no running state: the owner's working state, the metaflow definitions, the flows and their queues, lives in a Nexus's Matrix and in his datom files, outside Nix. Every running version of a Nexus is declared, one unit per version, and every stateful transition between versions is made outside Nix, by signal.

```mermaid
flowchart TB
    n["Nix"] -- "declares" --> h["the host and the user: programs, units, keys"]
    n -- "declares, one unit per version" --> u["every running version of a Nexus"]
    s["the owner's working state: definitions, flows, queues"] -- "lives outside Nix, in" --> m["a Nexus's Matrix and his datom files"]
    u -- "the transition between versions, by signal" --> m
```

### Hardware

```mermaid
flowchart TB
    h["CriomOS has a hardware type"] -- "so that" --> s["several kinds of hardware are supported: the Librem 5 Linux smartphone among them"]
    h -- "a module" --> g["may be gated on it"]
```

```mermaid
flowchart TB
    c["a computer, in the cluster data"] -- "its model is known" --> t["the model table gives its processor architecture, and everything else"]
    c -- "its model is not known" --> m["what is known of it is set: its processor architecture, at least"]
    m -- "after it boots" --> s["its hardware is scanned: by what tool, and how, is to be determined"]
    s -- "what the scan finds" --> k["becomes what is known of it: it is not scanned again"]
```

```mermaid
flowchart TB
    w["what a computer is: a variant of the interface style"] -- "the formats" --> v["handheld, laptop, paper-size tablet, large tablet"]
    w -- "each" --> d["in high or low pixel density"]
    w -- "written as" --> s["a vector of things, or sections: audio, visual, interface, other interfaces not yet named"]
```

```mermaid
flowchart TB
    x["a fix that only some hardware needs"] -- "in the cluster data" --> a["the chip or part that makes it necessary, on the computers that have it"]
    x -- "in the data Lojix generates for the one node being built" --> b["a boolean"]
    x -- "in CriomOS" --> f["the fix itself, gated on that boolean"]
    x -- "between the first two: by processor, model, and the variant of the model" --> l["a library that looks up the list of hardware, and answers whether the node needs the fix"]
```

#### Battery care

Battery care is a capability of a laptop node, declared in the cluster data with its values. The battery is held between two levels while the charger is connected. When a charge begins and the last full charge is older than the configured days, that charge goes to full; when the battery reports full, the node discharges it back to the limit with the charger still connected, and holds it there again. Where the hardware cannot discharge while connected, the node returns to holding and the level falls when the charger is next away.

The levels are written again, and read back, at every boot, every resume from any sleep and every connection of the charger. When the service stops, and again when it starts, it returns the battery to charging as the firmware does by itself.

In BatteryCare, charging resumes below Resume and stops at Limit, and a charge goes to full when the last full charge is older than FullEvery; a Phase is Holding between Resume and Limit, Calibrating while this charge goes to full, and Returning once full is reached, discharging to Limit with the charger connected.

```ethos
Library
[]
[ Percent.Integer
  Days.Integer
  BatteryCare.{
    Resume.Percent
    Limit.Percent
    FullEvery.Days }
  Phase.[ Holding Calibrating Returning ] ]
[]
[]
```

```mermaid
flowchart TB
    h["Holding: between Resume and Limit"] -- "a charge begins, the last full charge older than FullEvery" --> c["Calibrating: this charge goes to full"]
    c -- "the battery reports full" --> r["Returning: discharging, charger connected"]
    r -- "the level reaches Limit" --> h
    e["boot, resume, charger connected"] -- "writes the levels again, and reads them back" --> h
```

### Services

A new service lives in CriomOS.
A service is updated by bringing it up at its latest version.

The remote builder serves its store as the cluster's binary cache, a capability of that node declared in the cluster data; every other host substitutes from it first, and compiles nothing the builder holds.

### Between events the operating system is silent

CriomOS has no polling of any kind: no timer, no periodic job, no loop that looks. A service acts when something it listens to tells it: a path unit, a socket, a hook, a word from the kernel or from a Nexus. A writer who needs an event he cannot reach brings the need to Psyche, who finds the event; between events the operating system is silent.

### Starting and stopping

```mermaid
flowchart TB
    b["a host's boot"] -- "waits on nothing beyond the host" --> o["not the internet, not another host"]
    f["what a service would fetch to start"] -- "is" --> d["declared instead"]
    s["a service, the system's or a user's"] -- "starts on the event that what it needs is there" --> e["not at a time that an ordering or a session picks"]
    r["a restart, a retry or a timeout standing in for that event"] --> x["there is none"]
    p["a running process"] -- "keeps what lasts as it goes" --> q["told to stop, it ends at once: no shutdown waits on it"]
```

### The desktop

```mermaid
flowchart TB
    d["the desktop"] -- "shows" --> a["what he asked for"]
    d -- "runs without" --> t["a tray of applet icons, the network applet among them"]
    p["an application that would place an icon there"] -- "has the icon turned off in" --> s["its own settings, where it has the setting"]
```

The desktop shows what he asked for. It runs without a tray of applet icons, the old style of notification icon: the network applet is not run, and an application that would place an icon there has it turned off in its own settings, where it has the setting.

#### The Listener's keys

| key | the signal it sends to the Listener |
|---|---|
| Mod+C | `Begin` |
| Mod+V | `End` |
| Mod+Z | `Cancel` |
| Mod+Alt+V | `Recall` |

#### The Listener in the bar

```mermaid
flowchart TB
    l["the Listener's Level"] --> bars["its bars: the decibel levels of this instant, in a rounded oval, nothing scrolling, no text"]
    j["the Listener's Subscribed"] --> col["their colour: one for each state of the job"]
```

#### The Listener's history

```mermaid
flowchart TB
    h["the Listener's History query"] -- "read by" --> d["the desktop"]
    d -- "shows him, in a picker of the kind dmenu was: fuzzel" --> l["all of his past transcriptions"]
    l -- "a heard one" --> t["its text"]
    l -- "a failed one" --> f["a placeholder: failed transcription"]
    f -- "he chooses it" --> r["the Listener's Retranscribe, with its JobId: heard again"]
    r -- "as the Listener's delivery says" --> p["its text, pasted or copied to the clipboard"]
```
