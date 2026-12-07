---
type: lemma
title: "The order of a rational stabilizer divides the chosen group order"
status: draft
source:
  kind: note
depends_on: [grh_class_aut_eq_bot_of_le_chosen_level, grh_nat_le_of_has_log_bound, grh_card_gl_dvd_chosen_group_order, grh_lt_d, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_card_res_field, grh_pi_g_bar_mul_star]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_data_n, grh_chosen_group_order, grh_parameters_2, grh_data_2, grh_std_space_2, grh_chosen_place, grh_data_chosen, grh_chosen_level, grh_kf, grh_has_log_upper, grh_has_log_lower, grh_parameters_c, grh_formalization_conventions, grh_reduce_at, grh_class_aut]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.card_classAut_dvd_chosenGroupOrder"
  module: "New.Data.ChosenPlaceLevels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/ChosenPlaceLevels.lean"
  lines: "75-79"
  statement_hash: "0d0fb381a638"
  proof_hash: "043750f2e455"
---

## Statement

Let $`P`$ be a parameter object and let $`D`$ be an admissible datum over $`P`$. Put $`E=E_D`$, and let $`n`$ be a finite set, possibly empty. Write $`G_f(E,n)`$ for the finite adelic unitary group of the standard identity hermitian form, and let $`\Gamma=\Gamma_{I_n,f}`$ be the finite-adelic image of the rational unitary group of the standard space. Let $`K`$ be a subgroup of $`G_f(E,n)`$. Assume

```math
|n|\le 2n_D(m_D),\qquad K\subseteq K_f(E,n),
```

where $`K_f(E,n)`$ consists of elements whose underlying invertible matrices lie in the image of $`\mathrm{GL}_n(\widehat{\mathcal O}_E)`$. Let $`r_D`$ be the row rank of $`D`$. Here $`n_D(j)=k_D^{\mathrm{col}}+j(t_{\mathrm{aux},D}+1)`$, $`t_{\mathrm{aux},D}=5r_D`$, and $`k_D^{\mathrm{col}}=\max\{r_D+1-m_D,0\}`$.

For every $`g\in G_f(E,n)`$, define

```math
A_g=\{\gamma\in\Gamma:g^{-1}\gamma g\in K\}.
```

Then

```math
\#(A_g)\mid {\#\mathcal G_{rt}}
=\#\left(\prod_{x\in I_D}\mathrm{GL}_{r_Dt_{\mathrm{aux},D}}(\kappa_x)\right),
```

where $`I_D=\coprod_{i\in\{0,1\}}\mathcal P^{D}(i)`$ and $`\kappa_x`$ is the residue field of the local integer ring at the underlying place $`\mathop{w_D^{\mathrm{ch}}}(x)`$. The matrix indices on the right are $`\{0,\ldots,r_Dt_{\mathrm{aux},D}-1\}`$. Here $`\#`$ denotes cardinality for a finite type and is zero for an infinite type. The conclusion is divisibility in $`\mathbb N`$.

## Proof

Fix $`g\in G_f(E,n)`$. Then $`A_g=\Gamma\cap gKg^{-1}`$ is a subgroup. Set

```math
H_n=\prod_{u\in I_D}\mathrm{GL}_n(\kappa_u).
```

Conjugation by $`g^{-1}`$ sends $`A_g`$ into $`K\subseteq K_f(E,n)`$. Composing with simultaneous reduction from [Definition A.385](../definitions/grh_chosen_level.md) gives the group homomorphism

```math
\varphi:A_g\longrightarrow H_n,\qquad
\varphi(\gamma)=\bigl(\mathrm{red}_{\mathop{w_D^{\mathrm{ch}}}(u)}(g^{-1}\gamma g)\bigr)_{u\in I_D}.
```

If $`\varphi(\gamma)=1`$, then $`g^{-1}\gamma g`$ lies in the integral subgroup and reduces to the identity at every chosen place, so it lies in $`K_{D,\mathrm{chosen}}`$ by [Definition A.385](../definitions/grh_chosen_level.md). Thus $`\gamma\in\Gamma\cap gK_{D,\mathrm{chosen}}g^{-1}`$. Apply [Lemma A.386](grh_class_aut_eq_bot_of_le_chosen_level.md) with $`K=K_{D,\mathrm{chosen}}`$, its inclusion in itself, and $`|n|\le 2n_D(m_D)`$. The intersection is $`\{1\}`$, so $`\varphi`$ has trivial kernel and is injective.

