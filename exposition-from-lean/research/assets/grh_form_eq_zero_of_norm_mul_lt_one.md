---
type: lemma
title: "Vanishing of the Hermitian pairing for lattice vectors with length product below one"
status: draft
source:
  kind: note
depends_on: [grh_std_form_vec_at_point]
uses_definitions: [grh_base_lattice, grh_arch_coords, grh_cm_type_2, grh_to_adele_2, grh_space_2, grh_std_form_2, grh_vec_at_point]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.form_eq_zero_of_norm_mul_lt_one"
  module: "Lib.Adelic.Reduction.FirstMinimum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/FirstMinimum.lean"
  lines: "65-70"
  statement_hash: "1321ca6a439e"
  proof_hash: "2840c52ee8cb"
---

## Statement

Let $`E`$ be a CM number field with a [CM type structure](../definitions/grh_cm_type_2.md), a chosen complex embedding $`\Phi_w\colon E\to\mathbb C`$ inducing each infinite place $`w\in V_E^\infty`$. Let $`I`$ be a finite index set and $`s\colon I\to\mathbb Z^\times`$. Write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, let $`\iota\colon E\to\mathbb A_E`$ be the [diagonal embedding](../definitions/grh_to_adele_2.md) using the $`\Phi_w`$ at infinity, and write $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ indexed by $`I`$ with signs $`s`$. Its data are $`J\in\mathrm{Mat}_I(E)`$ and $`x\in\mathrm{GL}_I(\mathbb A_E)`$ satisfying $`x^*\iota(J)x=J_{s,\mathbb A}`$, where $`\iota`$ acts entrywise and the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s(i))`$ at each infinite place and the identity on the finite adelic component.

For $`y\in E^I`$, let $`x^{-1}y=x^{-1}\iota(y)`$ be its [adelic coordinates](../definitions/grh_vec_at_point.md). Write $`(x^{-1}y)_f`$ for its finite component and $`(x^{-1}y)_w`$ for its component at $`w\in V_E^\infty`$. The [base lattice](../definitions/grh_base_lattice.md) and the [archimedean coordinate map](../definitions/grh_arch_coords.md) are

```math
L_V=\{y\in E^I:(x^{-1}y)_f\in\widehat{\mathcal O}_E^I\},
\qquad
(x^{-1}y)_\infty=\bigl((x^{-1}y)_{w,i}\bigr)_{(w,i)\in V_E^\infty\times I},
```

with the Euclidean norm on $`\mathbb C^{V_E^\infty\times I}`$. If $`a,b\in L_V`$ satisfy $`\|(x^{-1}a)_\infty\|_2\,\|(x^{-1}b)_\infty\|_2<1`$, then $`a^*Jb=0`$ in $`E`$, where $`a^*`$ denotes the transpose with the CM involution applied entrywise.

## Proof

Put $`q=a^*Jb`$, so that $`\iota(q)=(x^{-1}a)^*J_{s,\mathbb A}(x^{-1}b)`$. Its finite component $`\sum_i\overline{(x^{-1}a)_{f,i}}\,(x^{-1}b)_{f,i}`$ lies in $`\widehat{\mathcal O}_E`$, so $`q`$ is an algebraic integer, and at every infinite place the Cauchy–Schwarz inequality with $`|s(i)|=1`$ gives $`|\Phi_w(q)|\le\|(x^{-1}a)_\infty\|_2\,\|(x^{-1}b)_\infty\|_2<1`$. An algebraic integer whose absolute values at all infinite places are below $`1`$ is $`0`$, since its norm is a rational integer of absolute value below $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/FirstMinimum.lean#L65-L70)

```lean
/-- If a, b lie in the lattice of V and ‖a‖‖b‖ < 1, then h(a,b) = aᴴJb = 0. -/
lemma form_eq_zero_of_norm_mul_lt_one {a b} (ha : a ∈ V.baseLattice) (hb :
  b ∈ V.baseLattice) (h : ‖V.archCoords a‖ * ‖V.archCoords b‖ < 1) : star a ⬝ᵥ V.J *ᵥ b = 0 :=
  eq_zero_of_norm_Φ (by simp_all [↓← stdForm_vecAtPoint, ↓← algebraMap_mem_Ô,
  ↓← toAdele_apply_snd, mul_mem (star_mem_Ô _)]) fun w ↦ by
  grw [← h, norm_eq, norm_eq, ← Real.sum_mul_le_sqrt_mul_sqrt, ← subset_univ ({w} ×ˢ ⊤)]
  simp [↓← toAdele_apply_fst, ↓← stdForm_vecAtPoint, norm_sum_le_of_le, abs_unit_intCast]
```
