---
type: lemma
title: "Simultaneous archimedean approximation with an integral finite adelic remainder"
status: draft
source:
  kind: note
depends_on: [grh_exists_sub_mem_ud4, grh_one_le_first_minimum, grh_space_norm_apply_le, grh_exists_norm_sub_arch_coords_le]
uses_definitions: [grh_cm_type_2, grh_std_space_2, grh_vec_at_point, grh_arch_coords, grh_base_lattice, grh_first_minimum, grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_rat_near_of_mem_differentIdeal"
  module: "Lib.Adelic.Transference.MassBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Transference/MassBasic.lean"
  lines: "116-124"
  statement_hash: "7ef22bcc7fe3"
  proof_hash: "e63881a02b75"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Write $`W=V_E^\infty`$ for the set of infinite places and $`f=|W|=\#\mathrm{Inf}(E)`$ for their number. Let $`\mathcal O_E`$ be the ring of integers, $`\mathbb A_{E,f}`$ the ring of finite adeles, $`\widehat{\mathcal O}_E`$ its subring of adeles integral at every finite place, and $`\iota_f:E\to\mathbb A_{E,f}`$ the diagonal map. Suppose $`d\in\mathcal O_E`$ is nonzero and belongs to the different ideal of $`\mathcal O_E`$ over $`\mathbb Z`$. Then for every $`z:W\to\mathbb C`$ and every $`y\in\mathbb A_{E,f}`$, there exists $`a\in E`$ such that $`y-\iota_f(a)\in\widehat{\mathcal O}_E`$ and, for every $`w\in W`$,
```math
|z(w)-\Phi_w(a)|\le (2f)^2|\Phi_w(d)|.
```

## Proof

Since [every finite adele differs from a diagonal field element by an everywhere integral adele](grh_exists_sub_mem_ud4.md), choose $`r\in E`$ with $`y-\iota_f(r)\in\widehat{\mathcal O}_E`$. Take $`V=I_n`$ to be the [standard space](../definitions/grh_std_space_2.md) on the singleton index set $`n=\{*\}`$, so its matrix and adelic point $`x_V`$ are both the identity. Identify a vector in $`E^{\{*\}}`$ with its sole coordinate $`b\in E`$. Since the adelic point is the identity, the [adelic coordinates](../definitions/grh_vec_at_point.md) $`x_V^{-1}b`$ are the diagonal adele of $`b`$. Thus by the definitions of the [base lattice](../definitions/grh_base_lattice.md) $`L_V`$ and of the [archimedean coordinates](../definitions/grh_arch_coords.md) $`b\mapsto(x_V^{-1}b)_\infty`$, membership in $`L_V`$ is equivalent to $`\iota_f(b)\in\widehat{\mathcal O}_E`$, and the archimedean coordinate of $`b`$ at $`(w,*)`$ is $`\Phi_w(b)`$.

Each $`\Phi_w(d)`$ is nonzero because $`\Phi_w`$ is a field embedding and $`d\ne 0`$. Define $`u`$ in the complex Euclidean space indexed by $`W\times\{*\}`$ by
```math
u_{(w,*)}=\frac{z(w)-\Phi_w(r)}{\Phi_w(d)}.
```
Apply the [covering-radius bound for the archimedean image of the scaled base lattice](grh_exists_norm_sub_arch_coords_le.md) to $`V`$, $`d`$ and $`u`$. Since the index set of $`V`$ has cardinality one, this gives an element $`b\in L_V`$ satisfying
```math
\bigl\|u-\bigl(x_V^{-1}((2/d)b)\bigr)_\infty\bigr\|_2
\le \frac{(2f)^2}{\lambda_V},
```
where $`\lambda_V`$ is the [first minimum](../definitions/grh_first_minimum.md) of $`L_V`$ capped at $`1`$. The signature function of $`V`$ is identically one, so the [lower bound for the first minimum when all signs agree](grh_one_le_first_minimum.md) gives $`\lambda_V\ge 1`$. The right-hand side is therefore at most $`(2f)^2`$. Each coordinate's modulus is bounded by the Euclidean norm, since its square is one of the nonnegative terms in the sum of squares. Using the field homomorphism property of $`\Phi_w`$, we obtain for every $`w\in W`$
```math
\left|\frac{z(w)-\Phi_w(r)}{\Phi_w(d)}-\frac{2\Phi_w(b)}{\Phi_w(d)}\right|\le (2f)^2.
```
Set $`a=r+2b`$. Since $`b`$ lies in the base lattice, $`2\iota_f(b)\in\widehat{\mathcal O}_E`$ by closure under addition. Closure under subtraction gives
```math
y-\iota_f(a)=(y-\iota_f(r))-2\iota_f(b)\in\widehat{\mathcal O}_E.
```
Combining the two fractions in the coordinate bound gives numerator $`z(w)-\Phi_w(a)`$. Multiplying by the positive number $`|\Phi_w(d)|`$ and using multiplicativity of the complex modulus gives the required inequality at every $`w`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Transference/MassBasic.lean#L116-L124)

```lean
/-- Let d ≠ 0 lie in the different of the CM field E with f infinite places. For z ∈ ℂ^f and a
finite adele y there is a ∈ E with y − a integral and |z_w − a_w| ≤ (2f)²|d_w| at every
infinite place w. -/
lemma exists_rat_near_of_mem_differentIdeal {E} [Field.{0} E] [CMType E] {d} (hd : d ≠ 0)
    (hN' : d ∈ differentIdeal ℤ (𝓞 E)) (z : _ → ℂ) y : ∃ a, y - algebraMap E _ a ∈ Ô E ∧ ∀ w, ‖z w
    - Φ w a‖ ≤ (2 * numInfPlaces E) ^ 2 * ‖Φ w d‖ := (exists_sub_mem_Ô y).elim fun r o ↦
    ((stdSpace E Unit).exists_norm_sub_archCoords_le hd hN' (.toLp _ fun (w, _) ↦
  (z w - Φ w r) / Φ w d)).elim fun a ⟨e, h⟩ ↦
  ⟨r + 2 * _, by simpa [Space.vecAtPoint, sub_sub] using sub_mem o (nsmul_mem e 2 ()), fun w ↦ by
  grw [← one_le_firstMinimum, ← norm_apply_le _ (w, ())] at h
  simpa [archCoords, Space.vecAtPoint, div_mul_eq_mul_div, ← sub_div, hd, div_le_iff₀,
    sub_sub] using h⟩
```
