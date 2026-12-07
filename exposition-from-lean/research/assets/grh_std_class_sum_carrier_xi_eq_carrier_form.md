---
type: lemma
title: "Carrier identity"
status: draft
source:
  kind: note
depends_on: [grh_std_class_sum_det_mod_kernel_eq, grh_explicit_matching, grh_exists_mod_kernel_neg_left, grh_mod_kernel_sum_left, grh_is_tame_for_inv, grh_mod_kernel_bilin_apply, grh_splitting_char_u1_weights, grh_is_tame_for_mul, grh_adelic_cutoff_finite_volume_level, grh_pair_theta_mod_datum_decay, grh_weighted_norm_poly_vector_ne_top, grh_mod_kernel_sum_right, grh_mod_datum_factor, grh_mod_kernel_twist, grh_is_open_level_of, grh_continuous_pair_weil]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_modulus_2, grh_modulus_places, grh_is_tame_for, grh_l_value_prod, grh_upsilon_u1, grh_std_class_sum, grh_kf, grh_mod_kernel_i, grh_signed_space, grh_carrier_form, grh_std_space_2, grh_gf, grh_norm_neg_one, grh_mod_kernel, grh_is_partner, grh_formalization_conventions, grh_level_of_2, grh_is_level_2, grh_has_finite_type, grh_pair_theta_ker]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "stdClassSum_carrierXi_eq_carrierForm"
  module: "New.Rows.Carrier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/Carrier.lean"
  lines: "178-199"
---

## Statement

Let $`E`$ be a field equipped with a chosen [CM type](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md), and let $`m>0`$ be an even natural number. Set $`N=\mathrm{Fin}(2m)\oplus\mathrm{Fin}(m)`$ and let $`S`$ be the [signed space](../definitions/grh_signed_space.md) with signs $`+1`$ on the first summand and $`-1`$ on the second. Write $`I_m`$ for the [standard definite space](../definitions/grh_std_space_2.md) indexed by $`\mathrm{Fin}(m)`$, $`\upsilon`$ for the [restriction of the splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md), and $`L_{\mathrm{prod}}`$ for the $`L`$-value [product](../definitions/grh_l_value_prod.md).

For a norm-one adelic automorphic character $`c`$ and $`h`$ in the [finite adelic definite group](../definitions/grh_gf.md) $`G_f(E,N)`$, set
```math
\Xi_m(c,h)=\Sigma_k\,\theta^{I_m,I_N}_{c,1}[1,1](k,h).
```
Here $`I_N`$ is the standard definite space indexed by $`N`$. The symbols $`\Sigma_k`$ and $`\Sigma_h`$ denote the [standard class sums](../definitions/grh_std_class_sum.md) at the [integral levels](../definitions/grh_kf.md) of $`I_m`$ and $`I_N`$, respectively. Write $`\theta^{A,I_N}_{a,b}[f,Q]`$ for the [modular theta kernel with definite second space](../definitions/grh_mod_kernel_i.md) with characters $`a,b`$, finite datum $`f`$, and polynomial $`Q`$. A finite adelic argument stands for the point with that finite component and real component $`1`$. The kernel defining $`\Xi_m`$ uses the unit modulus $`(1)`$.

There exists a constant $`C\in\mathbb R`$ such that for every [modulus](../definitions/grh_modulus_2.md) $`\mathfrak m`$, weight-$`0`$ automorphic character $`c`$, and residue character $`\chi`$ with $`c`$ [tame](../definitions/grh_is_tame_for.md) for $`(\mathfrak m,0,\chi)`$, there exists $`\gamma\in\mathbb C`$ satisfying
```math
|\gamma|^2 = \frac{C}{L_{\mathrm{prod}}\bigl(T_{\mathfrak m},\,c^{-1}\upsilon^m,\,m\bigr)\,L_{\mathrm{prod}}\bigl(T_{\mathfrak m},\,c\upsilon^{m/2},\,m/2\bigr)},
```
where $`T_{\mathfrak m}`$ is the [set of finite places dividing](../definitions/grh_modulus_places.md) $`\mathfrak m`$ and division follows item 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The same $`\gamma`$ satisfies, for every $`x\in U(S)(\mathbb A)`$,
```math
\gamma\,\Sigma_h\Bigl(\Xi_m(c,h)\,\theta^{S,I_N}_{\upsilon^m,c}[\chi\circ\det,1](x,h)\Bigr)=F_{E,m}(x),
```
where the kernel multiplying $`\Xi_m`$ uses modulus $`\mathfrak m`$, $`\chi\circ\det`$ acts on square $`N`$-by-$`N`$ matrices over $`\mathcal O_E/\mathfrak m`$, and $`F_{E,m}`$ is the [carrier theta lift](../definitions/grh_carrier_form.md).

