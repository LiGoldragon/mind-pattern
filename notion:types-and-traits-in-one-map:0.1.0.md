---
type: notion
name: types-and-traits-in-one-map
version: 0.1.0
status: proposed
dependencies: [vision:named-in-a-map:0, vision:structural-variant:0, vision:ethos-delimiters:1]
---

```mermaid
flowchart TB
    c["what can clash by name"] -- "is in" --> o["the same map"]
    t["types and traits"] -- "clash" --> o
    o -- "so a trait, among types, needs" --> e["an envelope of its own"]
    e -- "is" --> v["one more structural variant of that map"]
    m["the methods a trait asks for"] -- "clash" --> mm["a map, in the trait"]
    o -- "no longer" --> n["a type definition section"]
    w["maybe"] --> w1["a type specification: traits, a kind of property of types"]
    w --> w2["traits, a kind of abstract object of their own: a quality type"]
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

### In one map: `⟨ ⟩` stands here for the trait's envelope, which is not chosen

```library sketch
[]
⦃ ReaderBudget.{ Limit.Integer Spent.Integer }
  Spendable.⟨ spend![ Boolean ] ⟩ ⦄
⦃ ReaderBudget.[ Spendable ] ⦄
```

### Refused, in one map: a key stands once

```library sketch
[]
⦃ Spendable.{ Limit.Integer Spent.Integer }
  Spendable.⟨ spend![ Boolean ] ⟩ ⦄
```

### Refused, in a trait: a method's name stands once

```library sketch
[]
⦃ Spendable.⟨ spend![ Boolean ] spend![ Integer ] ⟩ ⦄
```
