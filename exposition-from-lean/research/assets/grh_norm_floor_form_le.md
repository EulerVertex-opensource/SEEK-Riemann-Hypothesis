---
type: lemma
title: "Damped bound for the normalized complex floor form of a cut Bessel function"
status: draft
source:
  kind: note
depends_on: [grh_exists_gauge_is_head, grh_is_cut_complex_level, grh_enorm_floor_form_le, grh_form_majorant_sq_le, grh_volume_exponent_eq, grh_form_const_mul_lintegral_le, grh_minors_mem_of_size, grh_mem_unitri_group_of_mem_bessel_u, grh_level_gauge_measure_sfinite_and_right_invariant, grh_big_cell_measurable_and_conv_sfinite, grh_haar_ratio_spec]
uses_definitions: [lib_unitary_group_volume, grh_gauge, grh_place_2, grh_has_gaussian_integral, grh_form_const, grh_band_const, grh_shape_n, grh_damped_power, grh_shape_k, grh_head_weight, grh_is_cut_pair, grh_real_place_sizes, grh_form_modulus, grh_self_norm_product, grh_floor_form, grh_haar_ratio, grh_group_measure, grh_head_density, grh_form_majorant, grh_is_near, grh_form_integrand, grh_formalization_conventions, grh_pivot_modulus, grh_real_place_sizes_gauge]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsCutBessel.norm_floorForm_le"
  module: "New.RealPlace.ComplexShells"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/ComplexShells.lean"
  lines: "115-144"
  statement_hash: "64c7ff746bee"
  proof_hash: "d1c178dc7035"
---

## Statement

Let $`j,s\in\mathbb N`$, and let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic planes, a finite index set $`\kappa`$ for $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Write $`N=\varrho+1`$, $`k=|\kappa|`$, and $`r=2\varrho+k+1`$. Let $`G_1`$ be the complex unitary group of the Hermitian form with those hyperbolic planes, the identity on $`X_0`$, and the entry $`-1`$ on the remaining line.

Let $`I`$ be finite, let $`F,F_0\colon G_1\to\mathbb C^I`$ be continuous with the Euclidean norm on the target, let $`p,q\colon\mathbb N\to\mathbb C^\times`$, and let $`\rho,b\in\mathbb R`$. Let $`\mathrm{rep}`$ be a monoid homomorphism from the identity-form unitary group used as the source of the representation parameter of a [cut pair](../definitions/grh_is_cut_pair.md) to the unitary group on $`\mathbb C^I`$. Fix $`d\in\mathbb N`$ and assume that $`F`$ is a cut Bessel function for $`(\mathrm{rep},\rho,s,b,F_0,d)`$. This consists of the condition that $`(F_0,F)`$, with respective full and cut functions $`F_0,F`$, is a cut pair for $`(b,d,\mathrm{rep})`$, together with the condition that $`(\rho,s,b)`$ satisfies the [real-place size conditions](../definitions/grh_real_place_sizes.md) for $`\mathfrak s`$. The latter requires

```math
\rho=b^{6N+2},\qquad 8r\le\rho,\qquad k=s+3N+2,\qquad 10^9N^3< s,\qquad N^7\le k,\qquad 10^8\le\varrho,\qquad 2\le b.
```

Assume $`j\le\varrho`$ and $`I\ne\varnothing`$. Let $`y\in\mathbb C^\times`$ and $`\omega\colon G_1\to\mathbb C`$, with $`|\omega(x)|\le1`$ for every $`x\in G_1`$. Use the complex level $`L_{\mathbb C}`$ from the size data. Write $`\mathsf F_j(x;\omega)`$ for the [form modulus](../definitions/grh_form_modulus.md) of $`L_{\mathbb C}`$ for $`(p,q,F)`$, write $`\mathsf D^{\Gamma}_j(x)=\mathsf D_j(p,q,F,F;x)`$ for the [gauge-normalized self-norm product](../definitions/grh_self_norm_product.md) computed with a gauge $`\Gamma`$ of $`L_{\mathbb C}`$, and write $`\mathcal Q_j(\omega)`$ for the [floor form](../definitions/grh_floor_form.md) of $`L_{\mathbb C}`$ for $`(p,q,F)`$. Suppose that for every gauge $`\Gamma`$ of $`L_{\mathbb C}`$ for which $`p`$ is a head of length $`j`$, and every $`x\in G_1`$,

