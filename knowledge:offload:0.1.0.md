---
description: A command heavy on processor, memory or disk.
dependencies: []
visibility: legacy-harness
---

It is run on Prometheus, in the code space, which Unison keeps the same on both machines. It is not run on the laptop.

```sh
ssh prometheus.goldragon.criome 'cd ~/Code/repository && cargo test'
```

The repository and the command in that line are examples.

A background waiter follows the exact job it is waiting for, never a name or pattern that can match the waiter itself, and exits when that job exits, whether it succeeds or fails.
