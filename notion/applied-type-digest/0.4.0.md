---
type: notion
name: applied-type-digest
version: 0.4.0
status: proposed
dependencies: [notion:ethos-digest:0, notion:nexus:1]
---

```mermaid
flowchart LR
    t["a type given arguments: ConfigurationState<Settings>"] -- "is a type, and bears" --> d["one digest: its head's declaration, with its arguments' digests inside"]
    d -- "made once, by the head" --> o["the same wherever it is named"]
    n["a declaration that names it: Metadata"] -- "takes in" --> d
    c["a contract it is the Input of: MetaQuery<Input Output>"] -- "its greeting takes in" --> d
    b["a head built in, or of a layer below signal: Option"] -- "its name in the print, its arguments taken in by the declaration" --> n
    r["a type that reaches itself through a hand-written head"] -- "refused, where the file is read" --> x["at the reference"]
```

### The head of a type given arguments

| the head | gives |
|---|---|
| declared in Ethos, here or in another file | one digest, its arguments' inside |
| written by hand | one digest, its arguments' inside, borne by hand; bearing none, no build |
| built in, or of a layer below signal | its name in the print; the declaration takes in its arguments |

### Why the head enters: a signal file begins with the digest of the type it holds

```mermaid
flowchart LR
    f["ConfigurationState gains a field"] --> o["a Matrix written before"]
    o -- "the head's digest in the Matrix's" --> r["refused: the Nexus does not start"]
    o -- "the head's name alone" --> x["read as the new type"]
```

### Why its arguments are inside

| | the arguments inside the head's digest | the head alone, the arguments taken in by whoever names it |
|---|---|---|
| the digest of `ConfigurationState<Settings>`, asked of the type | says the whole type | says the head, whatever it is given |
| the composing | written once, in the head | written again by each that names it: a declaration, a greeting, a signal file |
| at the top of a contract | signal's own rule holds: Input's digest, then Output's | a greeting written by hand, for that contract |
| a type the head holds through its argument, that nobody writes | the head takes it in | uncovered |
| a type that reaches itself through the head | refused | builds |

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

### The Rust wanted from it: the type given its argument, once

```rust
impl ::signal::Contracted for Metadata {
    const CONTRACT_DIGEST: ::signal::ContractDigest = ::signal::Handshake::composed(
        ::signal::ContractDigest(-8416179140285545503i64),
        &[<ConfigurationState<Settings> as ::signal::Contracted>::CONTRACT_DIGEST],
    );
}
```

### Not wanted, and no fault: as Ethos Zero 52.0.5 writes it, the argument a second time, both peers still agreeing

```rust
        &[<ConfigurationState<Settings> as ::signal::Contracted>::CONTRACT_DIGEST,
          <Settings as ::signal::Contracted>::CONTRACT_DIGEST],
```

### A digest borne by hand

```mermaid
flowchart LR
    h["a type written by hand"] -- "bears the digest of" --> s["a written source: its declaration, in the form a generated one is digested in, the one type of a Library"]
    n["a bare number"] -. "never" .-> s
    s -- "the hand keeps it true to the type" --> k["nothing proves it"]
    g["a generic head, by hand"] -- "composes into it" --> a["the digest of each type its source names, and of each argument it writes on the wire"]
    p["a parameter that writes nothing: a phantom"] -. "enters nothing" .-> a
```

### What `ConfigurationState` bears, by hand

```rust
impl<C: ::signal::Contracted> ::signal::Contracted for ConfigurationState<C> {
    const CONTRACT_DIGEST: ::signal::ContractDigest = ::signal::Handshake::composed(
        ::signal::Handshake::of_source("Library\n[]\n[ ConfigurationState<Configuration>.{ Configuration Boolean } ]\n").contract_digest,
        &[C::CONTRACT_DIGEST],
    );
}
```

### At the top of a contract: the Input and the Output of every Nexus's meta, each with what its source names inside

```rust sketch
impl<Input: Contracted, Output> Contracted for MetaQuery<Input, Output> {
    const CONTRACT_DIGEST: ContractDigest = Handshake::composed(
        Handshake::of_source("Library\n[]\n[ MetaQuery<Input>.[ Listening Input ] ]\n").contract_digest,
        &[<Listening as Contracted>::CONTRACT_DIGEST, Input::CONTRACT_DIGEST],
    );
}
impl<Input: Contracted, Output: Contracted> Greeting for MetaQuery<Input, Output> {
    const GREETING: ContractDigest = Handshake::composed(
        <Self as Contracted>::CONTRACT_DIGEST,
        &[<MetaResponse<Output> as Contracted>::CONTRACT_DIGEST],
    );
}
```

### Through a hand-written head, a type cannot reach itself

```mermaid
flowchart LR
    c["Chain's digest"] -- "takes in" --> k["Kept<Chain>'s"]
    k -- "the hand enters its argument, always: it cannot name it" --> c
    g["a generated type, inside itself"] -- "is named, not entered again" --> o["closed by the generator"]
    c --> r["nothing closes it: refused where the file is read, at the reference, never left to Rust"]
```

### Refused, where the file is read

```ethos
Library
[ :crate:handwritten:[ Kept ] ]
[ Chain.{ Option<Kept<Chain>> Tally }
  Tally.Integer ]
```

### Refused: the head alone, whatever it is given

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
