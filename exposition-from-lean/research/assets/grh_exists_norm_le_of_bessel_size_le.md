---
type: lemma
title: "An operator-norm bound from Bessel size"
status: draft
source:
  kind: note
depends_on: [grh_exists_bessel_u_mul_to_bessel_h, grh_norm_embed_h_mul]
uses_definitions: [grh_bessel_size, grh_embed_h, grh_bessel_u, grh_fi_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_norm_le_of_besselSize_le"
  module: "New.RealPlace.FrameNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FrameNorm.lean"
  lines: "38-42"
  statement_hash: "15322e7b0a03"
  proof_hash: "bc765016471d"
---

## Statement

Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`G_1`$ be the complex unitary group of the Hermitian form with $`\varrho`$ hyperbolic pairs $`(e_j,e_j^*)`$, the identity form on $`X_0=\mathbb C^\kappa`$, and Gram entry $`-1`$ on the line spanned by $`z`$. Let $`\mathsf S=Q_{\varrho+1}`$ be the Bessel subgroup for this form, the subgroup unitriangular on the frame $`(e_1,\ldots,e_\varrho,z)`$. Let $`\mathsf U`$ be the [block unitriangular subgroup](../definitions/grh_bessel_u.md), consisting of the elements of $`G_1`$ that are block upper triangular for the [level of an index](../definitions/grh_fi_level.md) with identity diagonal blocks. Write $`\|\cdot\|_{\mathrm{op}}`$ for the operator norm of the underlying complex matrix in the Euclidean norm on the standard coordinates. For each $`y\in G_1`$ and $`T\in\mathbb R`$, if the [Bessel size](../definitions/grh_bessel_size.md) satisfies
```math
\lVert y\rVert_{\mathsf S}=\inf_{s\in \mathsf S}\bigl(\|sy\|_{\mathrm{op}}+1\bigr)\le T,
```
then there exists $`u\in \mathsf U`$ with $`\|uy\|_{\mathrm{op}}\le T`$.

## Proof

The set of values $`\|sy\|_{\mathrm{op}}+1`$ for $`s\in \mathsf S`$ is nonempty because $`1\in \mathsf S`$, and it is bounded below by $`1`$. Its infimum is at most $`T`$ and hence strictly less than $`T+1`$. By the infimum approximation property, there is an $`s\in \mathsf S`$ with $`\|sy\|_{\mathrm{op}}+1< T+1`$. Indeed, if all the values were at least $`T+1`$, then $`T+1`$ would be a lower bound. Subtracting $`1`$ gives $`\|sy\|_{\mathrm{op}}< T`$.

Since $`\mathsf S`$ is a subgroup, $`s^{-1}\in \mathsf S`$. Apply [the factorization through the middle unitary-group embedding](grh_exists_bessel_u_mul_to_bessel_h.md) to $`s^{-1}`$ over $`\mathbb C`$ with middle parameter $`N=1`$. The trace-one condition is supplied by $`1/2`$, the split Gram matrix $`J_1`$ is Hermitian and invertible, and $`1`$ is a unit. The decomposition gives $`v\in \mathsf U`$ and a unitary transformation $`w`$ of $`X_0`$ such that $`s^{-1}=v\,\iota_{\mathfrak s,1}(w)`$, where the [embedding](../definitions/grh_embed_h.md) $`\iota_{\mathfrak s,1}(w)`$ acts by $`w`$ on $`X_0`$ and fixes the other standard basis vectors. Multiplying this identity on the right by $`s`$ and on the left by $`v^{-1}`$ gives $`\iota_{\mathfrak s,1}(w)s=v^{-1}`$. Thus $`u=\iota_{\mathfrak s,1}(w)s`$ belongs to $`\mathsf U`$ by closure under inversion. By associativity and [the invariance of the operator norm under left multiplication by an embedded middle-block unitary](grh_norm_embed_h_mul.md),
```math
\|uy\|_{\mathrm{op}}=\|\iota_{\mathfrak s,1}(w)(sy)\|_{\mathrm{op}}=\|sy\|_{\mathrm{op}}< T.
```
This yields the required weak inequality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FrameNorm.lean#L38-L42)

```lean
/-- If `besselSize` y ≤ T, then some u in the Bessel unipotent group 𝖴 has operator norm ‖uy‖ ≤
T. -/
lemma exists_norm_le_of_besselSize_le {T} (h : besselSize y ≤ T) : ∃ u ∈ besselU, ‖(u * y).1.1‖ ≤
  T := by
  choose s _ using exists_lt_of_ciInf_lt (h.trans_lt (lt_add_one T))
  choose _ _ w _ using exists_besselU_mul_toBesselH s⁻¹.2
  use embedH w * s, by simp_all [inv_eq_iff_eq_inv], by grind [norm_embedH_mul, mul_assoc]
```
