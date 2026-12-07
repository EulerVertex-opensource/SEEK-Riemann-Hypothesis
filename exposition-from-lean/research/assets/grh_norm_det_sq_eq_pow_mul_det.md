---
type: lemma
title: "Squared volume factor of a linear map with proportional Gram form"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "normDet_sq_eq_pow_mul_det"
  module: "New.Rows.RowVolume"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/RowVolume.lean"
  lines: "15-19"
---

## Statement

Let $`U`$ and $`V`$ be finite-dimensional complex inner-product spaces whose inner products are conjugate-linear in the first slot and linear in the second slot, $`u\colon U\to V`$ a $`\mathbb C`$-linear map, $`S\in\mathrm{End}_{\mathbb C}(U)`$, and $`a\in\mathbb C`$. Assume that for all $`x,y\in U`$,
```math
\langle u(x), u(y)\rangle = a\,\langle x, S(y)\rangle.
```
Then
```math
(\mathrm{normDet} u)^2 = a^{\dim_{\mathbb C} U}\det(S),
```
where $`(\mathrm{normDet} u)^2 = \det(u^* u)`$ is the squared volume factor of $`u`$.

## Proof

Because the inner product on $`U`$ is linear in the second slot, we have $`\langle x, u^* u(y)\rangle = \langle u(x), u(y)\rangle = a\,\langle x, S(y)\rangle = \langle x, (aS)(y)\rangle`$ for all $`x,y\in U`$. Nondegeneracy of the inner product gives $`u^* u = aS`$. Taking determinants and using $`\det(aS) = a^{\dim_{\mathbb C} U}\det(S)`$ together with $`(\mathrm{normDet} u)^2 = \det(u^* u)`$ yields the identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/RowVolume.lean#L15-L19)

```lean
lemma normDet_sq_eq_pow_mul_det [Module.Finite ℂ U]
    (u : U →ₗ[ℂ] V) (S : End ℂ U) {a} (h : ∀ x y, inner ℂ (u x) (u y) =
  a * inner ℂ x (S y)) : u.normDet ^ 2 = a ^ finrank ℂ U * S.det := by
  rw [← det_smul]; convert u.normDet_sq; simp
  ext; simp [ext_iff_inner_left ℂ, adjoint_inner_right, inner_smul_right, h]
```
