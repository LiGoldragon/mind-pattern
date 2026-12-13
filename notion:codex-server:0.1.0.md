---
description: "One value of a thread's definition, taken at its refresh."
dependencies: []
---

One value of a thread's definition, taken at its refresh.

```mermaid
flowchart TB
    a["Amend: this thread's Codex server"] -- "kept in" --> d["its definition; unset, the default server"]
    d -- "at its next refresh" --> n["a fresh thread on that server, from its handover"]
    n -- "to go back: the same Amend, the other server, a refresh" --> d
```

Both servers stay up, and no thread is moved while it is awake. The proof is one disposable thread moved there and back, its first turn finished on each side with its modules and its flow tool. What it rests on: /home/li/primary/flows/8c0025/tonights-codex-switch.md.