```math
\mathsf F_j(x;\omega)^2\le\left(\frac{\pi^2}{|y|^2}\right)^{k-1}\mathsf D^{\Gamma}_j(x).
```

This inequality is in $`[0,\infty]`$. The exponent is $`|\{i\in\kappa:i\ne k_0\}|=k-1`$, and the complex place has constant $`\pi^2`$ and modulus $`z\mapsto|z|^2`$. The head condition means that the inverse of $`\prod_{a=0}^{l-1}p(a)`$ lies in the gauge’s size-one set for every natural $`l\le j`$.

Write $`\mathrm{vol}U(m)=\prod_{a=0}^{m-1}2\pi^{a+1}/a!`$ for the [volume of the compact unitary group](../library/macdonald_volume_compact/definitions/lib_unitary_group_volume.md), and let $`\lambda_{\mathbb R}`$ be the real number underlying the level’s chosen [Haar ratio](../definitions/grh_haar_ratio.md) $`\lambda_{\mathrm{Haar}}`$. Set

```math
c_{\mathrm{cut}}=\frac{\mathrm{vol}U(k)/\mathrm{vol}U(r)}{(\lambda_{\mathbb R}|I|)^2},\qquad
\Theta_{\mathfrak s}=\frac{\mathrm{vol}U(k)}{\mathrm{vol}U(r)}\pi^{(2\varrho+1)k},\qquad
\ell_m(u)=u^m\min(1,u)^6,\qquad
H_{m,j}(v)=\prod_{l=0}^{j-1}\ell_m\!\left(\left|\prod_{a=0}^{l}v(a)\right|^{-1}\right).
```

Then

```math
|c_{\mathrm{cut}}\mathcal Q_j(\omega)|\le\Theta_{\mathfrak s}\,b^{2000N^9}\,\ell_{k-N^7}(|y|^{-1})\,H_{N^6,j}(p)H_{N^6,j}(q).
```

Empty products equal $`1`$. The hypothesis $`N^7\le k`$ ensures that the natural-number exponent $`k-N^7`$ is the ordinary difference. The floor form uses the convention that the Bochner integral of a nonintegrable function is zero.

## Proof

For $`v=p,q`$, put $`P_l(v)=\prod_{a=0}^{l-1}v(a)`$, and set $`H=H_{N^6,j}(p)H_{N^6,j}(q)`$. By [the common complex gauge for two heads](grh_exists_gauge_is_head.md) there is $`Y\ge\rho`$ such that both families are heads of length $`j`$ for the complex gauge $`\mathsf G_Y`$ of scale $`Y`$. The same result gives, for any $`R\ge\rho`$ that bounds $`|P_l(p)|`$ and $`|P_l(q)|`$ for all $`l\le j`$,

```math
Y^{N^6}\le R^{(N^6+6)(2j+1)}H.
```

Let $`\mathsf M`$ be the [group measure](../definitions/grh_group_measure.md) of $`L_{\mathbb C}`$ and let $`\kappa_j`$ be the level’s [head density](../definitions/grh_head_density.md) at $`j,p,q`$. By [the modulus bound for the floor form](grh_enorm_floor_form_le.md) and multiplicativity of the extended norm,

```math
\|c_{\mathrm{cut}}\mathcal Q_j(\omega)\|_e\le |c_{\mathrm{cut}}|\,\kappa_j\int_{G_1}^{-}\mathsf F_j(x;\omega)\,d\mathsf M(x).
```

Here the real factor $`|c_{\mathrm{cut}}|`$ is embedded in $`[0,\infty]`$. Also, [the cut property at the complex level](grh_is_cut_complex_level.md) shows that $`F`$ is cut for $`L_{\mathbb C}`$. Since the level’s unit is $`1`$, this supplies the Bessel condition of frequency $`1`$. If $`F(g)\ne0`$, the cut condition gives $`\xi`$ in the Bessel unipotent subgroup with $`\xi g\in B`$, where $`B`$ is the level’s box. By [the inclusion of the Bessel unipotent subgroup in every floor subgroup](grh_mem_unitri_group_of_mem_bessel_u.md), this $`\xi`$ belongs to the floor-$`j`$ unitriangular subgroup. Thus $`g`$ is [near at floor](../definitions/grh_is_near.md) $`j`$.

