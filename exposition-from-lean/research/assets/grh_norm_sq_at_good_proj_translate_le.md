---
type: lemma
title: "Squared class-sum norm bound for the good projected translate with trivial twist"
status: draft
source:
  kind: note
depends_on: [grh_is_central_proj_e0, grh_iota_good_proj_translate_apply, grh_card_y_le, grh_nat_le_of_has_log_bound, grh_le_of_has_log_bound, grh_class_sum_le_card_mul_sq, grh_sqrt_weyl_norm_sq_sum_le, grh_card_std_classes_le_exp, grh_principal_level_le_level_of, grh_card_gl_dvd_chosen_group_order, grh_lt_of_has_log_bound, grh_weyl_norm_sq_nonneg, grh_weyl_norm_sq_comp_smul, grh_is_open_level_of, grh_level_of_le_kf, grh_exists_is_compact_finite_part, lib_finite_class_number_definite_groups, grh_has_log_bound_scales, grh_has_log_bound_index_types, grh_has_log_bound_rules, grh_has_log_bound_chosen_place_levels, grh_card_row_index, grh_is_central_proj_map, grh_is_central_proj_sum_norm_conv_le, grh_is_compact_kf]
uses_definitions: [grh_data_2, grh_weyl_norm_sq, grh_data_iota, grh_iota_at_level, grh_good_proj_translate, grh_data_x_2, grh_norm_sq_at, grh_chosen_group_order, grh_parameters_2, grh_data_g, grh_pi_g_bar, grh_principal_forms, grh_space_y, grh_type_kernel, grh_param_w, grh_principal_rep, grh_data_e0, grh_columns_y, grh_last_entry, grh_group_lift, grh_level_of_2, grh_data_pi, grh_data_n, grh_basis_number, grh_has_finite_type, grh_tame_char_one]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.normSqAt_goodProjTranslate_le"
  module: "New.Rows.MonomialCoefficientVector"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/MonomialCoefficientVector.lean"
  lines: "58-70"
  statement_hash: "63734a968a6b"
  proof_hash: "8be0cb5d4751"
---

## Statement

Let $`P`$ be a parameter record and let $`D`$ be admissible data for $`P`$. Write $`E=E_D`$, $`m=m_D`$, $`x=\exp(\log x^{(D)})`$, and $`I_j=I_{Y,D}(j)`$ for the basis index set at stage $`j`$. Let $`G_f=G_f(E,I_m)`$ be the finite adelic unitary group of the identity Hermitian form. Let $`\mathcal G=\mathsf G`$ be the product of the groups $`\mathrm{GL}_{I_0}(k_w)`$ over the chosen pairs $`(i,w)`$, where $`i\in\{0,1\}`$, $`w`$ is a finite place containing both $`g_i`$ and $`\overline{\pi_G}`$, and $`k_w`$ is its residue field.

Let $`\sigma`$ be a field automorphism of $`\mathbb C`$, let $`z`$ be a form in $`\mathcal F_D(Y^{(D)}(0))`$, let $`s\in\mathcal G`$, and let $`B\in\mathbb R`$. The space for $`z`$ consists of forms on $`Y^{(D)}(0)`$ of type given by the kernel $`e_{l_W,\epsilon_{Y_0}}`$ for $`l_W`$ and the signs at stage zero, fixed by the principal level at the chosen places. Write $`\rho`$ for the action $`\rho_{D,Y_0}`$ on that space and extend it linearly to $`\mathbb C[\mathcal G]`$. With $`e_0={e^{\mathrm{good}}}_0`$, put $`z'=|\mathcal G|\,\rho(e_0)\rho(s)z`$, viewed in the principal-level space through the inclusion of the image of $`\rho(e_0)`$.

Use the trivial tame twist $`\mathbf 1`$. Write $`\iota_{\mathbf 1}`$ for the chain of theta lifts in algebraic form coordinates of weight $`(\kappa_Y,e^{\mathrm{det}}_D(m))`$, and $`\iota_{\mathbf 1}^{\mathrm{lev}}`$ for the same map with its level-form codomain. For a Weyl coordinate vector $`v`$, put $`q(v)=\mathrm{Re}(v^*G_{\mathrm W}v)`$, where $`G_{\mathrm W}`$ is the integral Weyl Gram matrix. The automorphism $`\sigma`$ acts on such vectors coordinatewise.

