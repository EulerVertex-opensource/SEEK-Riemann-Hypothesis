---
type: definition
title: "Real multiplier of a sign-unitary matrix"
status: draft
depends_on: [grh_principal_minor]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realMultiplier"
  module: "Lib.Weil.Fock.FockVacuum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockVacuum.lean"
  lines: "30-30"
  statement_hash: "e883af0055dc"
  proof_hash: "620a83c9280d"
---

## Statement

Let $`\iota`$ be a finite index set and let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{1,-1\}`$ be a sign function. Set $`J_\varepsilon=\mathrm{diag}(\varepsilon_i)_{i\in\iota}`$, with the signs viewed as complex numbers. For an invertible complex matrix $`u`$ indexed by $`\iota\times\iota`$ and satisfying $`u^*J_\varepsilon u=J_\varepsilon`$, where $`u^*`$ is the conjugate transpose, put $`I_-=\{i\in\iota\mid\varepsilon_i=-1\}`$. We write $`\Delta_\infty(u)`$ for the real multiplier, the complex number

```math
\Delta_\infty(u)=\overline{\det\bigl((u_{ij})_{i,j\in I_-}\bigr)}.
```

Both rows and columns of the principal submatrix are indexed by $`I_-`$. If $`I_-`$ is empty, its determinant and the multiplier are both $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockVacuum.lean#L30-L30)

```lean
/-- For u in the unitary group U(ε), the complex conjugate of the determinant of the
negative–negative block d of u. -/
noncomputable def realMultiplier := starRingEnd _ (principalMinor u (ε · = -1))
```