Fix $`x,g\in G_1`$. Write $`w_p,w_q`$ for the length-$`j`$ Weyl elements and $`d=w_q^{-1}w_p`$. In the [form integrand](../definitions/grh_form_integrand.md), let $`K_1,K_d`$ be the floor-$`(j+1)`$ upper averages of the kernels $`(u,v)\mapsto\langle F(u),F(v)\rangle`$ and $`(u,v)\mapsto\langle F(u),F(dv)\rangle`$, respectively. Set

```math
A(\sigma)=|K_1(\sigma g,\sigma gx)|,\qquad C(\tau)=|K_d(\tau w_p^{-1}g,\tau w_p^{-1}gx)|.
```

Both functions are measurable. Indeed, the kernels under the upper averages are jointly continuous in the translation and integration variables because $`F`$ and group multiplication are continuous. The complex level’s floor measures are s-finite by [s-finiteness of floor measures, part 1](grh_level_gauge_measure_sfinite_and_right_invariant.md). Their descending convolution defining the upper measure is therefore s-finite, so the complex-valued parameter integrals are measurable by [parts 6 and 1 of the convolution and parameter-integral results](grh_big_cell_measurable_and_conv_sfinite.md).

Write $`\theta_j`$ for the floor measure. Since $`|\omega(\sigma\tau^{-1})|\le1`$ and conjugation preserves modulus, the Bochner triangle inequality bounds the modulus of the inner $`\tau`$-integral by $`A(\sigma)\int^{-} C\,d\theta_j`$. Applying the same inequality to the outer $`\sigma`$-integral gives the bound

```math
\int^{-} A(\sigma)\left(\int^{-}C\,d\theta_j\right)d\theta_j(\sigma)
=\left(\int^{-}A\,d\theta_j\right)\left(\int^{-}C\,d\theta_j\right).
```

Each inequality also holds for a nonintegrable Bochner integrand, whose integral is zero by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The displayed factorization uses measurability of $`A`$. In particular, if $`\int^{-}C\,d\theta_j=\infty`$ and $`\int^{-}A\,d\theta_j=0`$, then $`A=0`$ almost everywhere, so the inner Bochner integral vanishes almost everywhere and the outer integral is zero. The two factors are exactly the [pivot moduli](../definitions/grh_pivot_modulus.md) at $`(g,gx)`$ and $`(w_p^{-1}g,w_p^{-1}gx)`$. Integrating their product against the stack measure in $`g`$ gives $`\mathsf F_j(x;\omega)\le\mathcal Q^+_j(x)`$, where $`\mathcal Q^+_j(x)`$ is the [form majorant](../definitions/grh_form_majorant.md) of $`L_{\mathbb C}`$ for $`(p,q,F,F)`$.

Set $`R=\rho^{9N}`$. The size hypotheses give $`\rho\ge1`$ and $`R\ge\rho`$. First suppose the partial-product bound at this $`R`$ fails. Fix $`x\in G_1`$. There can be no $`u\in G_1`$ for which $`\langle F(u),F(ux)\rangle\ne0`$ and both $`w_p^{-1}u`$ and $`w_q^{-1}ux`$ are near at floor $`j`$, where $`w_p,w_q`$ are the Weyl elements of length $`j`$. Indeed, the nonzero pairing implies $`F(u)\ne0`$ and $`F(ux)\ne0`$, so $`u`$ and $`ux`$ themselves are near. Use the [closed-disk gauge](../definitions/grh_real_place_sizes_gauge.md) $`\mathsf G_\rho`$ of scale $`\rho`$, whose size-$`i`$ set is the closed disk of radius $`\rho^i`$. Its box condition bounds the entries of every box representative by size one. Applying [the size bound for partial products of Weyl parameters](grh_minors_mem_of_size.md) to the near representatives of $`u`$ and $`w_p^{-1}u`$ puts $`P_l(p)`$ in the size-$`9N`$ disk for each $`l\le j`$. Applying it to $`ux`$ and $`w_q^{-1}ux`$ gives the same bound for $`P_l(q)`$. This contradicts the failure of the partial-product bound.

