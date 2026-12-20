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
    participant T as the translator
    participant N as the Nexus
    Note over M,N: never the meta CLI to the Nexus directly
    M->>T: Configure.Git, a datom
    T->>N: Configure.Git, on meta
    Note over N: in the Matrix
    N-->>T: Configured.Git
    T-->>M: Configured.Git, a datom
    N->>T: Resolve, Git inside
    Note over T: nothing kept
```
