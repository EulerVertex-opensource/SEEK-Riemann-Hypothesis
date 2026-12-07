---
type: definition
title: "Closed lattice ball for the archimedean Euclidean norm"
status: draft
depends_on: [grh_base_lattice, grh_arch_coords, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.latticeBall"
  module: "Lib.Adelic.Reduction.MinkowskiSecond"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/MinkowskiSecond.lean"
  lines: "72-72"
  statement_hash: "c9137cee9834"
  proof_hash: "faddc4268bb9"
uses_definitions: []
---

## Statement

Let $`n`$ be a finite index set and let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`s:n\to\mathbb Z^\times`$ and let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$. Its data are a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$, with the defining requirement that $`x^*J_{\mathbb A}x`$ equals $`\mathrm{diag}(s)`$ at each infinite place and the identity at each finite place. Here $`x^*`$ is the conjugate transpose and $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$.

Write $`\iota:E\to\mathbb A_E`$ for the diagonal embedding, using the chosen embeddings at the infinite places. For $`y\in E^n`$, put $`z(y)=x^{-1}\iota(y)`$, with $`\iota`$ applied coordinatewise. Write $`z_w(y)_i`$ for the component at the place $`w`$ of the $`i`$-th coordinate, and write $`\mathcal O_w`$ for the local ring of integers at a finite place $`w`$. For any $`r\in\mathbb R`$, we write $`L_V(r)`$ for the following subset of $`E^n`$.

```math
\left\{y\in E^n\;\middle|\;
 z_w(y)_i\in\mathcal O_w\ \text{for every }i\in n\text{ and every finite place }w,\quad
 \left(\sum_{w\mid\infty}\sum_{i\in n}|z_w(y)_i|^2\right)^{1/2}\le r
\right\}.
```

The integrality condition defines the [base lattice](grh_base_lattice.md) $`L_V`$. The length is the ordinary Euclidean norm on the complex coordinates indexed by pairs $`(w,i)`$ with $`w`$ infinite, that is, the norm of the [archimedean coordinates](grh_arch_coords.md) $`(x^{-1}y)_\infty`$; thus $`L_V(r)=\{y\in L_V:\lVert(x^{-1}y)_\infty\rVert\le r\}`$. The inequality includes the boundary, and the set is empty when $`r<0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MinkowskiSecond.lean#L72-L72)

```lean
/-- The set of vectors y of the lattice of V (`Space.baseLattice`) whose length (`Space.archCoords`)
is at most r. -/
abbrev Space.latticeBall r := {y ∈ V.baseLattice | ‖V.archCoords y‖ ≤ r}
```
