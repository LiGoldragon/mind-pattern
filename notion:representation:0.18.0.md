---
type: notion
name: representation
version: 0.18.0
status: proposed
roles: [Design, Exchange]
dependencies: [intent:context-kinds:1, vision:edition:0]
---

### What is one

```mermaid
mindmap
  root((a representation))
    Subject
      one
      its name
    Type
      one
      figured out
      may change
    File
      flat
      name-version.md
      stays
    Body
      visual
      nothing twice
    Description
      a subtitle
      one sentence at most
```

### Until integrated

```mermaid
stateDiagram-v2
    direction LR
    state "a representation" as r
    state "a context module" as m
    [*] --> r
    r --> m: integrated
```

### Made of

```ethos sketch
Types
[ Type.Kind
  Version.Integer
  Subversion.Integer
  Revision.Integer
  Number.{ Version Subversion Revision }
  Module.{ Type Name Number }
  Status.[ Proposed Refused Approved Integrated ]
  Role.Name
  Domain.Name
  Roles.⟦Role⟧
  Description.String
  ProgramName.Name
  ProgramVersion.String
  ReadFrom.{ ProgramName ProgramVersion }
  Dependencies.⟦Module⟧
  MarkdownFrontMatter.{
    Type
    Name
    Option<Edition>
    Number
    Status
    Option<Roles>
    Option<Domain>
    Option<Dependencies>
    Option<Description>
    Option<ReadFrom> }
  Title.String
  Block.[
    Visualization.String
    Table.String
    Code.String ]
  Titled.{ Option<Title> Block }
  Body.⟦Titled⟧
  Representation.{ MarkdownFrontMatter Body } ]
```

### Edition and dependencies, in front matter

```yaml
edition: "{ Ethos First Main }"   # only where the module is part of one
version: 0.3.2
dependencies: [ "{ Intent context-kinds 1 }", "{ Vision module-version 0 }" ]
```

### What shows what

```mermaid
flowchart LR
    w["what is shown"] -- "parts acting" --> v["a diagram of the fitting kind"]
    w -- "cases" --> v
    w -- "what stands around a subject" --> m["a mind map"]
    w -- "how many of one go with another" --> er["an ER diagram"]
    w -- "many things alike" --> t["a table"]
    t -- "what repeats down a column" --> ti["its title"]
    w -- "the structure of a concept" --> e["Ethos"]
    w -- "data" --> c["code"]
    w -- "what the master spirit said" --> v
    m -- "each arm" --> lv["several leaves"]
```

### A concept represented

```mermaid
flowchart TB
    c["a concept"] --> q{"held by a module"}
    q -- "yes" --> w["that module, whole, as changed"]
    q -- "no" --> n["a new module"]
```
