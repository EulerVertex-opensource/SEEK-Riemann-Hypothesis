---
type: lemma
title: "The standard form pulls back to J on rational vectors"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_vec_at_point, grh_std_form_2, grh_to_adele_2, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.stdForm_vecAtPoint"
  module: "Lib.Adelic.Unitary.SpaceBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceBasic.lean"
  lines: "64-65"
  statement_hash: "436d426ffa5b"
  proof_hash: "65fbd4feb297"
---

## Statement

Let $`E`$ be a CM number field with a CM type (a choice of complex embedding $`\Phi_w`$ for each infinite place $`w`$), and let $`\mathbb A_E=(\prod_w\mathbb C)\times\mathbb A_{E,f}`$ be its adele ring. Here $`\iota\colon E\to\mathbb A_E`$ is the [diagonal embedding](../definitions/grh_to_adele_2.md). Let $`n`$ be a finite index set and $`s\colon n\to\{\pm1\}`$. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. So $`J\in M_n(E)`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and they satisfy $`x^{\mathrm H}\,\iota(J)\,x=J_{s,\mathbb A}`$, where the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is the diagonal matrix with entries ($`s_i`$ at every infinite place, $`1`$ at the finite part). For $`y\in E^n`$ let $`x_V^{-1}y=x^{-1}\,\iota(y)`$ be its [adelic coordinates at the point](../definitions/grh_vec_at_point.md). Then for all $`y,z\in E^n`$,

```math
(x_V^{-1}y)^\star\cdot\bigl(J_{s,\mathbb A}\,(x_V^{-1}z)\bigr)=\iota\bigl(y^\star\cdot(Jz)\bigr).
```

Here $`v\cdot w=\sum_i v_iw_i`$ is the dot product, and juxtaposition of a matrix and a vector is the matrix–vector product. The involution $`\star`$ on $`\mathbb A_E^n`$ is applied componentwise, using the involution of the ring $`\mathbb A_E`$: complex conjugation at the infinite places and, on the finite part, the involution of $`\mathbb A_{E,f}`$ induced by CM conjugation. The involution $`\star`$ on $`E^n`$ is componentwise CM conjugation.

## Proof

The Gram identity $`x^{\mathrm H}\iota(J)x=J_{s,\mathbb A}`$ gives $`(x^{-1})^{\mathrm H}J_{s,\mathbb A}\,x^{-1}=\iota(J)`$, so the left side equals $`\iota(y)^\star\cdot(\iota(J)\,\iota(z))`$, with $`\iota`$ applied coordinatewise. This is $`\iota\bigl(y^\star\cdot(Jz)\bigr)`$, because $`\iota`$ is a ring homomorphism commuting with the involutions.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceBasic.lean#L64-L65)

```lean
lemma stdForm_vecAtPoint y z : star (V.vecAtPoint y) ⬝ᵥ stdForm E s *ᵥ V.vecAtPoint z =
  star y ⬝ᵥ V.J *ᵥ z := by simp [star_mulVec_dotProduct]; simp [dotProduct]
```
