---
type: notion
name: types-and-traits-in-one-map
version: 0.1.0
status: proposed
dependencies: [notion:structural-enum:0, notion:ethos-declaration-delimiters:0]
---

```mermaid
flowchart TB
    c["what can clash by name"] -- "is in" --> o["the same map"]
    t["types and traits"] -- "clash" --> o
    o -- "so a trait, among types, has" --> e["an envelope of its own"]
    e -- "is" --> v["one more structural variant of that map"]
    m["the methods a trait asks for"] -- "clash" --> mm["a map, in the trait"]
    o -- "is no longer" --> n["a type definition section"]
```

### The clash that two maps let through: one name, a type and a trait

```library sketch
[]
⦃ Spendable.{ Limit.Integer Spent.Integer } ⦄
⦃ Spendable.[ spend![ Boolean ] ] ⦄
```

### Among types, a bracket is an enum

```library sketch
[]
⦃ Held.[ Lock Free ]
  Spendable.[ spend![ Boolean ] ] ⦄
```

### Refused, in a trait: a method's name stands once

```library sketch
[]
⦃ ⦄
⦃ Spendable.[ spend![ Boolean ] spend![ Integer ] ] ⦄
```
