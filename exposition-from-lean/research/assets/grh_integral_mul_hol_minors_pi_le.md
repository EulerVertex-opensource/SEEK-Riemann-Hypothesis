---
type: lemma
title: "Positivity and a weighted integral bound for holomorphic minor products"
status: draft
source:
  kind: note
depends_on: [grh_gap_integral_tail_le, grh_formal_degree_pos, grh_norm_ds_coeff_le_pow, grh_is_hol_of_weight_hol_minors_pi, grh_two_mul_lowest_k_type, grh_is_k_highest_ds_generator, grh_gap_is_unitary_casimir_ge_ds_action, grh_gap_casimir_bound, grh_gap_is_hol_of_weight_coeff_map, grh_ds_coeff_inv, grh_circle_mean_hol_minors_pi, grh_ds_coeff_one, grh_abs_two_rho_le]
uses_definitions: [grh_is_pos_first_order, grh_is_k_dominant, grh_has_hol_gap, grh_hol_minors_pi, grh_max_op_norm, grh_formal_degree, grh_g_inf_2, grh_haar_u, grh_ds_coeff, grh_has_large_gap, grh_hol_minors, grh_ds_action]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "integral_mul_holMinorsPi_le"
  module: "New.Rows.SparseThetaSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/SparseThetaSum.lean"
  lines: "30-56"
---

## Statement

Let $`E`$ be a number field with $`f`$ infinite places, $`n`$ a nonempty finite index set, $`s\colon n\to\mathbb Z^\times`$ a sign function, and $`o`$ a [positive-first order](../definitions/grh_is_pos_first_order.md) for $`s`$. Let $`m\in\mathbb N`$ and $`B\in\mathbb R`$ satisfy $`2 f |n|^3 \le m \le B`$ and $`10^{13} \le B`$. Let $`k, w`$ be archimedean weight families such that at every infinite place $`\tau`$, both $`k(\tau)`$ and $`w(\tau)`$ are $`K`$-dominant [↗](../definitions/grh_is_k_dominant.md) for $`(s,o)`$ and have [holomorphic gap](../definitions/grh_has_hol_gap.md) $`300m`$, and $`|k(\tau,i)| \le B`$ for all $`\tau, i`$.

Equip the [archimedean unitary group](../definitions/grh_g_inf_2.md) $`G_\infty(E,s)`$ with the product of the local [Cayley-chart measures](../definitions/grh_haar_u.md), denoted by $`dh`$.

1. $`\int_{G_\infty(E,s)} |\mathrm{holMinorsPi}_{s,k}(h)|^2\,dh > 0`$, where $`\mathrm{holMinorsPi}`$ is the [product of holomorphic minors](../definitions/grh_hol_minors_pi.md);
2. for every continuous function $`A\colon G_\infty(E,s)\to\mathbb C`$, every $`C\in\mathbb R`$, and every $`N\in\mathbb N`$ with $`N \le 6m`$ such that $`|A(h)| \le C\,(\mathrm{maxOpNorm} h)^N`$ for all $`h`$ (where $`\mathrm{maxOpNorm}`$ is the [maximum operator norm](../definitions/grh_max_op_norm.md)), the product $`A \cdot \mathrm{holMinorsPi}_{s,w}`$ is integrable and

   $`\displaystyle \left\|\int_{G_\infty(E,s)} A(h)\,\mathrm{holMinorsPi}_{s,w}(h)\,dh\right\| \le C\,B^{7m}\int_{G_\infty(E,s)} |\mathrm{holMinorsPi}_{s,k}(h)|^2\,dh.`$

## Proof

Fix an infinite place $`\tau`$ and take $`u=k(\tau)`$ or $`u=w(\tau)`$. Put $`d=|n|`$, let $`r_i`$ be the one-based rank of $`i`$ in increasing order of $`o`$, and set $`\ell_i=2u_i+d+1-2r_i`$. We claim that $`\ell`$ has a [large gap relative](../definitions/grh_has_large_gap.md) to $`8m`$ and that its [discrete-series matrix coefficient](../definitions/grh_ds_coeff.md) $`\psi_{\ell/2}`$ equals the [local holomorphic minor quotient](../definitions/grh_hol_minors.md) of weight $`u`$ on $`U(\mathrm{diag}s)`$.

Within each sign block, $`u_i`$ is nonincreasing in $`r_i`$, so $`\ell_i`$ is strictly decreasing. Also $`\ell_i+d-1=2(u_i+d-r_i)`$ is even. If $`s_i=1`$ and $`s_j=-1`$, then $`(\ell_j-\ell_i)/2=u_j-u_i-(r_j-r_i)\ge 300m-(d-1)`$. Since $`f\ge1`$ and $`d\ge1`$, we have $`m\ge2d^3`$ and $`292m\ge584d^3>500d^3+d+1`$. Thus $`300m>500d^3+8m+d+1`$, the entries are distinct across signs, and the opposite-sign half-gap exceeds $`500d^3+8m`$.

