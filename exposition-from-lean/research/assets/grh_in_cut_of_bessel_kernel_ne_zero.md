---
type: lemma
title: "A nonzero cut Bessel kernel forces both arguments into the cutoff at every infinite place"
status: draft
source:
  kind: note
depends_on: [grh_enorm_bessel_kernel]
uses_definitions: [grh_bessel_kernel, grh_in_cut, grh_rat_to_inf, grh_filling_2, grh_bessel_size, grh_is_cut_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.inCut_of_besselKernel_ne_zero"
  module: "New.Filling.SchurTest"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/SchurTest.lean"
  lines: "121-123"
  statement_hash: "18979c7e9dbb"
  proof_hash: "cd9fe31f5c10"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak{s}`$ be a shape and $`S`$ a [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak{s}`$ over $`E`$. Write $`V_E^\infty`$ for the set of infinite places, $`G_1`$ for the complex unitary group of the shape, and $`b`$ for the real scale of $`S`$, the cutoff parameter. Take $`\gamma\in G_S(E)`$ and $`y\colon V_E^\infty\to G_1`$. Set $`z=\gamma_\infty^{-1}y`$, where $`\gamma_\infty`$ is the [rational-to-infinite-places image](../definitions/grh_rat_to_inf.md) of $`\gamma`$, with inversion and multiplication taken pointwise in $`G_1`$.

If the cut [Bessel kernel](../definitions/grh_bessel_kernel.md) $`\mathcal K_{S,\mathrm{cut}}(\gamma,y)`$ is nonzero, then for every $`v\in V_E^\infty`$,

```math
y(v)\ \text{lies in the cut for}\ b\quad\text{and}\quad z(v)\ \text{lies in the cut for}\ b.
```

Here $`g`$ [lies in the cut](../definitions/grh_in_cut.md) for $`b`$ means $`\lVert g\rVert_{\mathsf S}\le b^{6(\varrho+1)+2}`$, where $`\varrho`$ is the hyperbolic rank of $`\mathfrak{s}`$ and the [Bessel size](../definitions/grh_bessel_size.md) $`\lVert g\rVert_{\mathsf S}`$ is the infimum of $`\|sg\|_{\mathrm{op}}+1`$ over the Bessel subgroup $`\mathsf S`$ of $`G_1`$.

## Proof

At each infinite place $`w`$, let $`W_w`$ be the cut component of the pair of Bessel functions of the local Bessel system $`S_w`$. By the [factorization of the extended norm of the Bessel kernel](grh_enorm_bessel_kernel.md), specialized to the cut side, the extended norm of the kernel is

```math
\bigl\|\mathcal K_{S,\mathrm{cut}}(\gamma,y)\bigr\|_{\mathrm e}
=\left(\prod_{w\in V_E^\infty}\|W_w(y(w))\|_{\mathrm e}\right)
 \left(\prod_{w\in V_E^\infty}\|W_w(z(w))\|_{\mathrm e}\right).
```

The kernel is nonzero, so its extended norm is positive. Fix any $`v\in V_E^\infty`$. If $`W_v(y(v))=0`$, the first finite product contains a zero factor and the right-hand side is zero. If $`W_v(z(v))=0`$, the second product gives the same contradiction. Thus both local vectors are nonzero. Apply the [cut-pair condition](../definitions/grh_is_cut_pair.md) of $`S_v`$ stating that a point where the cut function is nonzero lies in the cut for $`b`$, first at $`y(v)`$ and then at $`z(v)`$. This gives both cutoff conditions at the arbitrary place $`v`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/SchurTest.lean#L121-L123)

```lean
lemma inCut_of_besselKernel_ne_zero {y} (h : S.besselKernel γ y ≠ 0) v : InCut (y v) S.b ∧
  InCut (((S.ratToInf γ)⁻¹ * y) v)
  S.b := by simp_all [← enorm_pos, enorm_besselKernel, (S.besselSys v).tail.inCut_of_ne_zero]
```