## Proof

Let $`J=I_m`$, $`R=\mathcal O_E/\mathfrak m`$ and $`\alpha=c\upsilon^m`$. Write $`\Sigma_k`$ and $`\Sigma_h`$ for the standard class sums for $`J`$ and $`I_N`$ at their integral levels, respectively. In a kernel argument, a finite adelic representative stands for the point with that finite component and real component $`1`$. Write $`\theta^{A,B}_{a,b}[f,Q]`$ for the [modular theta kernel](../definitions/grh_mod_kernel.md) at $`\mathfrak m`$.

By [tameness under inversion](grh_is_tame_for_inv.md), the hypothesis on $`c`$ makes $`c^{-1}`$ tame at the same modulus with weight $`-0=0`$ and residue character $`\chi^{-1}`$, which takes reciprocal values on units and vanishes on nonunits. Since $`m`$ is positive and even, the [determinant class-sum identity](../assets/grh_std_class_sum_det_mod_kernel_eq.md) at weight zero gives a constant $`C_1`$ independent of the tame data and a scalar $`\gamma_1`$ with $`|\gamma_1|^2=C_1/L_{\mathrm{prod}}(T_{\mathfrak m},c\upsilon^{m/2},m/2)`$. The polynomial in that identity is $`1`$. Conjugate the identity at the point of $`J`$ corresponding to $`z\in U(J^-)(\mathbb A)`$ under sign reversal. Conjugation commutes with the rational class weights. The [left-negation identity](../assets/grh_exists_mod_kernel_neg_left.md) on $`(J,J)`$ gives a scalar $`n`$ of norm one and changes both kernel characters from $`c^{-1}`$ to $`\alpha`$. Let $`u`$ be the reduction of the [chosen integral finite-adelic unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$. The new finite datum is
```math
\overline{\chi^{-1}(\det(u^{-1}X))}=\chi(u)^{-m}\chi(\det X).
```
Indeed, $`\det(u^{-1}X)=u^{-m}\det X`$, and the character values on units are roots of unity. Both sides vanish when $`\det X`$ is a nonunit. Taking the scalar out by [linearity in the finite datum](grh_mod_kernel_bilin_apply.md) gives, for $`\kappa=\overline{\gamma_1}n/\chi(u)^m`$ and every $`z`$,
```math
\kappa\,\Sigma_k\,\theta^{J^-,J}_{\alpha,\alpha}[\chi\circ\det,1](z,k)=1.
```

For [explicit matching](../assets/grh_explicit_matching.md), take $`W=J\oplus S`$, $`V'=J^-`$, $`d=m`$, and let $`p`$ and every $`\iota(\tau)`$ be empty. Both spaces have $`m`$ negative indices. The definite target has rank $`3m=m+2d`$, and $`W`$ has rank $`4m\ge 2m+2`$ since $`m>0`$. On norm-one adeles with integral finite component, $`\upsilon^m`$ has weight $`m`$ and trivial tame part by [the splitting-character power formula, part 3](grh_splitting_char_u1_weights.md). Thus [multiplication by a character with trivial tame part](grh_is_tame_for_mul.md) gives $`\alpha`$ the same residue character $`\chi`$ at $`\mathfrak m`$ and the required weight $`m=m-|\iota(\tau)|`$. Take the auxiliary character in matching to be $`1`$. The polynomial on the class-sum side is an empty product, hence $`1`$. On the integral side only the negative rows of $`S`$ occur, giving $`P=\prod_\tau\det(Y_{\tau,-})^{2m}`$ on $`S`$, with all $`m`$ columns of $`J^-`$ and exponent $`4m-2m`$. Matching gives a constant $`C_2`$ independent of the tame data and a scalar $`\gamma_2`$ with $`|\gamma_2|^2=C_2/L_{\mathrm{prod}}(T_{\mathfrak m},c^{-1}\upsilon^m,m)`$, since $`\alpha^{-1}\upsilon^{m+d}=c^{-1}\upsilon^m`$.

In the block order $`J,S`$, use $`\Phi(X)=\chi(\det X_S)`$ on column blocks and $`\Psi(Y)=\chi(\det Y_J)`$ on row blocks. These are [partners](../definitions/grh_is_partner.md) for $`\chi^{-1}`$ over $`R`$. If $`\Phi(X)\ne0`$, the square block $`X_S`$ is invertible, so adjoining the top row block $`(I,0)`$ gives an invertible matrix. Taking $`g`$ to be its inverse realizes $`X`$ as the bottom rows of $`g^{-1}`$. If $`\Psi(Y)\ne0`$, the block $`Y_J`$ is invertible, so $`Y`$ is the first column block of the invertible matrix with second column block $`\binom{0}{I}`$. For $`g\in\mathrm{GL}_{4m}(R)`$, take $`X`$ to be the bottom rows of $`g^{-1}`$ and $`Y`$ the first columns of $`g`$. The complementary-minor identity $`\det X_S\,\det g=\det Y_J`$ gives $`\Phi(X)=\chi^{-1}(\det g)\Psi(Y)`$, including when the two minors are nonunits.

Apply matching at $`k\oplus x`$ and sum over $`k`$. Write $`\widetilde P`$ for $`P`$ placed in the $`S`$ rows of $`W`$, and $`d\mu(z)`$ for the quotient measure of $`J^-`$. With the partners just verified, the summed identity is
```math
\gamma_2\,\Sigma_h\Sigma_k\,\theta^{W,I_N}_{\alpha,1}[\Phi,1](k\oplus x,h)
=\int \Sigma_k\,\theta^{J^-,W}_{\alpha,\alpha}[\Psi,\widetilde P](z,k\oplus x)\,d\mu(z).
```
The two definite class sums are finite, so their order can be exchanged. Indeed, for each index set $`n\in\{\mathrm{Fin}(m),N\}`$ apply [openness of a congruence level](grh_is_open_level_of.md) with the empty family of places and the unique subgroup of the one-element empty product. Every element of the integral level has reduction tuple in that subgroup, so the [congruence level](../definitions/grh_level_of_2.md) is the integral level itself, which is therefore open in the finite adelic group, and it is contained in the integral level by equality. Thus the integral levels of $`J`$ and $`I_N`$ are [level subgroups](../definitions/grh_is_level_2.md), and [finiteness at definite level, part 6](grh_adelic_cutoff_finite_volume_level.md), applied to these spaces with all signs $`+1`$, shows that both double-coset spaces and their stabilizers are finite in the sense of the [finiteness conditions](../definitions/grh_has_finite_type.md). Each stabilizer contains the identity and so has positive order, and both class sums are finite sums with real weights. Tameness gives $`T_{\mathfrak m}\ne\varnothing`$, and on the support of $`\Psi`$ the matrix $`(Y_J^{-1},0)`$ is a left inverse of $`Y`$. Taking $`M=0`$ in the [rapid-decay estimate](grh_pair_theta_mod_datum_decay.md) gives a weighted-norm index $`q\in\mathbb N`$, a height exponent $`B\in\mathbb N`$, and a constant $`D\in\mathbb R`$ such that for all $`k,x,z`$,
```math
\bigl|\theta^{J^-,W}_{\alpha,\alpha}[\Psi,\widetilde P](z,k\oplus x)\bigr|
\le D\,\|v_{\widetilde P}\|_{(q)}\,\mathrm{ht}_W(k\oplus x)^B.
```
For fixed $`k,x`$ the right side is finite by the [weighted-norm bound for the polynomial vector](grh_weighted_norm_poly_vector_ne_top.md) and is independent of $`z`$. By [finite quotient volume, part 5](grh_adelic_cutoff_finite_volume_level.md) applied to $`J^-`$, its cutoff-weighted quotient measure $`\mu`$ has finite total mass. Each summand is continuous in $`z`$, hence measurable, by [joint continuity of the determinant-twisted Weil representation](grh_continuous_pair_weil.md) for this pair composed with the bounded theta functional in the [theta kernel](../definitions/grh_pair_theta_ker.md), and the bound makes it integrable with respect to $`\mu`$. Finite linearity therefore passes the weighted sum over $`k`$ through the integral. At the unit modulus the residue ring has one element, so the general linear group summed over in block matching has order one and its normalized sum for the constant function $`1`$ is $`1`$.

On the integral side, the [right direct-sum factorization](grh_mod_kernel_sum_right.md) splits $`\Psi`$ as $`(\chi\circ\det)\cdot 1`$ on the two row blocks and $`\widetilde P`$ as $`1\cdot P`$. Split the second character as $`\alpha\cdot1`$. The first factor is the kernel in the conjugated determinant identity, so multiplication by $`\kappa`$ leaves the integral of $`\theta^{J^-,S}_{\alpha,1}[1,P](z,x)`$. On the class-sum side, the [left direct-sum factorization](../assets/grh_mod_kernel_sum_left.md) splits $`\Phi`$ as $`1\cdot(\chi\circ\det)`$ on the two column blocks, with polynomial $`1`$ on each. Splitting $`\alpha=c\upsilon^m`$ gives the factors $`\theta^{J,I_N}_{c,1}[1,1](k,h)`$ and $`\theta^{S,I_N}_{\upsilon^m,1}[\chi\circ\det,1](x,h)`$. In both factorizations the constant finite datum is pulled back from the unit modulus since $`\mathfrak m\subseteq\mathcal O_E`$. By [compatibility with reduction of moduli](grh_mod_datum_factor.md) its kernel can be evaluated at the unit modulus. The $`k`$-sum of the first column factor is therefore the function $`\Xi_m(c,h)`$ in the statement.

Finally, the [character twist formula](grh_mod_kernel_twist.md) gives a common factor $`c(\det x)`$ on the two sides. On the integral side it comes from changing the first character from $`\upsilon^m`$ to $`\alpha`$ at second argument $`x`$. On the class-sum side the kernel with second character $`1`$ at first argument $`x`$ is $`c(\det x)`$ times the kernel with second character $`c`$. Cancelling this unit leaves the defining carrier lift on the integral side and the asserted class sum on the other, with $`\gamma=\gamma_2\kappa`$. Since $`|n|=|\chi(u)|=1`$, multiplying the two squared-norm formulas gives the stated value for $`C=C_1C_2`$, using item 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/Carrier.lean#L178-L199)

```lean
lemma stdClassSum_carrierXi_eq_carrierForm (he : Even m) : ∃ C, ∀ {𝔪 c χ}, IsTameFor 𝔪 c 0 χ →
  ∃ γ, ‖γ‖ ^ 2 = C / (lValueProd 𝔪.places (c⁻¹ * upsilonU1 ^ m) m * lValueProd 𝔪.places
  (c * upsilonU1 ^ (m / 2)) (m / 2)) ∧ ∀ x, γ * stdClassSum (Kf ..) (fun h ↦ carrierXi m c h *
  modKernelI (signedSpace ..) (upsilonU1 ^ m) c 𝔪 (χ ·.det) 1 x h) = carrierForm E m x := by
  let J := stdSpace E (Fin m)
  obtain ⟨⟨n, _⟩, ⟨C₁, H₁⟩, C₂, H₂⟩ := exists_modKernel_neg_left J J,
    stdClassSum_det_modKernel_eq E he 0, explicit_matching (J.sum (signedSpace
    E (1 ⊕ᵥ -1))) (.emptySum Empty _) J.neg 1 (.trans (.emptySum ..) (.sumComm ..)) (.sumAssoc _
    (Fin (2 * m)) _) (by aesop) (d := m) (by simp +arith) (by simp; grind [NeZero]) fun _ ↦ Empty
  use C₁ * C₂; introv h
  obtain ⟨_, ⟨γ₁, _, H₁⟩, γ₂, _, H₂⟩ :=
    (χ.isOfFinOrder 𝔪.normNegOne.isUnit.isOfFinOrder).norm_eq_one,
    H₁ h.inv, H₂ (h.mul (hasWeight_upsilonU1_pow m)) (by simp)
  use γ₂ * star γ₁ * n / χ 𝔪.normNegOne ^ m, by simp_all [pow_add, ↓mul_inv, field], fun x ↦ ?_
  have := explicit_matching_of_sum _ _ ((h.mul (hasWeight_upsilonU1_pow m)).mul .one) (P := ∏ τ,
    letterMinor τ Sum.inr id ^ (2 * m)) (by
    have := star_inj.2 <| H₁ <| G.neg.symm ·
    simp [J, map_classSum, *, Units.smul_def, ← χ.star_apply'] at this
    simpa [← smul_eq_mul, ← Pi.smul_def, ← modKernelBilin_apply, ← smul_assoc]) (unitModulus _)
    le_top 1 (by intros; simpa [det_apply, two_mul, ← tsub_tsub] using! H₂ 0 ‹_› 1 (.sum (_, x)))
  simpa [by simpa using (modKernel_sum_left J (stdSpace ..) c 1 _ · · 1 (χ ·.det) 1 1 · x),
    modKernel, mul_left_comm _ _⁻¹, mul_assoc, ← mul_classSum, field]
```