To identify the coefficient, observe that $`-o`$ and $`\ell`$ order same-sign pairs alike and opposite-sign pairs oppositely. The signed count $`d+1-2r_i`$ for $`-o`$ therefore equals the same-sign count for $`\ell`$ minus its opposite-sign count, where each count is the number of smaller entries minus the number of larger ones. The [formula for twice the lowest](grh_two_mul_lowest_k_type.md) $`K`$-type now gives $`2\Lambda_i=2u_i`$. By the [highest-weight property of the generator](grh_is_k_highest_ds_generator.md), $`x=\psi_{\ell/2}`$ has weight $`u`$ and $`E_{ab}x=0`$ whenever $`o_a< o_b`$ and $`s_a=s_b`$. Here $`E_{ab}`$ acts by the [complexified right derivative](../definitions/grh_ds_action.md).

Suppose some $`E_{ab}x\ne0`$ with $`o_a< o_b`$, and choose such a pair maximizing $`o_b-o_a`$. Then $`s_a=1`$ and $`s_b=-1`$. The vector $`y=E_{ab}x`$ has weight $`u+e_a-e_b`$ by the diagonal commutator relations. Every compact raising operator $`E_{ij}`$ kills $`y`$ because it kills $`x`$ and each nonzero term of $`[E_{ij},E_{ab}]=\delta_{ja}E_{ib}-\delta_{bi}E_{aj}`$ has strictly larger order difference and hence kills $`x`$ as well. Thus $`y`$ is $`K`$-highest. The large gap gives the [Casimir lower bound on the coefficient module](grh_gap_is_unitary_casimir_ge_ds_action.md), so the [weight bound for a nonzero](grh_gap_casimir_bound.md) $`K`$-highest vector with $`\nu=e_a-e_b`$ gives $`0\le d^3+2+\ell_a-\ell_b`$. This contradicts $`\ell_b-\ell_a\ge 2(500d^3+8m)`$. Hence all the raising operators for $`o`$ kill $`x`$.

Evaluation at $`g`$ defines a coefficient map on this module. Its values on each smooth function vary continuously with $`g`$, and differentiation along $`g\exp(tY)`$ evaluates the right derivative at $`g\exp(tY)`$. The [holomorphicity theorem for coefficient maps](grh_gap_is_hol_of_weight_coeff_map.md), applied to one factor with all auxiliary signs positive, makes $`F(g)=x(g)`$ holomorphic of weight $`u`$. For $`|z|=1`$ put $`D=\mathrm{diag}(z^{o_i})`$ and $`\chi(D)=\prod_i D_{ii}^{u_i}`$. Right equivariance gives $`F(g^{-1}D^{-1})=\chi(D)^{-1}F(g^{-1})`$. By [inversion symmetry](grh_ds_coeff_inv.md), conjugating gives $`F(Dg)=\chi(D)F(g)`$. Thus the integrand in the [circle mean formula](grh_circle_mean_hol_minors_pi.md) is constant with value $`F(g)`$. Since $`o`$ is positive-first and $`u`$ is $`K`$-dominant, the formula identifies this mean with the local minor quotient times $`F(1)`$, and [normalization at the identity](grh_ds_coeff_one.md) gives $`F(1)=1`$. This proves the claimed identity for both weights.

Write $`d_\tau`$ for the [formal degree](../definitions/grh_formal_degree.md) of the parameter for $`k(\tau)`$. By [positivity of the formal degree](../assets/grh_formal_degree_pos.md), $`d_\tau>0`$. Its reciprocal is the integral of the squared modulus of the local minor. Taking the product over the infinite places gives $`\int |\mathrm{holMinorsPi}_{s,k}|^2 = \prod_\tau d_\tau^{-1} > 0`$.

For part 2, set $`c=10|n|^3`$ and use the operator norm on each factor. For any $`h`$, choose a place $`a`$ with $`\mathrm{maxOpNorm}(h)=\|h_a\|`$. Since $`c+N\le 10|n|^3+6m\le 500|n|^3+8m`$, the [discrete-series decay bound](../assets/grh_norm_ds_coeff_le_pow.md) applies to the coefficients for $`w`$ with exponent $`c+N`$ at $`a`$ and exponent $`c`$ at every other place. The factor $`\|h_a\|^N`$ from the bound on $`A`$ cancels the extra denominator power at $`a`$, giving

```math
|A(h)\,\mathrm{holMinorsPi}_{s,w}(h)|
\le C\,2^N\prod_\tau \left(\frac{2}{\|h_\tau\|}\right)^c.
```