Now apply [the squared bound for the form majorant under a floor-volume cap](grh_form_majorant_sq_le.md) using the gauge $`\mathsf G_Y`$, with $`\sigma=0`$ and the floor mass bound $`V=\infty`$. The cut, Bessel, head, and near hypotheses hold as above, and $`j\le\varrho`$ by assumption. By construction, the complex level has every $`x\in G_1`$ as a position. Applying [the Haar normalization of the complex level](grh_haar_ratio_spec.md) to the stated real-place size data gives $`\mathsf M=\lambda_{\mathrm{Haar}}\,\mathbb P`$, where $`\mathbb P`$ is the designated Haar measure on $`G_1`$ and $`0<\lambda_{\mathrm{Haar}}<\infty`$. Since a finite positive scalar multiple of a Haar measure is a Haar measure, $`\mathsf M`$ is Haar. The floor mass inequality with bound $`V=\infty`$ and the condition $`1\le V`$ are automatic. The hypothesis asking for a floor-value set of volume at most $`\sigma`$ holds vacuously by the preceding contradiction. By [the computation of the volume exponent](grh_volume_exponent_eq.md) and the size condition $`10^9N^3< s`$, the volume exponent is $`s>0`$. Thus the bound for $`\mathcal Q^+_j(x)^2`$ has the zero factor $`0^s=0`$, and multiplication by zero in $`[0,\infty]`$ gives zero even with infinite factors. It follows that $`\mathcal Q^+_j(x)=\mathsf F_j(x;\omega)=0`$ for every $`x`$. The extended-norm bound gives $`|c_{\mathrm{cut}}\mathcal Q_j(\omega)|=0`$, which proves the result in this case because every factor on the right-hand side is positive.

It remains to treat the case where the partial-product bound holds at $`R=\rho^{9N}`$. Put $`a=|y|>0`$ and $`t=\max(1,\rho^{24}a)`$. Whenever $`t>1`$, it equals $`\rho^{24}a`$. Since $`k-1\ge s`$, $`t\ge1`$, and $`\pi\rho^{24}\ge1`$, we have

```math
(\pi/a)^{k-1}=\frac{(\pi\rho^{24})^{k-1}}{t^{k-1}}\le\frac{(\pi\rho^{24})^k}{t^s}.
```

The assumed squared estimate applies to $`\mathsf G_Y`$ because $`p`$ is a head for it. Squaring the preceding inequality, embedding the nonnegative coefficients in $`[0,\infty]`$, and multiplying by $`\mathsf D^{\mathsf G_Y}_j(x)`$ gives the squared estimate required by [the normalized integral bound for the cut Bessel form](grh_form_const_mul_lintegral_le.md) when $`t>1`$. Apply that lemma with $`W=F`$, $`f=\mathsf F_j(\cdot\,;\omega)`$, and $`\varepsilon=1`$. The squared quotient integral of $`F`$ is at most $`|I|`$ by the cut-pair condition. The other hypotheses are the frequency-one Bessel condition, the two heads, nearness on the nonzero locus of $`F`$, $`1\le t`$, and $`\mathsf F_j(\cdot\,;\omega)\le \mathcal Q^+_j`$. Combining with the extended-norm bound and using the order embedding of nonnegative reals into $`[0,\infty]`$ gives

```math
|c_{\mathrm{cut}}\mathcal Q_j(\omega)|\le\Theta_{\mathfrak s} Y^{10^9N^4}\rho^{24k}\frac{t^{9900000N^3}}{t^s}.
```

Set $`K=k-N^7`$, so $`k=N^7+K`$. From $`N\ge10^8+1`$ we get $`10^9N^4\le N^6`$ and $`N^7\ge 9900000N^3+3N+8`$. The second inequality follows from $`N^4\ge10^8`$ and $`3N+8\le11N^3`$. Using $`k=s+3N+2`$ therefore gives $`s\ge9900000N^3+K+6`$. Since $`t\ge1`$,

```math
\rho^{24k}\frac{t^{9900000N^3}}{t^s}
\le\rho^{24N^7}(\rho^{24}/t)^K(t^{-1})^6
\le\rho^{24N^7}\ell_K(a^{-1}).
```

The last inequality uses $`t\ge\rho^{24}a`$, $`t\ge1`$, and $`\rho^{24}\ge1`$, which give $`\rho^{24}/t\le a^{-1}`$ and $`t^{-1}\le\min(1,a^{-1})`$. Since $`Y\ge1`$, the gauge selection estimate now gives

```math
Y^{10^9N^4}\le Y^{N^6}\le\rho^{9N(N^6+6)(2j+1)}H.
```

Finally, $`2j+1\le2N`$ and $`\rho=b^{6N+2}`$. The resulting power of $`b`$ is at most $`2000N^9`$, because

```math
(6N+2)\bigl(24N^7+9N(N^6+6)(2j+1)\bigr)
\le 192N^8+144N^9+864N^3\le2000N^9.
```

