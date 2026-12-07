---
type: lemma
title: "Evaluation of the grid character on finite adelic determinants"
status: draft
source:
  kind: note
depends_on: [grh_mu0_has_weight, grh_places_modulus_eq_union, grh_apply_det_eq_char_of_tame_part, grh_omega_eq_one_of_not_is_chosen, grh_splitting_char_u1_weights, grh_has_log_bound_rules, grh_has_log_bound_scales, grh_nat_le_of_has_log_bound]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_data_e, grh_grid_char, grh_grid_modulus, grh_grid_tame_part, grh_grid_weight, grh_lift_char, grh_data_w, grh_lift_tame_part, grh_parameters_2, grh_data_2, grh_m_fold_twist, grh_data_omega, grh_char_of_tame_part, grh_kf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridChar_det"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "173-177"
  statement_hash: "181331e98017"
  proof_hash: "c64466fe049e"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`E`$ be the CM field of $`D`$. Fix an $`m`$-fold [twist](../definitions/grh_m_fold_twist.md) $`\vartheta\in\mathrm{Twist}^{(m)}`$ of $`D`$. For any Boolean $`c`$, natural number $`\ell`$, and finite index set $`n`$, let $`\mu^{c}_{\vartheta,\ell,n}`$ be the [grid character](../definitions/grh_grid_char.md), a circle-valued character of the norm-one adeles of $`E`$. Let $`\mathfrak m_\vartheta`$ be the [grid modulus](../definitions/grh_grid_modulus.md) and $`\psi^{c}_{\vartheta,\ell}`$ the [grid tame part](../definitions/grh_grid_tame_part.md). At a finite place $`w`$, writing $`\psi_w`$ for the tame component of the twist and $`\omega_w`$ for the [residue-field character](../definitions/grh_data_omega.md) of $`D`$, one has $`\psi^{c}_{\vartheta,\ell,w}=(\omega_w\psi_w)^{\ell+1}`$ if $`c`$ is true and $`\psi^{c}_{\vartheta,\ell,w}=\omega_w^{\ell+1}`$ if $`c`$ is false.

For every finite index set $`n'`$, every sign function $`s\colon n'\to\mathbb Z^\times=\{\pm1\}`$, and every $`k\in K_0(E,n')=G_f(E,n')\cap\mathrm{GL}_{n'}(\widehat{\mathcal O}_E)`$, the following equality holds in $`\mathbb C`$:

```math
\mu^{c}_{\vartheta,\ell,n}\bigl(\det\nolimits_f(k)\bigr)
=\Bigl(\prod_{w\mid\mathfrak m_\vartheta}\psi^{c}_{\vartheta,\ell,w}\Bigr)
  \bigl(\det(\mathrm{red}_{\mathfrak m_\vartheta}(k))\bigr).
```

Here $`\det_f(k)`$ is the determinant of $`(1,k)`$ in the [adelic unitary group](../definitions/grh_g.md) $`G(E,s)`$, where $`(1,k)`$ has identity archimedean component, and this determinant is a norm-one adele. The reduction map $`\mathrm{red}_{\mathfrak m_\vartheta}`$ applies reduction modulo $`\mathfrak m_\vartheta`$ to the entries of $`k`$, so the determinant on the right is taken in $`\mathcal O_E/\mathfrak m_\vartheta`$. The [character](../definitions/grh_char_of_tame_part.md) $`\prod_{w\mid\mathfrak m_\vartheta}\psi^{c}_{\vartheta,\ell,w}`$ sends $`x`$ in that ring to $`\prod_{w\mid\mathfrak m_\vartheta}\psi^{c}_{\vartheta,\ell,w}(x\bmod w)`$, with the empty product equal to $`1`$. Either index set may be empty, and $`n`$ and $`n'`$ are independently quantified.

## Proof

Put $`j=\ell+1`$. Let $`u`$ be a norm-one idele with integral finite part $`u_f`$, and write $`r_w`$ for its reduction at $`w`$. Since $`u_f^{-1}`$ is the CM conjugate of $`u_f`$, it too is integral, so every $`r_w`$ is a unit. By the [weight and tame-part formula](grh_mu0_has_weight.md) for $`\mu_j^0`$,
```math
\mu_j^0(u)=\left(\prod_{v\mid\infty}u_v^{-w_j(v)}\right)\prod_w^{\mathrm{fin}}\omega_w^j(r_w),
```
and only finitely many $`\omega_w^j`$ are nontrivial. When $`c`$ is true, the weight-zero formula for the $`m`$-fold [twist](../definitions/grh_m_fold_twist.md), raised to the $`j`$th power, contributes $`\prod_w^{\mathrm{fin}}\psi_w^j(r_w)`$. When $`c`$ is false, the trivial character contributes $`1`$. Thus the lifted character has weight $`-w_j`$ and residue characters $`\omega_w^j\psi_w^j`$ or $`\omega_w^j`$, respectively. In either case their support is contained in the finite set $`\{w:\omega_w^j\ne1\}\cup Q`$, where $`Q`$ is the twist's specified finite set.

