---
type: notion
name: nexus-meta
edition: "{ Nexus First Main }"
version: 0.1.0
status: proposed
dependencies: [notion:nexus:2]
---

### One datom to the CLI, one value to the meta CLI

```sh
source 'Track.{ https://example.org/ethos.git main }'
source-meta 'Configure.Git./example/bin/git'
```

### A value set on meta

```mermaid
sequenceDiagram
    participant M as the meta CLI
    participant N as the Nexus
    participant T as the translator
    M->>N: Configure.Git, on meta
    Note over N: in the Matrix
    N->>T: Resolve, Git inside
    Note over T: nothing kept
```
