---
type: definition
title: "Residue field cardinality (absolute norm) of a finite place"
status: draft
source:
  kind: note
  location: "Appendix A, item A.106 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "FinPlace.q"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "67-67"
---

## Statement

For a number field $`E`$ and a finite place $`w`$ of $`E`$, $`q_w`$ is the absolute norm of the prime ideal of $`\mathcal{O}_E`$ corresponding to $`w`$, i.e. the cardinality of the residue field at $`w`$.

**Scope and conventions.** $`E`$ is a number field, and $`w`$ is a finite place of $`E`$. Its underlying nonzero prime ideal is $`\mathfrak{p}_w\subset\mathcal{O}_E`$ (a height-one prime). The absolute norm of ideals of $`\mathcal{O}_E`$ takes values in $`\mathbb{N}`$.

**Definition.**

```math
(w\mapsto q_w)\colon \Sigma_f(E)\to\mathbb{N},\qquad q_w=\mathrm{N}(\mathfrak{p}_w)=\#\big(\mathcal{O}_E/\mathfrak{p}_w\big).
```

Because $`\mathfrak{p}_w\neq 0`$, the value is a finite integer $`\ge 2`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L67-L67)

```lean
abbrev FinPlace.q := w.1.absNorm
```
