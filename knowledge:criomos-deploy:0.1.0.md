---
description: A change to a host or to the user environment is made, checked and switched in through Lojix.
dependencies: [knowledge:lojix:0, knowledge:criomos:0, knowledge:secrets:0]
visibility: legacy-harness
---

## From commit to generation switch

```mermaid
flowchart TB
  a["a commit"]
  b["a revision"]
  c["a CriomOS commit"]
  d["a CriomOS revision"]
  e["a Lojix deployment"]
  f["a generation"]
  a -- "is checked and pushed as" --> b
  b -- "is pinned by the lock of" --> c
  c -- "is pushed as" --> d
  d -- "is named by" --> e
  e -- "switches in" --> f
```

The owning repository is CriomOS for a host, CriomOS-home for the user environment, the cluster's own repository for the cluster data. The consumer pins a producer with `nix flake update <input>`; the URL stays bare. Nothing is installed, linked, started or edited on a machine by hand.

a Realize of the CriomOS revision R

P: the proposal, S: the secrets, R: the revision

U: example-user@example-node.example-cluster.example

then ActivateNow

```datom
Deploy.UserEnvironment.{
  example-cluster
  example-node
  example-user
  P
  SecretsDirectory.S
  github:example-owner/CriomOS?rev=R
  { ssh-ng://U U }
  Horizon
  { homeConfigurations.example-user.activationPackage }
  HomeManagerNixProfileV1
  Realize
  RequireImmutable
  Some.@/etc/nix/machines
  [] }
```

`P` is the absolute `horizon-definition.datom` the cluster data check yields, `S` the cluster's secrets directory, `R` a pushed 40-hex CriomOS revision.

## A Lojix deployment

```mermaid
flowchart TB
  r["Deploy, Realize"]
  h["DeployAccepted"]
  t["a terminal"]
  a["Deploy, ActivateNow"]
  g["a Current generation"]
  l["the live target"]
  r -- "is answered by" --> h
  h -- "is queried until" --> t
  t -- "Succeeded, permits" --> a
  a -- "ends in" --> g
  g -- "is checked against" --> l
```

meta-signal-lojix: the owner's request

horizon-definition

`CriomOS?rev=<hex>`

user-scoped

in place of the user

root-scoped

signal-lojix: the parts

signal-lojix: the answers

admission only

done when Some

stderr only

```ethos
DeploySubmission.[
  UserEnvironment.UserEnvironmentDeployment
  Host.HostDeployment ]
UserEnvironmentDeployment.{
  ClusterName
  NodeName
  UserName
  ProposalSource
  SecretsInput
  FlakeReference
  DeploymentTransport
  DeploymentInputMode
  DeploymentOutputSelector
  ActivationBackend
  UserEnvironmentAction
  SourceRevisionPolicy
  Option< NixBuilderSpec >
  Vector< ExtraSubstituter > }
HostDeployment.{
  ClusterName
  NodeName
  HostComposition
  ProposalSource
  SecretsInput
  FlakeReference
  DeploymentTransport
  DeploymentInputMode
  DeploymentOutputSelector
  ActivationBackend
  HostDeployAction
  SourceRevisionPolicy
  Option< NixBuilderSpec >
  Vector< ExtraSubstituter > }
SecretsInput.[
  NoSecrets
  SecretsDirectory.String ]
DeploymentTransport.{
  NixStoreUri
  SshDestination }
DeploymentInputMode.[ Horizon Direct ]
DeploymentOutputSelector.{ FlakeAttribute }
ActivationBackend.[
  HomeManagerNixProfileV1
  NixosSystemdBootV1 ]
UserEnvironmentAction.[
  Realize
  SetProfile
  ActivateNow ]
HostComposition.[ CompleteHost BaseHost ]
SourceRevisionPolicy.[
  RequireImmutable
  ResolveAndRecord ]
DeployHandle.{
  DeploymentIdentifier
  DatabaseMarker }
DeploymentRecord.{
  DeploymentIdentifier
  GenerationIdentifier
  DeploymentRequestIdentity
  Option< AdmissionMarker >
  DeploymentLifecycle
  Option< TerminalMarker >
  Option< DeploymentTerminal > }
DeploymentTerminal.[
  Succeeded
  Failed.DeploymentFailure
  Rejected.DeploymentTerminalReason ]
ActivationEffect.[
  ProfileOnly
  LiveActivation
  BootProfile
  BootOnceProfile
  TestActivation ]
GenerationSlot.[
  Current
  BootPending
  Recent
  Pinned
  Rollback ]
```

