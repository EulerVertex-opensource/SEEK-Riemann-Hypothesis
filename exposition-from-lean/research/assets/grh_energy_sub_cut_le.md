---
type: lemma
title: "Energy bound for the difference between full and cut Bessel amplitude sums"
status: draft
source:
  kind: note
depends_on: [grh_summable_amplitude, grh_unip_covolume_pos, grh_amplitude_abs_lt_top_and_cut_le, grh_card_res_field_eq_level_prime, grh_continuous_bessel_kernel, grh_exists_cutoff_class_unip, grh_is_box_partition_epsilon]
uses_definitions: [grh_energy, grh_amplitude_sum, grh_bessel_energy, grh_g_res, grh_column_dim, grh_amplitude, grh_filling_2, grh_stably_unram, grh_filling_is_admissible, grh_filling_classes, grh_bessel_coord, grh_terms_over, grh_unip_covolume, grh_rat_to_inf, grh_class_cutoff, grh_bessel_kernel, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.energy_sub_cut_le"
  module: "New.Filling.SchurTest"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/SchurTest.lean"
  lines: "43-58"
  statement_hash: "a8695166fead"
  proof_hash: "bdfbcd726bdc"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak{s}`$ be a shape, with $`\varrho`$ hyperbolic planes, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak{s}`$ over $`E`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity (that is, $`E`$ is [stably unramified](../definitions/grh_stably_unram.md)) and that $`S`$ is [admissible](../definitions/grh_filling_is_admissible.md).

Write $`\mathcal C_S`$ for the finite set of column [double cosets](../definitions/grh_filling_classes.md), $`\mathsf G_S`$ for the finite [residue group](../definitions/grh_g_res.md), and $`I_S`$ for the set of [Bessel coordinate tuples](../definitions/grh_bessel_coord.md), the product of the local Bessel coordinate sets over the infinite places. For any subset $`U`$ of the rational unitary group $`G_S(E)`$ and any subset $`\Omega\subseteq\mathsf G_S`$, let $`A_{S,\mathrm{full},U}`$ and $`A_{S,\mathrm{cut},U}`$ be the two [amplitude sums](../definitions/grh_amplitude_sum.md). For $`\sigma\in\{\mathrm{full},\mathrm{cut}\}`$ their values at $`(c,s,d)\in\mathcal C_S\times\mathsf G_S\times\mathcal C_S`$ are

```math
A_{S,\sigma,U}(c,s,d)=\sum_{\gamma\in U\cap \mathcal T(c,s,d)} A_{S,\sigma}(c,d,\gamma)\in\ell^2(I_S\times I_S;\mathbb C),
```

where $`\mathcal T(c,s,d)`$ is the set of [terms](../definitions/grh_terms_over.md) over $`(c,s,d)`$ and $`A_{S,\sigma}`$ is the [Bessel amplitude](../definitions/grh_amplitude.md) on side $`\sigma`$. The group $`G_S(E)`$ is the unitary group over $`E`$ of the form with $`\varrho`$ hyperbolic planes and middle Gram matrix $`\mathrm{diag}(I_{|\kappa|},-N)`$, where $`N`$ is the prime of $`S`$. Let $`b`$ be the real scale of $`S`$, put $`\nu=d_{\mathrm{unip}}(S)`$, the [unipotent covolume](../definitions/grh_unip_covolume.md), and let $`d_1=|\overline{\mathcal S}|\,|\mathcal C_S|\,|I_S|`$ be the [Bessel energy](../definitions/grh_bessel_energy.md), where $`\overline{\mathcal S}`$ is the reduction image of the intersection of the finite adelic Bessel subgroup with the lattice stabilizer. Then

```math
\mathcal E_S(A_{S,\mathrm{full},U}-A_{S,\mathrm{cut},U},\Omega)
=\frac{1}{\nu^2}\sum_{c,d\in\mathcal C_S}\sum_{s\in\Omega}\bigl\|A_{S,\mathrm{full},U}(c,s,d)-A_{S,\mathrm{cut},U}(c,s,d)\bigr\|^2
\le b^{-30}d_1,
```

where $`\mathcal E_S`$ is the [energy](../definitions/grh_energy.md).

## Proof

Set $`k=|\kappa|`$, let $`f`$ be the number of infinite places of $`E`$, and put $`D=A_{S,\mathrm{full},U}-A_{S,\mathrm{cut},U}`$. Fix $`c\in\mathcal C_S`$ and $`s\in\mathsf G_S`$, and for each $`d\in\mathcal C_S`$ write $`X_d=U\cap\mathcal T(c,s,d)`$. On the archimedean product $`G_\infty=\prod_{v\mid\infty}G_1`$, use the product of the prescribed measures on the factors. Write $`\mu`$ for this measure, $`\gamma_\infty`$ for the [rescaled archimedean image](../definitions/grh_rat_to_inf.md) of $`\gamma`$, and $`\beta_c`$ for the [class cutoff](../definitions/grh_class_cutoff.md) of $`c`$. For $`\gamma\in X_d`$, put

```math
w_{c,d,\gamma}(y)=\beta_c(y)\beta_d(\gamma_\infty^{-1}y)\in[0,\infty].
```

Write $`K_\gamma^\sigma(y)=\mathcal K_{S,\sigma}(\gamma,y)`$ for the [Bessel kernel](../definitions/grh_bessel_kernel.md) on side $`\sigma`$. Its $`(i,j)`$ coordinate is $`W_i^\sigma(y)\overline{W_j^\sigma(\gamma_\infty^{-1}y)}`$, where $`W_i^\sigma(y)`$ is the product over $`v`$ of the $`i_v`$ coordinates of the local Bessel functions on that side. The amplitude $`A_{S,\sigma}(c,d,\gamma)`$ is the Bochner integral of $`w_{c,d,\gamma}^{\mathbb R}K_\gamma^\sigma`$. Here $`w^{\mathbb R}`$ denotes the real conversion of $`w`$ in item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Write $`\|\cdot\|_e`$ for the norm viewed in $`[0,\infty]`$.

For both sides, the first conclusion of the [uniform Bessel bounds and absolute convergence of amplitudes](grh_amplitude_abs_lt_top_and_cut_le.md) gives

```math
\sum_{\gamma\in X_d}\int_{G_\infty}^{-} w_{c,d,\gamma}(y)\|K_\gamma^\sigma(y)\|_e\,d\mu(y)<\infty.
```

Each nonnegative term is bounded by this sum and is therefore finite. For each class $`a\in\{c,d\}`$, the [counting-cutoff existence theorem](grh_exists_cutoff_class_unip.md) applied to the frame-fixing subgroup of the class unipotent group gives measurability of the chosen counting cutoff. Since $`E`$ contains a primitive $`5040`$th root of unity and $`S`$ is admissible, the [box-partition theorem](grh_is_box_partition_epsilon.md) ensures that the chosen second factor is a box partition for $`a`$ and hence is measurable. Their product $`\beta_a`$ is therefore measurable. Left translation by $`\gamma_\infty^{-1}`$ is continuous, so $`y\mapsto\beta_d(\gamma_\infty^{-1}y)`$ is measurable. Its product with $`\beta_c`$ is the measurable weight $`w_{c,d,\gamma}`$, whose real conversion is also measurable. The kernel is continuous by the [continuity of the Bessel kernel for a fixed rational element](grh_continuous_bessel_kernel.md), so it is strongly measurable in the finite-dimensional target. Thus the integrability of scalar multiplication by the real conversion of a nonnegative weight gives Bochner integrability of both amplitude integrands. Subtracting their integrals gives the integral of $`w_{c,d,\gamma}^{\mathbb R}(K_\gamma^{\mathrm{full}}-K_\gamma^{\mathrm{cut}})`$. The norm bound for a Bochner integral and the extended norm bound for scalar multiplication by a real conversion now give

```math
\|A_{S,\mathrm{full}}(c,d,\gamma)-A_{S,\mathrm{cut}}(c,d,\gamma)\|_e
\le\int_{G_\infty}^{-}w_{c,d,\gamma}(y)\|K_\gamma^{\mathrm{full}}(y)-K_\gamma^{\mathrm{cut}}(y)\|_e\,d\mu(y).
```

By the [absolute summability of Bessel amplitudes over a reduction fiber](grh_summable_amplitude.md), both vector series over $`X_d`$ are summable. Hence $`D(c,s,d)`$ is the sum of the termwise differences. The triangle inequality for a summable series bounds its extended norm by the sum of the displayed integrals. Summing this bound over $`d`$ and applying the second conclusion of the [integrated cutoff error bound](grh_amplitude_abs_lt_top_and_cut_le.md) yields

```math
\sum_{d\in\mathcal C_S}\|D(c,s,d)\|_e\le \max\!\left(\frac{\nu}{2}b^{-k^3 f},0\right).
```

By the [positivity of the unipotent covolume](grh_unip_covolume_pos.md) and the bound $`b\ge 1`$ from the defining properties of $`S`$, the right side is the image in $`[0,\infty]`$ of a finite nonnegative real number. Finite sums of extended norms are the images of the corresponding real sums, so $`\sum_{d\in\mathcal C_S}\|D(c,s,d)\|\le (\nu/2)b^{-k^3 f}`$. The square of a sum of nonnegative numbers dominates the sum of their squares. Dividing by $`\nu^2`$ therefore gives

```math
\frac{1}{\nu^2}\sum_{d\in\mathcal C_S}\|D(c,s,d)\|^2\le \frac14 b^{-2k^3 f}.
```

Reorder the finite sums in the energy and enlarge the $`s`$-sum from $`\Omega`$ to $`\mathsf G_S`$, using nonnegativity. The result is

```math
\mathcal E_S(D,\Omega)\le\frac{|\mathcal C_S|\,|\mathsf G_S|}{4}b^{-2k^3 f}.
```

The matrix size in $`\mathsf G_S`$ is $`m=2\varrho+k+1`$, from the two sets of $`\varrho`$ hyperbolic basis vectors and the $`k+1`$ middle vectors. Let $`g_i`$ for $`i=0,1`$ be the level primes of $`S`$. The definition of $`\mathsf G_S`$ gives one general linear group over the residue field at each chosen place above $`g_i`$. There are $`f`$ such places for each $`i`$ by the defining properties of $`S`$, and each residue field has size $`g_i`$ because [the residue field at a chosen place has order equal to the level prime](grh_card_res_field_eq_level_prime.md). Over a field of size $`g_i`$, invertible $`m\times m`$ matrices form a subset of all $`g_i^{m^2}`$ matrices, which is the cardinality bound for the general linear group over a finite commutative ring. Multiplying the bounds and using $`g_0g_1\le b^{23}`$ from the defining properties of $`S`$ gives

```math
|\mathsf G_S|\le (g_0g_1)^{fm^2}\le b^{23fm^2}.
```

The filling inequalities $`1000(2\varrho+2)\le k\le f`$ imply $`k\ge2000`$, $`m\le2k`$, and $`f\ge1`$. Consequently

```math
23fm^2+30\le92fk^2+30\le122fk^2\le2k^3 f.
```

Since $`b\ge1`$, this proves $`|\mathsf G_S|b^{-2k^3 f}\le b^{-30}`$. Finally, $`\overline{\mathcal S}`$ is a subgroup of the finite group $`\mathsf G_S`$ and contains the identity, and $`I_S`$ is nonempty because every local Bessel coordinate set is nonempty. Hence $`d_1=|\overline{\mathcal S}|\,|\mathcal C_S|\,|I_S|\ge |\mathcal C_S|`$. The energy bound above is at most $`\tfrac14|\mathcal C_S|b^{-30}\le d_1 b^{-30}`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/SchurTest.lean#L43-L58)

```lean
/-- Under `Filling.IsAdmissible`, for any set U of rational terms and any Ω, the family A_U − A♭_U,
the difference of the amplitude sums for the Bessel functions and for their cuts, has energy
over Ω at most b⁻³⁰d₁, d₁ = `Filling.besselEnergy`. -/
lemma energy_sub_cut_le : energy (S.amplitudeSum U - S.amplitudeSum (σ := .cut) U) Ω ≤
  (S.b ^ 30)⁻¹ * S.besselEnergy := by
  simp [energy, amplitudeSum, summable_amplitude, ← Summable.tsum_sub, ← Finset.sum_div,
    @sum_comm S.GRes, ← toReal_enorm]
  obtain ⟨⟨r, k⟩⟩ := S.ϱ_le_k.dest, S.one_le_b, S.k_le_f, S.unipCovolume_pos
  grw [besselEnergy, columnDim, ← le_mul_of_one_le_right' NeZero.one_le, filter_subset,
    sum_sq_le_sq_sum_of_nonneg, ← Nat.card_pos.succ_le, (toReal_sum _).ge,
    toReal_le_of_le_ofReal _ ∘ (amplitudeAbs_lt_top_and_cut_le U ..).2.trans']
  any_goals simp [field, unipCovolume_pos, le_of_lt]
  grw [Fintype.card_eq_nat_card, Nat.card_pi, Nat.card_pi.le, card_GL_le _]
  simp [card_resField_eq_levelPrime, S.card_chosenPlaces, ← mul_pow, -Nat.cast_mul]
  grw [g_le_b_pow, ← one_le_two]; simp [← pow_mul, ← pow_add, ← k]; gcongr; lia
  simp [amplitude, ← integral_sub, ← smul_sub, -toReal_mul, fun [Side] c s d γ ↦
    integrable_toReal_smul (by fun_prop) (by fun_prop)
    ((ENNReal.le_tsum γ).trans_lt ((amplitudeAbs_lt_top_and_cut_le U c s).1 d).2)]
  grw [enorm_tsum_le_tsum_enorm, enorm_integral_le_lintegral_enorm, enorm_toReal_smul_le]
```
