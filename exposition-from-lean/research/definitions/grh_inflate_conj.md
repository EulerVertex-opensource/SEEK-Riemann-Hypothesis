---
type: definition
title: "Inflation of a Complex-Conjugated Function from the Residue Field"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "inflateConj"
  module: "Lib.GaloisRep.BaseChange.BaseChangeLabel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangeLabel.lean"
  lines: "17-17"
  statement_hash: "01c315793796"
  proof_hash: "21a0b3d72ff8"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, let $`n`$ be a finite index set, and let $`w`$ be a finite place of $`E`$. Write $`E_w`$ for the completion at $`w`$, $`\mathcal O_w`$ for its valuation ring, and $`k_w`$ for the residue field of $`\mathcal O_w`$. For any function $`\chi\colon \mathrm{GL}_n(k_w)\to\mathbb C`$, we write $`\mathrm{Inf}_w\overline\chi\colon\mathrm{GL}_n(E_w)\to\mathbb C`$ for the inflation of $`\overline\chi`$, defined by

```math
\mathrm{Inf}_w\overline\chi(g)=
\begin{cases}
\overline{\chi(\mathrm{red}_w(g))}, & g\in\mathrm{GL}_n(\mathcal O_w),\\
0, & g\notin\mathrm{GL}_n(\mathcal O_w).
\end{cases}
```

Here $`\mathrm{GL}_n(\mathcal O_w)`$ is the subgroup of matrices in $`\mathrm{GL}_n(E_w)`$ for which both the matrix and its inverse have entries in $`\mathcal O_w`$. The reduction homomorphism $`\mathrm{red}_w\colon\mathrm{GL}_n(\mathcal O_w)\to\mathrm{GL}_n(k_w)`$ reduces each matrix entry modulo the maximal ideal of $`\mathcal O_w`$, and the overline denotes complex conjugation.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangeLabel.lean#L17-L17)

```lean
/-- The function on GL_n(E_w) equal to the complex conjugate of χ(g mod w) for g in GL_n(O_w),
and 0 elsewhere. -/
noncomputable def inflateConj g := if h : _ then conj (χ (reduceGL ⟨g, h⟩)) else 0
```