The doubled parameter for $`k(\tau)`$ is $`2k(\tau)+2\rho`$, where $`2\rho_i=d+1-2r_i`$. The bounds $`|k(\tau,i)|\le B`$ and $`|2\rho_i|\le |n|`$ bound its entries in absolute value by $`L=2\lfloor B\rfloor+|n|`$. Since $`c>8|n|^2`$, the [discrete-series tail integral bound](../assets/grh_gap_integral_tail_le.md) gives integrability of $`(2/\|h_\tau\|)^c`$ and bounds its integral by $`d_\tau^{-1}\,8K^{2|n|^2}2^c`$, where $`K=2000(|n|+L+1)^6`$. Thus the majorant is integrable under the product measure. The [holomorphicity of the minor product](../assets/grh_is_hol_of_weight_hol_minors_pi.md) for $`w`$ gives continuity, so its product with $`A`$ is measurable and hence integrable by the majorant.

Integrating the majorant bounds the norm of the integral by $`C\,2^{N+cf}(8K^{2|n|^2})^f\prod_\tau d_\tau^{-1}`$. Here $`C\ge 0`$ by the bound on $`A`$ at the identity. Since $`cf\le 5m`$, $`N\le 6m`$, $`f\le m`$, $`2f|n|^2\le m`$, and $`|n|+L+1\le 5B`$, we have

```math
2^{N+cf}(8K^{2|n|^2})^f
\le \left(2^{11}\cdot 8\cdot 2000(5B)^6\right)^m
\le B^{7m},
```

where the last inequality uses $`B\ge 10^{13}`$. Substituting $`\prod_\tau d_\tau^{-1}=\int |\mathrm{holMinorsPi}_{s,k}|^2`$ gives the claimed bound.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/SparseThetaSum.lean#L30-L56)

```lean
lemma integral_mul_holMinorsPi_le : 0 < ∫ h, ‖holMinorsPi s k h‖ ^ 2 ∧ ∀ A, Continuous A → ∀ᵉ (C)
  (N ≤ 6 * m), (∀ h, ‖A h‖ ≤ C * maxOpNorm h ^ N) → Integrable (A * holMinorsPi s w) ∧
  ‖∫ h, A h * holMinorsPi s w h‖ ≤ C * B ^ (7 * m) * ∫ h, ‖holMinorsPi s k h‖ ^ 2 := by
  obtain ⟨_, _, q, _⟩ := @card_pos n _ _, le_of_mul_le_of_one_le_right hn card_pos,
    (card n).pow_le_pow_right card_pos (2).le_succ, (card n).le_mul_self
  let c := 2 * card n ^ 3 * 5; choose b e using
    (dsCoeff_eq_holMinors ho (8 * m) (300 * m) · · · (by lia))
  choose i t using fun τ ↦ integral_tail_le (hg := b _ (hd τ) (hk τ)) (L := 2 * ⌊B⌋₊ + card n)
    (fun a ↦ by grw [Pi.add_apply, abs_add_le, abs_twoRho_le, ← Nat.le_floor (n := (k τ a).natAbs)]
    <;> simp [*]) c (by lia)
  obtain ⟨_, P⟩ := (isHolOfWeight_holMinorsPi ho hu).continuous, univ.prod_pos fun τ _ ↦
    formalDegree_pos (b _ (hd τ) (hk τ))
  refine have I := by simp [holMinorsPi, formalDegree, prod_pow,
      ← integral_fintype_prod_volume_eq_prod, *]
    ⟨(inv_pos.2 P).trans_eq I, fun A a C N hN H ↦ have := by simpa using (norm_nonneg _).trans (H 1)
      have j := (Integrable.fintype_prod i).const_mul (C * 2 ^ N * ∫ h, ‖holMinorsPi s k h‖ ^ 2)
      (imp_and.2 ⟨j.mono' (by fun_prop), (norm_integral_le_of_norm_le j · |>.trans ?_)⟩) (.of_forall
      fun h ↦ (IsGreatest.pi_norm (h · |>.1.1)).1.elim fun a z ↦ (norm_mul_le ..).trans ?_)⟩
  grw [integral_const_mul, (integral_fintype_prod_eq_prod _).trans_le (prod_le_prod₀ (by
    intros; rw [formalDegree]; positivity) fun τ _ ↦ t τ), mul_right_comm, mul_assoc C, prod_const,
    q, pow_mul' 2, le_self_pow₀ (a := 8), ← mul_pow, ← mul_pow, ← pow_mul', card_univ,
    hn, hN, pow_mul, ← mul_pow, pow_mul B, (?_ : _ + 1 ≤ 5 * B)] <;> try bound
  gcongr; field; bound
  rify at *; grind [Nat.floor_le]
  grw [H, holMinorsPi, norm_prod, fun τ ↦ (e _ (hu τ) (hw τ) _ ▸ norm_dsCoeff_le_pow (by tauto)
    (c := c + ite (τ = a) N 0) (by rify at *; grind) _ :)]
  simp [pow_add, ← z, div_pow, field, -mul_ite, ← I]
```