a Realize, then an ActivateNow, as Lojix answers

```datom
DeployAccepted.{
  13
  { 500 500 } }
Queried.{
  []
  [ { 13
      13
      { UserEnvironment.example-user
        example-cluster
        example-node
        UserEnvironment
        UserEnvironment.Realize
        ProfileOnly
        RequireImmutable
        Some.R }
      Some.{ 500 500 }
      Completed
      Some.{ 516 516 }
      Some.Succeeded } ]
  … }
DeployAccepted.{
  14
  { 521 521 } }
Queried.{
  [ { 14
      14
      example-cluster
      example-node
      UserEnvironment
      LiveActivation
      Current
      Some.G
      Some.R } ]
  [ { 14
      14
      …
      UserEnvironment.ActivateNow
      LiveActivation
      …
      Completed
      Some.{ 554 554 }
      Some.Succeeded } ]
  … }
```

`G` is the Home Manager generation's store path. `Current` is what Lojix recorded, not what runs. After an `ActivateNow` the target is read: the Home Manager profile resolving to `G`, `~/.nix-profile` holding `G`'s home-path alone, every Home file linking into `G`'s home-files, and each unit the change touched in the state it was meant to reach. `ActivateNow` sets the profile before it activates, so the profile, the links and the units are each read apart. A file or a profile package placed by hand fails the activation: a file in a declared file's place stops it at the link check, and a hand-installed package that collides with the declared home-path stops it after the old home-path has left the profile. Past the record, a diagnosis is a separately authorized command as the user; never a root shell, a hand move, a forced overwrite or an unapproved retry.

## Every OS deployment carries the current Home

On every host, an OS deployment is `Deploy.Host` with `CompleteHost`, never `BaseHost`. Before realizing it, verify that the immutable CriomOS revision pins the current pushed `CriomOS-home` main in its lock. If the pin is behind, update the bare input and push that CriomOS revision first. Use the root pair `{ ssh-ng://root@<host> root@<host> }` and the output `nixosConfigurations.target.config.system.build.toplevel`. Realize the complete closure and check that its Home Manager units name the intended generation for every declared user before activating it or setting its boot profile.

Read the bootloader's entry for the next boot as well as the system profile: both must name the realized system, and that system's Home Manager units must select the intended Homes. A standalone Home deployment changes the user's environment, not the boot entry; a newer live Home is no proof that it will survive reboot. If the boot entry would bring back an earlier Home, bring it up to date with a `CompleteHost` deployment before reboot. `SetBootProfile` leaves the generation `BootPending`; the living reboots. After reboot, verify the booted system and each live Home against the selected generations.

## A cluster data check

```mermaid
flowchart TB
  c1["cluster-definition.datom"]
  d["horizon-definition"]
  c2["horizon-configuration.datom"]
  f["nix flake check"]
  p["the proposal path"]
  c1 -- "is composed into" --> d
  c2 -- "is composed into" --> d
  d -- "is projected per node by" --> f
  f -- "passing, yields" --> p
```

`horizon-compose` in the cluster's repository composes its `cluster-definition.datom` with `criomos-horizon-config/horizon-configuration.datom`; a definition that does not compose fails the build. `nix flake check` projects each node through `horizon-cli` and asserts its builder, network and capability facts. A passing check yields the proposal `P` above.
