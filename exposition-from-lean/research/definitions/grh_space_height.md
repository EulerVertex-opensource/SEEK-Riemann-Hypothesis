---
type: definition
title: "Height from the First Minimum Capped at One"
status: draft
depends_on: [grh_space_move, grh_std_form_2, grh_space_2, grh_to_unitary]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.height"
  module: "Lib.Adelic.Reduction.MinkowskiSecond"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/MinkowskiSecond.lean"
  lines: "81-81"
  statement_hash: "8ec222ea8639"
  proof_hash: "1690f6044948"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ be a finite index set and let $`s:n\to\mathbb Z^\times`$ be a sign vector. Write $`J_{s,\mathbb A}`$ for the [standard adelic sign form](grh_std_form_2.md), the adelic matrix with component $`\mathrm{diag}(s)`$ at each infinite place and $`I_n`$ over the finite adeles. A [space](grh_space_2.md) $`V`$ consists of a matrix $`J\in\mathrm{Mat}_{n\times n}(E)`$, a point $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and the condition $`x^\ast J_{\mathbb A}x=J_{s,\mathbb A}`$. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$, and $`\ast`$ denotes conjugate transpose for the adelic involution.

For every $`g\in G(E,s)`$, view $`g`$ as an adelic matrix in $`U(J_{s,\mathbb A})`$ via the [identification](grh_to_unitary.md) $`G\xrightarrow{\sim}U(J_{s,\mathbb A})`$. The group $`G(E,s)`$ is the product of one copy of $`U(\mathrm{diag}(s))`$ over $`\mathbb C`$ for each infinite place and the unitary group $`U(I_n)`$ over the finite adeles. Set $`z=xg`$, so the [moved space](grh_space_move.md) $`V\cdot g`$ has matrix $`J`$ and point $`z`$. For $`y\in E^n`$, let $`y_{\mathbb A}`$ be its entrywise adelic image and write $`(z^{-1}y_{\mathbb A})_f`$ and $`(z^{-1}y_{\mathbb A})_\infty`$ for the finite and archimedean components. The additive lattice of the moved space is
```math
L_{V\cdot g}=\{y\in E^n:(z^{-1}y_{\mathbb A})_f\in\widehat{\mathcal O}_E^{\,n}\},
```
where $`\widehat{\mathcal O}_E`$ is the ring of integral finite adeles. We write $`\mathrm{ht}_V`$ for the real-valued height, defined by
```math
\mathrm{ht}_V(g)=\left(\inf\Bigl(\{1\}\cup\{\|(z^{-1}y_{\mathbb A})_\infty\|_2:y\in L_{V\cdot g},\ y\ne 0\}\Bigr)\right)^{-1}.
```
The Euclidean norm uses the coordinates indexed by the infinite places of $`E`$ and $`n`$. The infimum is taken in $`\mathbb R`$, with $`1`$ included even when there are no nonzero lattice vectors. The real inverse uses the convention $`0^{-1}=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MinkowskiSecond.lean#L81-L81)

```lean
/-- The height ht(g) = 1/λ(g), with λ(g) the first minimum of V moved by g, cut off at 1
(`Space.firstMinimum`). -/
noncomputable def Space.height g := (V.move g).firstMinimum⁻¹
```