As $`b\ge2`$ and all remaining factors are nonnegative, substitution yields the asserted bound.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/ComplexShells.lean#L115-L144)

```lean
/-- For a cut F, j ≤ ϱ, |ω| ≤ 1: if `Level.formModulus`² ≤ (π/|y|)^{2(k−1)}·`Gauge.selfNormProduct`
at all positions in every gauge with head p, then |`IsCutBessel.formConst`·𝓘_j(p, q; ω)| ≤ Θ
b^{2000n⁹} ℓ_{k−n⁷}(1/|y|) 𝗁(p)𝗁(q), with ℓ = `dampedPower`, 𝗁 = `headWeight` n⁶ j, n = ϱ+1. -/
lemma norm_floorForm_le [Nonempty I]
    (y : ℂˣ) {ω} (hω : ∀ x, ‖ω x‖ ≤ 1) (h : ∀ Γ : Gauge hF.complexLevel,
  Γ.IsHead j p → ∀ {x}, hF.complexLevel.formModulus j p q F x ω ^ 2 ≤
  (complexPlace.c / complexPlace.md y) ^ card {i // i ≠ 𝔰.k₀} * Γ.selfNormProduct j p q F F x) :
  ‖hF.formConst * hF.complexLevel.floorForm j p q F ω‖ ≤ 𝔰.bandConst * b ^ (2000 * 𝔰.n ^ 9) *
  dampedPower (𝔰.k - 𝔰.n ^ 7) ‖y.1‖⁻¹ * (headWeight (𝔰.n ^ 6) j p * headWeight (𝔰.n ^ 6) j q) := by
  obtain ⟨⟨_, _, hp, hq, Z⟩, c, _, _, _, ⟨_, N⟩, K, k⟩ := hF.exists_gauge_isHead j p q (𝔰.n ^ 6),
    hF.isCut_complexLevel, hF.ten_le, y.norm_pos, hF.two_le_b,
    exists_add_of_le hF.ten_pow_le_varrho, exists_add_of_le hF.pow_seven_le_k
  grw [← ofReal_le_ofReal_iff, ofReal_norm, enorm_mul, enorm_floorForm_le]
  obtain z | Z := not_or_of_imp (Z (ρ ^ (9 * 𝔰.n)) (by bound))
  have := (formMajorant_sq_le _ c c.1 hj hp (x := ·) ⟨⟩ (σ := 0) (by tauto) le_top
    c.isNear_of_ne_zero fun _ _ _ u v ↦ z.elim fun l m ↦ ⟨minors_mem_ofSize hF.gauge.hasMatSize_box
    hj u (c.isNear_of_ne_zero (by aesop)).choose_spec l m, minors_mem_ofSize hF.gauge.hasMatSize_box
    hj v (c.isNear_of_ne_zero (by aesop)).choose_spec l m⟩)
  simp_all [hF.volumeExponent_eq, hF.mul_cube_lt_s.ne_zero,
    (c.formModulus_le_formMajorant _).antisymm]
  let t := 1 ⊔ ρ ^ 24 * ‖y.1‖
  grw [hF.formConst_mul_lintegral_le hj c.1 (by simp [hF.lintegral_sq_cut_le]) zero_le_one hp hq
    c.isNear_of_ne_zero le_sup_left (fun _ ↦ c.formModulus_le_formMajorant hω) fun m ↦ ?_,
    (?_ : _ * _ ≤ 𝔰.n ^ 6), Z, ← (?_ : 9900000 * 𝔰.n ^ 3 + (K + 6) ≤ s), hj, dampedPower, k,
    ← (by simp [field, t] : ρ ^ 24 / t ≤ _⁻¹), ← (by simp [field, t]; bound : t⁻¹ ≤ 1 ⊓ _)]
  gcongr 1; simp [field, pow_add, div_pow, hF.rho_eq]; ring_nf
  simp [mul_assoc, ← pow_add]; gcongr
  any_goals first | clear Z; delta headWeight dampedPower bandConst volU; positivity
                  | rw [hF.k_eq, Shape.n, N] at *; lia | bound
  grw [h _ hp, hF.volumeExponent_eq.ge.trans tsub_le_self, max_eq_right (by grind)]
  gcongr 1
  simp (disch := finiteness) [← ofReal_norm, ← toReal_le_toReal, div_pow, field]
  ring_nf; repeat bound [two_le_pi]
```
