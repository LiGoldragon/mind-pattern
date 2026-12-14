---
description: "A faculty's name is its role and its domain, and its continuity is its id."
dependencies: []
---

A faculty's name is its role and its domain, and its continuity is its id.

```ethos sketch
Types
[ Domain.( System )
  Role.( Direction Design Code Audit Operation )
  Faculty.{ Role Domain }
  FacultyId.String
  Definition.{
    Faculty
    Model
    Option< Root >
    HarnessName
    LeaveOuts.⟦ FeatureName ⟧
    SystemModules.⟦ ModuleName ⟧
    PromptModules.⟦ ModuleName ⟧
    Purpose
    Kind
    Continuity
    Effort }
  Registration.{ FacultyId Definition }
  Change.[
    Name.Faculty
    Model
    Workspace.Option< Root >
    HarnessName
    Purpose
    Kind
    Continuity
    Effort
    Add.Element
    Remove.Element ] ]
```

The parentheses declare an enum that a datom adds to while the system runs, and the variants inside them are held from the start. The aspect is in no name, and the model is a value of the definition.

```datom
Send.{
  { Direction System }
  Notice.«It's landed.» }
Configure.Amend.{
  { Design NexusOne }
  Name.{ Design Loom } }
Configure.Amend.{
  { Design FlowZero }
  Model.Opus }
ListedWithIds.[
  { { Design General }
    Awake.d77b52 } ]
```

```mermaid
flowchart TB
    d["a faculty is defined"] -- "the Flow Nexus forges, once" --> i["its FacultyId"]
    i -- "holds" --> c["its crystals, its open requests, its threads before"]
    n["its name, { Design General }"] -- "resolves to" --> i
    a["Amend: another name, another model"] -- "changes the definition alone; the model from its next fresh thread" --> n
    o["an address in the old form, { Psyche system Fable }"] -- "is read as the faculty it became" --> i
    p["a name the faculty has had"] -- "still reaches it, and is refused Taken to any other" --> i
```

The last two arrows are what make a rename safe: every running thread holds the old names in its context and goes on writing them until its refresh.

Tonight the store stays keyed as it is, with the old address behind each id, and the aspect behind it grants what it granted. What a faculty defined new is keyed by is left open: nothing tonight defines one.

What a present address becomes:

| now | becomes |
|---|---|
| `{ Psyche direction Opus }` | `{ Direction System }` |
| `{ Psyche system Fable }` | `{ Design General }` |
| `{ Psyche ethosOne Fable }` | `{ Design EthosOne }` |
| `{ Psyche nexusOne Fable }` | `{ Design NexusOne }` |
| `{ Field criomos Opus }` | `{ Operation CriomOS }` |
| `{ Field gathering Luna }` | `{ Gather System }` |
| `{ Mind lojixImplementer Sol }`, and every topic ending in Implementer | `{ Code Lojix }`: the role leaves the topic |
| two models on one topic, as `{ Psyche assistance Opus }` and `{ Psyche assistance Sol }` | two roles, each “named for what it does there”, or one of the two retired |

The rest of the thirty-three are direction's to name by these lines, in /home/li/primary/flows/9eacc0/overnight-plan.md; a role outside the seven is added only where none of the seven says what the faculty does.

Not known to design: the living's words name direction's thread “operation dot system” twice and “direction dot system” once. `{ Direction System }` is direction's reading and design's guess. The id makes it cheap to change in the morning.
