---
type: definition
title: "Subtracting the identity in each factor"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "subOnePair"
  module: "New.DiscreteSeries.TwoFactorSetup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/TwoFactorSetup.lean"
  lines: "33-33"
  statement_hash: "29a5e16103fe"
  proof_hash: "e081fc35e4a9"
---

## Statement

Let $`n`$ and $`m`$ be finite index sets, let $`S`$ be a group, and let $`\varepsilon\colon n\to\{1,-1\}`$ and $`\eta\colon m\to\{1,-1\}`$ be sign functions. Write $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$ and $`J_\eta=\mathrm{diag}(\eta)`$ for the corresponding complex diagonal matrices. For a complex matrix $`J`$ indexed by a finite set $`A`$, set $`U(J)=\{g\in\mathrm{GL}_A(\mathbb C):g^*Jg=J\}`$, where $`g^*`$ is the conjugate transpose.

Given a group homomorphism $`j\colon S\to U(J_\varepsilon)\times U(J_\eta)`$ and $`s\in S`$, let $`g`$ and $`g'`$ be the underlying complex matrices of the first and second components of $`j(s)`$. We write $`j(s)-1`$ for the pair

```math
j(s)-1=(g-I_n,\,g'-I_m)\in\mathrm{Mat}_{n\times n}(\mathbb C)\times\mathrm{Mat}_{m\times m}(\mathbb C),
```

where $`I_n`$ and $`I_m`$ are the identity matrices on the respective index sets.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/TwoFactorSetup.lean#L33-L33)

```lean
/-- For a homomorphism j : S → U(diag ε) × U(diag η) and s in S, the pair of matrices (g − 1, g'
− 1), where j(s) = (g, g'). -/
abbrev subOnePair s := ((j s).1.1.1 - 1, (j s).2.1.1 - 1)
```
