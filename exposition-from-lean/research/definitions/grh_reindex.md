---
type: definition
title: "Reindexing isomorphism of adelic unitary groups"
status: draft
depends_on: [grh_to_unitary, grh_u_reindex, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "G.reindex"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "174-174"
  statement_hash: "31cf0b3e3579"
  proof_hash: "554c67cdd64a"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field, let $`m`$ and $`n`$ be finite index sets, and let $`s:n\to\mathbb Z^\times`$ and $`t:m\to\mathbb Z^\times`$ be sign functions, with $`\mathbb Z^\times=\{1,-1\}`$. Given a bijection $`e:n\to m`$ such that $`s\circ e^{-1}=t`$, we write $`e_*\colon G(E,s)\xrightarrow{\sim}G(E,t)`$ for the group isomorphism defined below.

For a square matrix $`J`$ over a commutative ring with involution, write $`U(J)`$ for the group of invertible matrices $`A`$ satisfying $`A^*JA=J`$, where $`A^*`$ is the conjugate transpose for that involution. Write $`\mathbb A_{E,f}`$ for the finite adele ring with the involution induced by CM conjugation, and let $`V_E^\infty`$ be the set of infinite places of $`E`$. Then

```math
G(E,s)=\left(\prod_{w\in V_E^\infty}U(\mathrm{diag}(s))\right)\times U(I_n).
```

Each infinite-place factor is over $`\mathbb C`$ with complex conjugation, and the last factor is over $`\mathbb A_{E,f}`$, with $`I_n`$ the identity matrix indexed by $`n`$. The group $`G(E,t)`$ is defined using $`t`$ and $`I_m`$.

Let $`T_s`$ and $`T_t`$ denote the respective [identifications](grh_to_unitary.md) of $`G`$ with the adelic unitary group. The map $`T_s`$ assembles the component matrices entry by entry into a matrix over $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$. Its target is $`U(J_{s,\mathbb A})`$, where the [standard adelic sign form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ has component $`\mathrm{diag}(s)`$ at every infinite place and $`I_n`$ as its finite component. The inverse of $`T_s`$ recovers the component matrices by projection. The same construction defines $`T_t`$ and $`J_{t,\mathbb A}`$. The defining composite is

```math
e_*=T_t^{-1}\circ e_*^{\mathrm U}\circ T_s,
```

where the middle map $`e_*^{\mathrm U}`$ is the [reindexing isomorphism of unitary groups](grh_u_reindex.md) $`U(J_{s,\mathbb A})\to U(J_{t,\mathbb A})`$, which relabels both matrix indices by $`e`$. Relabelling $`J_{s,\mathbb A}`$ gives $`J_{t,\mathbb A}`$ because $`s(e^{-1}(a))=t(a)`$ for every $`a\in m`$ and the finite identity matrix relabels to $`I_m`$. Explicitly, for $`g=((g_w)_w,g_f)`$ with image $`g'=((g'_w)_w,g'_f)`$, the forward map is given for all $`a,b\in m`$ by

```math
(g'_w)_{ab}=(g_w)_{e^{-1}(a),e^{-1}(b)}\quad(w\in V_E^\infty),\qquad
(g'_f)_{ab}=(g_f)_{e^{-1}(a),e^{-1}(b)}.
```

The inverse takes the $`(i,j)`$ entry of each original component from the $`(e(i),e(j))`$ entry of the corresponding image component. These entry formulas are mutually inverse. The forward map preserves multiplication because in each component the matrix-product sum over $`m`$ becomes the matrix-product sum over $`n`$ under the substitution $`a=e(i)`$ for the summation index.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L174-L174)

```lean
/-- For a bijection of index sets carrying signs s to signs t, the isomorphism of the
corresponding adelic unitary groups relabelling rows and columns in every component. -/
def G.reindex : G E s ≃* G E t := toUnitary.trans ((U.reindex e (h ▸ by simp)).trans toUnitary.symm)
```