Suppose that for every $`g\in G_f`$,

```math
q\bigl(\sigma(\iota_{\mathbf 1}(z)(g))\bigr)\le \exp(B).
```

Then

```math
\bigl\|\iota_{\mathbf 1}^{\mathrm{lev}}(z')\bigr\|_\sigma^2
\le \exp(x^{99}+B).
```

Here $`\|\phi\|_\sigma^2`$ is the class sum of $`q(\sigma(\phi(g)))`$ over $`\Gamma\backslash G_f/K`$, with $`\Gamma`$ the image of the standard rational unitary group and $`K`$ the trivial-twist level on $`I_m`$. This $`K`$ is the subgroup of the standard integral level with identity reduction at every chosen place, since the trivial twist has no twist places. The summand for a chosen representative $`g_c`$ is weighted by $`|\Gamma\cap g_cKg_c^{-1}|^{-1}`$.

## Proof

The tagged chosen-place set is finite because its places lie above the two nonzero primes $`g_i`$. Each residue field is finite. Thus $`\mathcal G`$ and $`\mathcal G_{rt}`$ are finite groups, each containing the identity even when the chosen-place family is empty. Put $`M=|\mathcal G|`$, $`C=\#\mathcal G_{rt}`$, and write $`e_0=\sum_{a\in\mathcal G}c_a[a]`$.

By [Lemma A.403](grh_is_central_proj_e0.md) and the [preservation of central idempotents by coefficient maps](grh_is_central_proj_map.md), the element $`\sum_{a\in\mathcal G}\sigma(c_a)[a]`$ is a central idempotent. Apply the [convolution contraction bound for a central idempotent](grh_is_central_proj_sum_norm_conv_le.md) with the identity homomorphism of $`\mathcal G`$ and the function $`\delta_1`$ that is $`1`$ at the identity and $`0`$ elsewhere. At $`b\in\mathcal G`$, the convolution is $`\sum_{a\in\mathcal G}\sigma(c_a)\delta_1(a^{-1}b)=\sigma(c_b)`$. Since the squared $`\ell^2`$ norm of $`\delta_1`$ is $`1`$, we have

```math
\sum_{a\in\mathcal G}|\sigma(c_a)|^2\le 1.
```

In particular, $`|\sigma(c_a)|\le 1`$ for every $`a`$.

Under the range inclusion, $`z'`$ is the vector $`p_s(z)`$ of [Lemma A.401](grh_iota_good_proj_translate_apply.md). Apply that lemma with the [trivial tame character](../definitions/grh_tame_char_one.md) $`\mathbf 1`$, and write $`L_{\mathbf 1}`$ for its chosen first-block lift. For every $`g\in G_f`$,

```math
\iota_{\mathbf 1}(z')(g)=\sum_{a\in\mathcal G}M c_a v_a,
\qquad v_a=\iota_{\mathbf 1}(z)\bigl(gL_{\mathbf 1}(as)\bigr).
```

These coordinates have row set $`I_m`$ and column multiplicities $`\kappa_Y`$ at the infinite places of $`E`$. Thus the [nonnegativity of the squared Weyl norm](grh_weyl_norm_sq_nonneg.md) and the [finite-sum triangle inequality for the twisted Weyl norm](grh_sqrt_weyl_norm_sq_sum_le.md) apply to $`q`$. For $`u\in\mathbb C`$ and a Weyl coordinate vector $`v`$, we have $`\sigma(uv)=\sigma(u)\sigma(v)`$ coordinatewise and

```math
\begin{aligned}
q\bigl(\sigma(uv)\bigr)
&=\mathrm{Re}\!\left(\overline{\sigma(u)}\sigma(u)\,\sigma(v)^*G_{\mathrm W}\sigma(v)\right)\\
&=|\sigma(u)|^2 q\bigl(\sigma(v)\bigr).
\end{aligned}
```

