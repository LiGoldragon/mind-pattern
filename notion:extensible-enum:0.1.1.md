---
description: "An enum whose variants are added while the system runs."
dependencies: []
---

An enum whose variants are added while the system runs.

How it is declared and written is Ethos One's, answered to czm2 and unruled by the living: /home/li/primary/flows/b0d998/proposals/openEnum.md. Parentheses declare it, a value is written as any variant, and a datom adds to it. Whether the reader of Ethos zero takes parentheses today is not known, and is the builders' to find.

Two things that answer left to general design, ruled here: the variants are registered while the Nexus runs, and the adding datom is a Configure to the Nexus that holds the type.

```datom
Configure.Domains.[
  EthosOne
  NexusOne
  FlowZero
  CriomOS
  Heartbeat ]
Configured.Domains.[
  EthosOne
  NexusOne
  FlowZero
  CriomOS
  Heartbeat ]
Configure.Roles.[ Research Gather ]
Configured.Roles.[ Research Gather ]
```

```mermaid
flowchart TB
    a["Configure.Domains.[ Loom ]"] -- "to the Nexus that holds the type" --> m["its Matrix: the variants, registered while it runs"]
    m -- "answers" --> c["Configured.Domains.[ Loom ]"]
    v["a value, { Design Loom }"] -- "each word is among the variants" --> k["read into one Rust type, which holds the word and what it carries"]
    v -- "a word was never added" --> r["refused, by that word"]
```

The Rust type is the hack the living allows: the variants are not known when the code is built, so tonight every variant of one enum carries the same type, or nothing. Nothing is rebuilt to add a variant, and none is removed.

## How it is implemented

Ethos Zero 32.3.1 builds it, on branch `extensible-enum-b047bb` of ethos-zero, not yet on main.

The reader takes parentheses: Protos already kept `( … )` as text, and Ethos Zero reads that text as the list a bracket would hold, so an error inside it is located at its own line and column.

```ethos
Library
[]
[ Domain.( System )
  Role.( Direction Design Code Audit Operation )
  Faculty.{ Role Domain } ]
[]
[]
```

It refuses a variant that carries another type than the rest (`Carrying`), an inline payload, a word that is not a capitalized ASCII word, a duplicate, and the word `Added`, which is the generated arm's.

The Rust generated for each extensible enum is the fixed variants and one arm for every word added while it runs:

```rust
pub enum Role { Direction, Design, Code, Audit, Operation, Added(Role_Added) }
pub struct Role_Added { /* the word, and what it carries */ }
impl Extensible for Role { type Carried = (); const FIXED: &'static [&'static str] = &[ /* … */ ]; /* named, variant_name, carried */ }
```

`Role::named(word, carried)` gives the fixed variant for a fixed word and `Added` for any other. Once in each generated file come what every extensible enum shares: the trait `Extensible`, the typed refusal `ExtensibleRefusal`, the word check, and `ExtensibleVariants<E>`, a plain rkyv value the Nexus keeps in its Matrix. Through the trait `ExtensibleRegistering`, its `add` registers a word and refuses a fixed or already added one; its `admits` refuses a value whose word was never added. Nothing removes a word.

Under the `datom` feature a value is read and written as a variant of a closed enum, `Design`, and a faculty's name as its struct of two, `{ Design General }`; reading checks the word's form alone, and the Nexus checks it against its registered variants with `admits`.

The `Configure` that adds variants is declared in the Signal of the Nexus that holds the type, and its handler calls `add`; Ethos Zero generates the types and the registry, not the request.
