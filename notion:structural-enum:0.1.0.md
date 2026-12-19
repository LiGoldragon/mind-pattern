---
type: notion
name: structural-enum
version: 0.1.0
status: integrated
dependencies: []
---

```mermaid
flowchart TB
    e["a structural enum"] -- "says, for each structure it takes" --> t["the type read from it"]
    e -- "is" --> m["a map whose keys are variants"]
```

### The structures: the twelve pairs under their abstract names, and the named

```types sketch
StructuralVariant.[
  Articulated
  Orderly
  Formal
  Ceremonial
  Yielding
  Directional
  Echoing
  Faceted
  Shielded
  Nested
  Glancing
  Enveloping
  Named ]
```

### A structural enum: a map from a structure to the type read from it

```types sketch
StructuralEnum.⦃ StructuralVariant Type ⦄
```

### One, as data: what follows a name in a type declaration

```datom sketch
⦃ Articulated.Struct
  Orderly.Enum
  Formal.Vector
  Ceremonial.Map
  Yielding.OpenEnum
  Named.Name ⦄
```