Use this identity with $`u=M c_a`$. The automorphism $`\sigma`$ fixes $`M`$, and the hypothesis applies at each $`gL_{\mathbf 1}(as)\in G_f`$. The triangle inequality now gives

```math
\begin{aligned}
\sqrt{q\bigl(\sigma(\iota_{\mathbf 1}(z')(g))\bigr)}
&\le M\sum_{a\in\mathcal G}|\sigma(c_a)|\sqrt{q\bigl(\sigma(v_a)\bigr)}\\
&\le M^2\exp(B/2).
\end{aligned}
```

Let $`\phi=\iota_{\mathbf 1}^{\mathrm{lev}}(z')`$. By [Definition A.338](../definitions/grh_iota_at_level.md), its evaluations are those just bounded. With no twist places, the residue subgroup at the terminal level is the identity tuple at the chosen places, so the level is $`K`$ as in the statement. By [Lemmas A.148](grh_is_open_level_of.md) and [A.147](grh_level_of_le_kf.md), $`K`$ is open and contained in $`K_0`$. An open subgroup is closed, and $`K_0`$ is compact by the [compactness of the integral subgroup](grh_is_compact_kf.md). Thus $`K`$ is compact.

Let $`F=E^+`$ and let $`U`$ be the unitary group of the identity form over $`F`$. The action on $`E^{I_m}`$ viewed as an $`F`$-vector space exhibits $`U`$ as a linear algebraic group over $`F`$. Write $`G_\infty\times G_f`$ for its full adelic group and $`\widetilde\Gamma`$ for the diagonal image of $`U(F)`$, whose finite projection is $`\Gamma`$. Borel's class-number theorem [Borel, *Some finiteness properties of adele groups over number fields*, Theorem 5.1, §5, p. 19] and inversion give finitely many double cosets

```math
\widetilde\Gamma\backslash(G_\infty\times G_f)/(G_\infty\times K_B),
```

where $`K_B`$ is the compact open finite factor of Borel's standard open subgroup. Project the representatives to $`G_f`$ and take the union of their right $`K_B`$-cosets. This union is compact and meets every left $`\Gamma`$-orbit. Its image in $`G_f/K`$ is finite because $`K`$ is open, so $`\Gamma\backslash G_f/K`$ is finite.

The subgroup $`\widetilde\Gamma`$ is discrete by Borel [Borel, *Some finiteness properties of adele groups over number fields*, §1.2, p. 7] and hence closed in the Hausdorff adelic group. The identity form is definite at every infinite place, so $`G_\infty`$ is a finite product of compact unitary groups. For each $`g\in G_f`$, the intersection

```math
\widetilde\Gamma\cap(G_\infty\times gKg^{-1})
```

is compact and discrete, hence finite. Its finite projection is $`\Gamma\cap gKg^{-1}`$, which contains the identity.

Apply the [upper bound for the class sum from a square-root bound](grh_class_sum_le_card_mul_sq.md) to $`g\mapsto q\bigl(\sigma(\phi(g))\bigr)`$ with square-root bound $`M^2\exp(B/2)`$. This gives

```math
\|\phi\|_\sigma^2\le |\Gamma\backslash G_f/K|\,M^4\exp(B).
```

Every chosen prime ideal contains $`\overline{\pi_G}`$ and hence $`\overline{\pi_G}\pi`$, since $`\pi\in\mathcal O_E`$. By the [inclusion of a principal congruence subgroup in a level defined by residue reduction](grh_principal_level_le_level_of.md), the principal level for $`\overline{\pi_G}\pi`$ on $`I_m`$ lies in $`K`$. [Lemma A.461](grh_card_y_le.md) at $`j=m`$ gives $`|I_m|\le n_D(m)`$. These are the two hypotheses of the [exponential bound for the number of standard unitary double cosets](grh_card_std_classes_le_exp.md), so

```math
|\Gamma\backslash G_f/K|\le \exp(x^{30}).
```

