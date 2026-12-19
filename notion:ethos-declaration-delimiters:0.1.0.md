---
type: notion
name: ethos-declaration-delimiters
version: 0.1.0
status: integrated
---

```mermaid
flowchart TB
    i["an incongruity"] --> v["a vector declaration uses another delimiter than a vector"]
    v -- "probably because" --> e["a vector, in a type declaration, shows an enum declaring its variants"]
    i --> p["a map declaration has no delimiter other than a map's"]
    p -- "though" --> q["in a type declaration, no map is ever met"]
    w["maybe"] --> w1["a map declaration: the white curly brace; an actual map: the curly brace that is not white"]
    w --> w2["a struct declaration: the parenthesis, which is not taken"]
    f["function bodies, at some point"] --> g["may need more delimiters, to mean more things"]
    g -- "a limit more cognitive than technical" --> c["where a delimiter appears tells what it is for"]
    l["the language"] --> s["specced out fully, maybe now"]
```

### A vector, declared with one pair and written with another

```types
Topics.⟦Topic⟧
```

```datom
[ ethos datom nexus ]
```

### An enum, declared by showing its variants

```types
Held.[ Lock Free ]
```

### A map, declared and written with one pair

```types
Locks.⦃ LockName LockId ⦄
```

```datom
⦃ build.42 deploy.43 ⦄
```

### The maybe

```types sketch
Locks.⦃ LockName LockId ⦄
Lock.( LockId LockName )
```

```datom sketch
{ build.42 deploy.43 }
```