Let $`a=\lfloor |n|/2\rfloor`$ for $`c`$ true and $`a=\lceil |n|/2\rceil`$ for $`c`$ false. By [parts 1, 3 and 4 of the splitting-character weight formula](grh_splitting_char_u1_weights.md) for the Weil datum of $`E`$, the restricted splitting character takes the value $`\prod_{v\mid\infty}u_v`$ on $`u`$. Its $`a`$th power therefore adds $`a`$ to each exponent of the lifted character and leaves the tame part unchanged. Multiplying the evaluations gives
```math
\mu^{c}_{\vartheta,\ell,n}(u)=\left(\prod_{v\mid\infty}u_v^{a-w_j(v)}\right)\prod_w^{\mathrm{fin}}\psi^{c}_{\vartheta,\ell,w}(r_w).
```
Since $`a-w_j(v)`$ is the [grid weight](../definitions/grh_grid_weight.md) $`\mathrm{wt}_{c,\ell}(n)(v)`$, this identity and the finite support just proved give the required weight and tame part. To apply the [evaluation of an automorphic character on the determinant of an integral element](grh_apply_det_eq_char_of_tame_part.md), it suffices to prove that $`\psi^{c}_{\vartheta,\ell,w}`$ is the trivial residue-field character at every finite place $`w\nmid\mathfrak m_\vartheta`$.

Let $`w\nmid\mathfrak m_\vartheta`$. The grid modulus uses the exponent $`b_1`$ of $`D`$. The [bound](grh_has_log_bound_rules.md) for $`1`$, part 3, gives upper exponent $`0`$, and the [bound](grh_has_log_bound_scales.md) for $`b_1`$, part 19, gives lower exponent $`\log b-2`$. Indeed, the tower exponent $`s_D`$ of the datum satisfies $`22\le s_D\le32\log x`$, and the scale inequalities give $`\log b\ge10^6\log x_1\ge10^{12}\log x>2`$. The [natural-number comparison](grh_nat_le_of_has_log_bound.md) therefore gives $`1\le b_1`$. Thus the [description of the finite prime divisors of the level modulus](grh_places_modulus_eq_union.md) identifies the places dividing $`\mathfrak m_\vartheta`$ with the union of the chosen places of $`D`$ and the set $`Q`$ of the underlying tame character of $`\vartheta`$. Hence $`w`$ is outside both sets. Since [the residue character is trivial at every unchosen finite place](grh_omega_eq_one_of_not_is_chosen.md), $`\omega_w=1`$, and by the definition of a tame character, $`\psi_w=1`$ outside $`Q`$. The definitions of the grid tame part, of the [lifted tame residue characters](../definitions/grh_lift_tame_part.md), and of the powers of a tame character give $`\psi^{c}_{\vartheta,\ell,w}=\omega_w^{\ell+1}\psi_w^{\ell+1}=1`$ when $`c`$ is true. When $`c`$ is false, the trivial tame character $`\mathbf 1_{\mathrm{tame}}`$ supplies a trivial tame component, so $`\psi^{c}_{\vartheta,\ell,w}=\omega_w^{\ell+1}=1`$. These are equalities of multiplicative characters.

Apply the evaluation on the determinant of an integral element with the matrix index set $`n'`$, the signs $`s`$, and the element $`k`$. The weight assertion and the triviality outside the modulus give its two premises. Its left-hand argument $`\det_f(k)`$ is by definition the determinant of $`(1,k)`$ under the determinant homomorphism of $`G(E,s)`$, and its right-hand argument is the matrix determinant of the reduction of $`k`$. This gives the claimed equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L173-L177)

```lean
/-- For k in K_0, the character `Data.gridChar` at det k is the character modulo 𝔪 with local
components (ω_wϑ_w)^(l+1) if c, else ω_w^(l+1), at det(k mod 𝔪), whatever the index type n. -/
lemma gridChar_det {n'} [Fintype n'] s (k : Kf D.E n') : (gridChar ϑ c l n).1 (G.det (s := s)
    (1, k.1)) = (gridModulus ϑ).charOfTamePart (gridTamePart ϑ c l) ((gridModulus ϑ).reductionK₀
  k).1.det := (gridChar_hasWeight ..).apply_det_eq_charOfTamePart (by
  cases c <;> simp +contextual [places_modulus_eq_union, liftTamePart, TameChar.pow, ϑ.1.1.5]
  tauto) _
```