Put $`X=\log x^{(D)}`$. The numbering $`\beta_{D,\mathrm{row}}`$ gives $`|I_0|=r_D`$ by [Lemma A.312](grh_card_row_index.md). The [logarithmic bounds for the different, root discriminant, level prime, and row count](grh_has_log_bound_index_types.md) and the [logarithmic bounds for the scales of an admissible datum](grh_has_log_bound_scales.md) give $`|I_0|\le e^{5X+3}`$ and $`r_D,t_{\mathrm{aux},D}\ge e^{5X}`$. Thus $`r_Dt_{\mathrm{aux},D}\ge e^{10X}`$. Admissibility gives $`22\le s_D=22(u+1)\le 32X`$ for some $`u\in\mathbb N`$, so $`X\ge 11/16`$ and $`5X+3<10X`$. [Lemma A.345](grh_nat_le_of_has_log_bound.md) therefore gives $`|I_0|\le r_Dt_{\mathrm{aux},D}`$. Apply the [divisibility of the chosen group order by the order of the product of general linear groups over the residue fields at the chosen places](grh_card_gl_dvd_chosen_group_order.md) with $`I_0`$ and the same tagged place family as in $`\mathcal G`$. It gives $`M\mid C`$. Since $`C>0`$, we have $`M\le C`$. The [logarithmic bound on the group order](grh_has_log_bound_chosen_place_levels.md) gives $`|\log C|\le e^{32X}=x^{32}`$, hence

```math
M^4\le C^4=\exp(4\log C)\le\exp(4x^{32}).
```

The [arithmetic rules and constants for logarithmic bounds](grh_has_log_bound_rules.md) for products and sums give the upper exponent $`\max(30X,4+32X)+1=32X+5`$ for $`x^{30}+4x^{32}`$, using $`4\le e^4`$. Since $`X\ge 11/16`$, we have $`32X+5<99X`$. The lower exponent of $`x^{99}`$ is $`99X`$. By [strict comparison from logarithmic bounds](grh_lt_of_has_log_bound.md), $`x^{30}+4x^{32}<x^{99}`$. Combining the bounds yields

```math
\bigl\|\iota_{\mathbf 1}^{\mathrm{lev}}(z')\bigr\|_\sigma^2
\le \exp(x^{30}+4x^{32}+B)
\le \exp(x^{99}+B).
```

*Results from the literature on which this result depends:* Finite class numbers and finite stabilizers for definite groups [Borel, *Some finiteness properties of adele groups over number fields*, Theorem 5.1, §5, p. 19; §4.1, p. 17].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/MonomialCoefficientVector.lean#L58-L70)

```lean
/-- For the trivial twist, σ in Aut ℂ and s in 𝖦: if all values of σι_μ(z) have squared norm at
most e^B, then σι_μ(|𝖦|e₀sz) has squared class-sum norm at most exp(x^99 + B). -/
lemma Data.normSqAt_goodProjTranslate_le {P} {D : Data P} {σ : ℂ ≃+* ℂ} {z s B} (h : ∀ g,
  weylNormSq (σ ∘ (D.ι .one z).1 g)
  ≤ exp B) : (D.iotaAtLevel .one (D.goodProjTranslate s z).1).normSqAt σ ≤ exp (D.x ^ 99 + B) := by
  have k s := by simpa [apply_ite, inv_mul_eq_one] using (Finset.single_le_sum (by simp)
    (Finset.mem_univ s)).trans ((D.isCentralProj_e₀.map σ).sum_norm_conv_le (.id _)
    (Pi.single 1 (1 : ℂ)))
  grw [LevelForm.normSqAt, classSum_le_card_mul_sq fun g ↦ by
    erw [iota_goodProjTranslate_apply]; grw [sqrt_weylNormSq_sum_le]; simp [-Fintype.card_pi]; grw
      [h, k], D.card_stdClasses_le_exp
    (principalLevel_le_levelOf (·.rec (mul_mem_right _ _ ·.2.2.1) nofun)) (D.card_Y_le .refl)]
  simp [exp_add, ← card_eq_fintype_card, field, exp_nonneg]
  grw [Nat.le_of_dvd Fin.pos' (D.card_GL_dvd_chosenGroupOrder D.nat_le_of_hasLogBound),
    le_exp_log D.chosenGroupOrder]; use D.le_of_hasLogBound D.lt_of_hasLogBound
```
