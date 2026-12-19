---
description: An ethos file is checked, or Rust is generated from it, with ethos-zero.
dependencies: []
visibility: legacy-harness
---

`ethos-zero` takes one datom. It is run from its released pin, Ethos Zero 32.2.2, and is on no PATH: `nix run --no-write-lock-file 'git+https://github.com/LiGoldragon/ethos-zero?ref=refs/heads/main&rev=ba3825763f6987f414cc17f6550d506f095aaa63#ethos-zero' -- '<the datom>'`, or the same pin with `nix shell '<url>' -c ethos-zero '<the datom>'`. Where the package is not yet built on a machine, its first build is heavy, and it is run on Prometheus, as knowledge:offload:0 says. The datom `Check./abs/file.ethos` reads that file whole, writes nothing, and answers `Checked.[ /abs/file.ethos ]`, or `Rejected` with the file, the line and column, and the error. The datom `Generate.{ [ /abs/file.ethos ] /abs/out }` writes each file's Rust module into the directory and answers `Generated` with the files written; a refusal writes nothing.
