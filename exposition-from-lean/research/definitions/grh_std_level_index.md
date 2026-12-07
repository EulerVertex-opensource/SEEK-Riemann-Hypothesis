---
type: definition
title: "Standard level index of a finite adelic unitary subgroup"
status: draft
depends_on: [lib_unitary_group_hermitian_adelic]
uses_definitions: [grh_kf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdLevelIndex"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "208-208"
  statement_hash: "f8116d4a4553"
  proof_hash: "e0b421259c38"
---

## Statement

Let $`E`$ be a CM number field and let $`n`$ be a finite set indexing the rows and columns of matrices. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ and $`\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place. Set
```math
G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=I_n\},
\qquad K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E),
```
where $`g^*`$ is the conjugate transpose for the involution induced by CM conjugation, and $`K_0`$ is the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md). Here $`\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ consists of the matrices in $`\mathrm{GL}_n(\mathbb A_{E,f})`$ whose entries and inverse entries all lie in $`\widehat{\mathcal O}_E`$. For every subgroup $`K\le G_f`$, we write $`[K_0:K\cap K_0]`$ for the standard level index, the natural number
```math
[K_0:K\cap K_0]=
\begin{cases}
\#\bigl(K_0/(K\cap K_0)\bigr), & \text{if there are finitely many left cosets of }K\cap K_0\text{ in }K_0,\\
0, & \text{if there are infinitely many such cosets}.
\end{cases}
```
In the finite case, $`[K_0:K\cap K_0]`$ is the number of those cosets.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L208-L208)

```lean
/-- For a subgroup K of G_f, the index [K₀ : K ∩ K₀], where K₀ = `Kf`; it is 0 if the index
is infinite. -/
abbrev stdLevelIndex K := Subgroup.relIndex K (Kf E n)
```