Put $`\beta=\overline{\pi_G}`$, viewed in $`\mathcal O_E`$, and write $`g_i=\mathbf g_D(i)`$ for the level primes of $`D`$ from [Definition A.373](../definitions/grh_data_2.md). The conjugate-product identity of [Lemma A.303](grh_pi_g_bar_mul_star.md) gives $`\beta\overline{\beta}=g_0g_1\ne0`$ because $`E`$ has characteristic zero. Thus the principal ideal $`(\beta)`$ is nonzero. By [Definition A.384](../definitions/grh_chosen_group_order.md), each chosen prime ideal contains $`(\beta)`$ and therefore occurs among its finitely many prime divisors. Since the tags range over $`\{0,1\}`$, the set $`I_D`$ is finite. Each $`\kappa_u`$ is finite because its cardinality is the absolute norm of the corresponding nonzero prime ideal, by [Cardinality of the residue field at a finite place](grh_card_res_field.md). Hence $`H_n`$ is finite, and $`\varphi`$ identifies $`A_g`$ with its image subgroup of $`H_n`$. Lagrange's theorem gives

```math
\#(A_g)\mid\#(H_n).
```

Let $`L_X`$ and $`L_B`$ be the logarithmic scales of $`D`$ and let $`c(P)`$ be the parameter constant from [Definition A.373](../definitions/grh_data_2.md). Every term in the defining sum for $`c(P)`$ is nonnegative, with $`C(P)`$ the real value of a natural number. Thus $`c(P)\ge 2d+6\ge6`$. The admissible scale inequalities give

```math
L_X\ge100\log L_B\ge100\cdot10^{12}c(P)\ge6\cdot10^{14}>0.
```

In particular, $`4.5L_X>14`$, so $`5.5L_X+14<10L_X`$.

View the natural numbers in the following estimates in $`\mathbb R`$. By [Definition A.373](../definitions/grh_data_2.md), admissibility gives $`m_D\le2e^{L_X/2}`$ and $`e^{5L_X}\le r_D\le3e^{5L_X}`$. Using $`L_X>0`$ gives

```math
r_D+1\le4e^{5L_X},\qquad 5r_D+1\le16e^{5L_X}.
```

From [Definition A.357](../definitions/grh_data_n.md), we have $`k_D^{\mathrm{col}}\le r_D+1`$ and hence

```math
n_D(m_D)\le(r_D+1)+m_D(5r_D+1)
\le36e^{5.5L_X}<e^{5.5L_X+12}.
```

Here $`36<e^{12}`$, and $`2<e^2`$. Since $`t_{\mathrm{aux},D}=5r_D\ge e^{5L_X}`$, we have

```math
2n_D(m_D)\le e^{5.5L_X+14},\qquad
e^{10L_X}\le r_Dt_{\mathrm{aux},D}.
```

Both natural numbers are nonnegative, so these give the required logarithmic upper and lower bounds, respectively. With $`5.5L_X+14<10L_X`$, [Lemma A.345](grh_nat_le_of_has_log_bound.md) yields $`2n_D(m_D)\le r_Dt_{\mathrm{aux},D}`$. Hence $`|n|\le r_Dt_{\mathrm{aux},D}`$.

The chosen-place general linear group divisibility lemma ([the order of a product of general linear groups at the chosen places divides the chosen group order](grh_card_gl_dvd_chosen_group_order.md)) now gives

```math
\#(H_n)\mid{\#\mathcal G_{rt}}.
```

Concretely, choose an injection $`n\hookrightarrow\{0,\ldots,r_Dt_{\mathrm{aux},D}-1\}`$. In each factor, extend the matrix by the identity on the complementary coordinates, with zero off-diagonal blocks. This extension is a group homomorphism, and restriction to the embedded coordinates recovers the original matrix, so the product homomorphism is injective. Lagrange's theorem gives the displayed divisibility. Transitivity with $`\#(A_g)\mid\#(H_n)`$ proves the claim. The argument also applies to $`n=\varnothing`$.

*Results from the literature on which this result depends:* Unitary group of a Hermitian form over a CM field, its real and adelic points, and its integral subgroup [V. Platonov and A. Rapinchuk, *Algebraic Groups and Number Theory*, §2.3.3, (2.21), pp. 84–85; §5.1, pp. 248–250].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/ChosenPlaceLevels.lean#L75-L79)

```lean
lemma card_classAut_dvd_chosenGroupOrder (hn : Fintype.card n ≤ 2 * D.n D.m) (hK : K ≤ Kf _ n) g :
    .card (classAut stdRatPoints K g) ∣ D.chosenGroupOrder := .trans (Subgroup.card_dvd_of_injective
  ((Kf.reduceFamily _).comp (.comp (.subgroupComap ..) (Subgroup.inclusion fun _ ↦ (hK ·.2))))
  ((injective_iff_map_eq_one _).2 (Subtype.ext <| (D.classAut_eq_bot_of_le_chosenLevel le_rfl hn
  _).le ⟨·.2.1, _, ·, rfl⟩))) (D.card_GL_dvd_chosenGroupOrder (hn.trans D.nat_le_of_hasLogBound))
```
