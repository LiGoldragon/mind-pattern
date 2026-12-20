---
type: notion
name: message-nexus
version: 0.2.0
status: proposed
dependencies: [notion:nexus:1, notion:translator:0, notion:capsule-nexus:1, notion:codex-harness-nexus:1, notion:loom:0]
description: The Message Nexus, changed from 0.1.0 on the design questions of audit 2pvz. Its outputs stand in ethos-signal's order. A thread's name comes typed from the Capsule and the Codex Harness Nexus, so NameRead is gone and the emission is Mint alone. Meta answers Unconfigured. A name two threads hold is Ambiguous. An id is four characters. Its Signal stands in a crate of its own. Whether it carries every message between threads is still before him, and is drawn here as 0.1.0 drew it. The process is left aside; the logic between the signal and the matrix is written by hand. Message, which the Capsule and the Codex Harness Nexus import, is declared here.
---

### Around it

```mermaid
flowchart TB
    t["a thread, or the living by hand: the message command, or an MCP tool, one datom"] -- "every message between threads" --> n["the Message Nexus"]
    n -- "to a Claude thread: Prompt, to its pane" --> c["the Capsule Nexus"]
    n -- "to a Codex thread: Send, to its session" --> x["the Codex Harness Nexus"]
    c -- "its translator" --> h["herdr"]
    x -- "its translator" --> k["Codex's own socket"]
    n -. "never calls" .-> l["the Loom"]
```

### By hand

```sh
message List
Listed.[
  { Loom Spiritual.Higher }
  { Cosmology Spiritual.Higher } ]
message 'Send.{
  { Cosmology Spiritual.Higher }
  { Loom Spiritual.Higher }
  Question.«Which piece is next?» }'
Sent.k7Ph
message 'Send.{
  { Loom Spiritual.Higher }
  { Cosmology Spiritual.Higher }
  Result.{ k7Ph «The codec.» } }'
Sent.k7Ph
message 'Send.{
  { Loom Spiritual.Higher }
  { Ethos Spiritual.Higher }
  Notice.«The fix is landed.» }'
Down.{ Ethos Spiritual.Higher }
```

### A message

```mermaid
flowchart LR
    s["Send: the sender's own name, the receiver's, a request"] -- "reaches the receiver as" --> m["the kind, then the sender, an id, the text"]
    k["each kind but Result"] -- "is given its id by" --> n["the Nexus"]
    r["a Result"] -- "carries, as its id" --> a["the id of the request it answers"]
```

```datom
Question.{
  { Cosmology Spiritual.Higher }
  k7Ph
  «Which piece is next?» }
Result.{
  { Loom Spiritual.Higher }
  k7Ph
  «The codec.» }
```

| Kind | For the receiver |
|---|---|
| `Order` | to act on |
| `Question` | to answer, with a `Result` |
| `Verbatim` | his words, as they were spoken |
| `Paraphrased` | his words, rearranged to be clear, in the same voice |
| `Notice` | to know |
| `Result` | the answer to the request whose id it names |

### Signal

```ethos
Signal
[ :nexus:[ Unobserved ]
  :loom:[ ThreadName ] ]
[ Send.{ Sender Receiver Request }
  List ]
[ Sent.RequestId
  Listed.⟦ThreadName⟧
  Down.Receiver
  Ambiguous.Receiver
  Refused.Integer
  Unobserved ]
[ Sender.ThreadName
  Receiver.ThreadName
  RequestId.String
  Request.[
    Order.String
    Question.String
    Verbatim.String
    Paraphrased.String
    Notice.String
    Result.{ RequestId String } ]
  Letter.{ Sender RequestId String }
  Message.[
    Order.Letter
    Question.Letter
    Verbatim.Letter
    Paraphrased.Letter
    Notice.Letter
    Result.Letter ] ]
```

### Its Signal, in a crate of its own

```mermaid
flowchart LR
    s["its Signal: one crate, message"] -- "brought in, for Message" --> c["the Capsule's contract"]
    c -- "brought in, for Session" --> r["its meta and its Matrix: a second crate"]
    s -- "Input and Output bear, where they are declared, what the translator needs of them" --> n["no type made to carry them"]
```

### The threads running now

```mermaid
flowchart TB
    g["List, or Send"] -- "List, for each Herdr session configured" --> c["the Capsule Nexus"]
    g -- "List" --> x["the Codex Harness Nexus"]
    c -- "each pane running Claude, its thread's name Some" --> t["the threads running now: each name, with its pane or its session"]
    c -- "a pane with no name" --> o["left out"]
    x -- "each session Up, with its thread's name" --> t
    x -- "a session Down" --> o
    d["a nexus that does not answer"] -- "leaves out" --> s["only its own threads"]
    t -- "List" --> l["Listed: the names alone, one held twice written twice"]
    t -. "not kept" .-> m["the Matrix"]
```

### A Send

```mermaid
flowchart TB
    s["Send"] --> g["the threads running now"]
    g -- "no thread of that name" --> d["Down: nothing is kept"]
    g -- "two threads of that name" --> am["Ambiguous: nothing is minted, nothing sent"]
    g -- "the one thread of that name, any kind but Result" --> i["Mint: its id, four characters, the letters of both cases and the digits"]
    g -- "the one thread of that name, a Result: the id it carries" --> m["the Message"]
    i --> m
    m -- "a Claude thread" --> p["the Capsule's Prompt, to its pane"]
    m -- "a Codex thread" --> x["the Codex Harness Nexus's Send, to its session"]
    p & x -- "taken" --> st["Sent: the id"]
    p & x -- "refused" --> rf["Refused, with the code it gave"]
    i -- "Unminted" --> rf
    p & x -- "no outcome seen" --> uo["Unobserved"]
    x -- "Down, or Unknown" --> d
```

### Meta signal

```ethos
Signal
[ :capsule:signal:[ Session ] ]
[ Configure.⟦Session⟧ ]
[ Configured.⟦Session⟧
  Unconfigured ]
[]
```

```sh
message-meta 'Configure.[ main ]'
Configured.[ main ]
message-meta 'Configure.[ main main ]'
Unconfigured
```

### Matrix

```ethos
Matrix
[ :capsule:signal:[ Session ] ]
[ Configuration.{ ⟦Session⟧ } ]
[]
[]
[]
```

```mermaid
flowchart LR
    f["the configuration file: the Herdr sessions"] -- "read at the start" --> c["Configuration"]
    n["no file"] -- "no session: the Codex threads alone" --> c
    m["Configure, on meta"] -- "replaces the sessions, in the file and then in the Configuration: Configured" --> c
    m -- "the file cannot be written" --> u["Unconfigured: nothing changed"]
    m -- "a session named twice" --> u
```

### Emission

```ethos
Emission
[ signal:[ RequestId ] ]
[ Mint ]
[ Minting.[
    Minted.RequestId
    Unminted.Integer ] ]
[]
```

### Through the translator

```mermaid
flowchart LR
    c["the message command, or an MCP server"] <-- "datom" --> t["the Message translator"]
    t <-- "signal" --> n["the Message Nexus: no string logic"]
    s["a request's text"] -- "passes through, unworked" --> n
    n -- "the Message, as signal" --> u["the Capsule Nexus, or the Codex Harness Nexus"]
    u -- "its translator writes the Message as its datom" --> w["a pane, or a Codex turn"]
```
