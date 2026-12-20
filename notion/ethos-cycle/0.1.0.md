---
type: notion
name: ethos-cycle
version: 0.1.0
status: integrated
description: Types that reach each other stand in one file.
---

```mermaid
flowchart LR
    c["types that reach each other"] -- "stand in" --> o["one file"]
    o --> b["where the cycle is seen whole, and closed"]
    x["reaching each other across two files"] --> r["refused, when the files are read together"]
```

### In one file

```ethos
Library
[]
[ Alpha.{ Option<Beta> }
  Beta.{ ⟦ Alpha ⟧ } ]
```

### Refused: `alpha.ethos`, beside `beta.ethos`

```ethos
Library
[ beta:[ Beta ] ]
[ Alpha.{ Option<Beta> } ]
```

```ethos
Library
[ alpha:[ Alpha ] ]
[ Beta.{ ⟦ Alpha ⟧ } ]
```
