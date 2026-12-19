---
type: notion
name: message-nexus
version: 0.1.0
status: integrated
dependencies: [vision:nexus:1, notion:translator:0, notion:capsule-nexus:1, notion:codex-harness-nexus:1, notion:loom:0]
description: The process is left aside; the logic between the signal and the matrix is written by hand. Message, which the Capsule and the Codex Harness Nexus import, is declared here.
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
  Down.Receiver
  Refused.Integer
  Listed.⟦ThreadName⟧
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

### The threads running now

```mermaid
flowchart TB
    g["List, or Send"] -- "List, for each Herdr session configured" --> c["the Capsule Nexus"]
    g -- "List" --> x["the Codex Harness Nexus"]
    c -- "each pane running Claude, and its label" --> r["NameRead: the translator reads the label as a ThreadName"]
    x -- "each session Up, and its label" --> r
    r -- "Read" --> t["the threads running now: each name, with its pane or its session"]
    r -- "Unread" --> o["left out"]
    d["a nexus that does not answer"] -- "leaves out" --> s["only its own threads"]
    t -- "List" --> l["Listed: the names alone"]
    t -. "not kept" .-> m["the Matrix"]
```

### A Send

```mermaid
flowchart TB
    s["Send"] --> g["the threads running now"]
    g -- "no thread of that name" --> d["Down: nothing is kept"]
    g -- "the thread of that name" --> i["Mint: its id, the letters case-sensitive"]
    i --> m["the Message"]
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
[ Configured.⟦Session⟧ ]
[]
```

```sh
message-meta 'Configure.[ main ]'
Configured.[ main ]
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
    m["Configure, on meta"] -- "replaces the sessions" --> c
```

### Emission

```ethos
Emission
[ :loom:[ ThreadName ]
  :capsule:signal:[ Label ]
  signal:[ RequestId ] ]
[ NameRead.Label
  Mint ]
[ Reading.[
    Read.ThreadName
    Unread ]
  Minting.[
    Minted.RequestId
    Unminted.Integer ] ]
[]
```

### Through the translator

```mermaid
flowchart LR
    c["the message command, or an MCP server"] <-- "datom" --> t["the Message translator"]
    t <-- "signal" --> n["the Message Nexus: no string logic"]
    s["a request's text, a label"] -- "passes through, unworked" --> n
    n -- "the Message, as signal" --> u["the Capsule Nexus, or the Codex Harness Nexus"]
    u -- "its translator writes the Message as its datom" --> w["a pane, or a Codex turn"]
```
