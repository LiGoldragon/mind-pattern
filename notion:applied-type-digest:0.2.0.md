---
type: notion
name: applied-type-digest
version: 0.2.0
status: proposed
dependencies: [notion:ethos-digest:0, notion:nexus:1]
---

```mermaid
flowchart LR
    d["a declaration: Metadata.ConfigurationState<Settings>"] -- "names, in the order written" --> h["ConfigurationState"]
    d -- "names" --> a["Settings"]
    h -- "its own digest: of its declaration, the same whatever it is given" --> m["the digest of Metadata"]
    a -- "its own digest" --> m
    b["a head built in, or of a layer below signal: Option, Result"] -- "its name, in the print" --> m
```

### The head of a type given arguments

| the head | gives |
|---|---|
| declared in Ethos, here or in another file | its digest, before its arguments' |
| written by hand | its digest, borne by hand, before its arguments'; bearing none, no build |
| built in, or of a layer below signal | its name in the print |

### Why the head enters: a signal file begins with the digest of the type it holds

```mermaid
flowchart LR
    f["ConfigurationState gains a field"] --> o["a Matrix written before"]
    o -- "the head's digest in the Matrix's" --> r["refused: the Nexus does not start"]
    o -- "the head's name alone" --> x["read as the new type"]
```

### What a generic head bears: a fixed digest, of its own declaration

| | fixed, of its own declaration | its arguments composed inside it |
|---|---|---|
| made where it is declared, as every digest is | yes | no: the argument is known only where it is given |
| the rule for the type that gives it arguments | none of its own: every name written gives its digest | one more: the arguments of such a head are not taken in a second time |

### The probe's Matrix

```ethos
Matrix
[ :nexus:[ ConfigurationState ] ]
[ Metadata.ConfigurationState<Settings>
  Other.{ ConfigurationState<Settings> String } ]
[]
[]
[ Settings.Option<Count>
  Count.Integer ]
```

### The Rust wanted from it: the head, then its argument

```rust
impl ::signal::Contracted for Metadata {
    const CONTRACT_DIGEST: ::signal::ContractDigest = ::signal::Handshake::composed(
        ::signal::ContractDigest(-8416179140285545503i64),
        &[<ConfigurationState<Settings> as ::signal::Contracted>::CONTRACT_DIGEST,
          <Settings as ::signal::Contracted>::CONTRACT_DIGEST],
    );
}
```

### A digest borne by hand

```mermaid
flowchart LR
    h["a type written by hand"] -- "bears the digest of" --> s["a written source: its declaration, in the form a generated one is digested in, the one type of a Library"]
    n["a bare number"] -. "never" .-> s
    s -- "the hand keeps it true to the type" --> k["nothing proves it"]
    g["a generic head, by hand"] -- "its digest fixed" --> k
    t["a hand digest that takes its argument in"] --> w["the argument enters twice: both peers still agree"]
```

### What `ConfigurationState` bears, by hand: no bound on its argument, nothing of it inside, a source in place of a number

```rust
impl<C> ::signal::Contracted for ConfigurationState<C> {
    const CONTRACT_DIGEST: ::signal::ContractDigest =
        ::signal::Handshake::of_source("Library\n[]\n[ ConfigurationState<Configuration>.{ Configuration Boolean } ]\n").contract_digest;
}
```

### Refused: a bare number

```rust
impl<C: ::signal::Contracted> ::signal::Contracted for ConfigurationState<C> {
    const CONTRACT_DIGEST: ::signal::ContractDigest = ::signal::ContractDigest(4275031977285621107i64);
}
```
