---
type: definition
title: "Integrality of a finite adelic unitary element outside a finite set of places"
status: draft
depends_on: [grh_int_gl_2, grh_integral_off, grh_af, grh_bessel_index, grh_cm_type_2, grh_filling, grh_lat_middle, grh_loc_int_2, grh_middle_index]
uses_definitions: [grh_filling_g_fin, grh_int_gl_2, grh_integral_off]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "Filling.IsIntegralOff"
  module: "New.Filling.GlobalToLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalToLocal.lean"
  lines: "28-28"
  statement_hash: "5bfe78ce2c9f"
  proof_hash: "8d486210e5ac"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, let $`\mathfrak{s}`$ be a shape, and let $`S`$ be a filling datum over $`E`$ of shape $`\mathfrak{s}`$. Let $`T`$ be a finite set of finite places of $`E`$, and let $`x\in G^{\mathrm{lat}}_f`$, the [unitary group](grh_filling_g_fin.md) over the finite adeles $`\mathbb A_{E,f}`$ for the form with $`\rho`$ hyperbolic pairs and [middle Gram matrix in the lattice basis](grh_lat_middle.md) $`T^{\mathrm{lat}}_S(\mathbb A_{E,f})`$. Write $`g`$ for the underlying invertible matrix of $`x`$. Its rows and columns are indexed by the disjoint union of $`\{0,\ldots,\rho-1\}`$, $`\kappa\sqcup\{z\}`$, and a second copy of $`\{0,\ldots,\rho-1\}`$, where $`\rho`$ and $`\kappa`$ are the hyperbolic rank and the index set of the $`X_0`$ basis in $`\mathfrak{s}`$.

For each finite place $`w`$, let $`E_w`$ be the completion, $`\mathcal O_w`$ its ring of integers, and $`\mathrm{ev}_w`$ the projection from $`\mathbb A_{E,f}`$ to $`E_w`$. Set

```math
R_T=\{a\in\mathbb A_{E,f}:\mathrm{ev}_w(a)\in\mathcal O_w\text{ for every finite place }w\notin T\}.
```

By definition, $`x`$ is integral outside $`T`$ if and only if $`g`$ belongs to the image of $`\mathrm{GL}_I(R_T)\to\mathrm{GL}_I(\mathbb A_{E,f})`$ induced by the subring inclusion, where $`I`$ is the row and column index set above. Equivalently, for every finite place $`w\notin T`$ and every $`i,j\in I`$, both $`\mathrm{ev}_w(g_{ij})`$ and $`\mathrm{ev}_w((g^{-1})_{ij})`$ lie in $`\mathcal O_w`$. When $`T`$ is empty, this condition applies at every finite place.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalToLocal.lean#L28-L28)

```lean
/-- The element x of the finite adelic unitary group and its inverse have entries integral at
every place outside T. -/
abbrev IsIntegralOff (x : S.GFin) := x.1 ∈ intGL _ (integralOff T)
```
