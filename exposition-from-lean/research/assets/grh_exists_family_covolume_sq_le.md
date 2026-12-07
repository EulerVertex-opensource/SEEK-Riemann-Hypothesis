---
type: lemma
title: "Existence of an almost spanning linearly independent family of rows with bounded index and bounded squared covolume"
status: draft
source:
  kind: note
depends_on: [grh_short_forms, grh_enough_forms, grh_has_log_bound_pos, grh_covolume_sq_le, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_card_infinite_place_e, grh_round_up_mem_icc, grh_has_gap_signs_y_param_w, grh_principal_forms_finite_dim]
uses_definitions: [grh_data_2, grh_data_b, grh_row_dim, grh_budget, grh_index_le, grh_covolume_sq, grh_data_theta, grh_main_height, grh_remainder, grh_parameters_2, grh_data_rows, grh_m_fold_twist, grh_integral_forms, grh_pairing_matrix, grh_projected_poincare, grh_ramified_columns, grh_integral_ramified, grh_norm_sq_at, grh_column, grh_has_log_lower, grh_data_x_2, grh_data_f, grh_data_a, grh_data_level_places, grh_inst_one_twist, grh_iota_at_level, grh_last_res_level, grh_parameters_n1]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.exists_family_covolumeSq_le"
  module: "New.Endgame.LongForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/LongForms.lean"
  lines: "78-92"
  statement_hash: "b379d18cf4f7"
  proof_hash: "58f93261bb34"
---

## Statement

Let $`P`$ be a parameter record and $`D`$ admissible data for $`P`$. Write $`R=\mathcal R_D`$, $`\dim R=\dim_{\mathbb C}\mathcal R_D`$, $`b=b_D=e^{\log b_D}`$, and $`\Lambda=f_D\cdot a^{\mathrm{round}}_D\cdot(\log b)^3\in\mathbb R`$. Put

```math
H \;=\; h_{\mathrm{main}}-m_D\cdot \mathrm{rem}+\log b\cdot\Lambda\in\mathbb R .
```

Here $`H`$ is the exponent written $`h_{\mathrm{cov}}`$ in Lemma 1.7 of the paper.

Then there exist $`n\in\mathbb N`$ and $`y:\{0,\ldots,n-1\}\to R`$ such that all of the following hold.

1. $`y`$ is $`\mathbb C`$-linearly independent.
2. In $`\mathbb R`$: $`\left(1-\dfrac{4}{b^{2}}\right)\dim R\le n`$.
3. There is a real $`\delta`$ with

   $`\displaystyle \delta\le 5\,\dim R\,\log(1+b^{2})\,\Lambda`$

   such that the family of rows $`y`$ has integrality index at most $`\delta`$. By definition this means: there is $`e:\mathbb N\to\mathbb R`$ with $`\sum_{l\in U}e(l)\le\delta`$ for every finite set $`U\subseteq\mathbb N`$ (not only sets of primes), and for every prime $`l`$, every $`l`$-adic place with embedding $`\iota_p`$ for $`p=l`$ and every $`\vartheta\in\mathrm{Twist}^{(m)}`$ with $`\gcd(l,\mathrm{level\,norm}(\vartheta))=1`$, there is a matrix $`u\in\mathrm{Mat}_{n\times n}(\mathcal O_{\iota_p})`$ such that

   $`\displaystyle \exp(-e(l))\le\big\|\iota_p(\det u)\big\|\quad\text{(norm of }\mathbb C_{[l]}\text{)}`$

   and $`\Theta_{D,\vartheta}\big(\sum_k u_{ik}\cdot y_k\big)\in\mathcal A_{\kappa,\epsilon}^{\mathrm{int}}(\iota_p)`$ for all $`i\in\{0,\ldots,n-1\}`$. Here $`\mathcal O_{\iota_p}`$ is the subring for the valuation pulled back along $`\iota_p`$, a valuation subring of $`\mathbb C`$ acting on $`R`$ and on level forms by restriction of scalars. The integral forms $`\mathcal A_{\kappa,\epsilon}^{\mathrm{int}}(\iota_p)`$ are the corresponding $`\mathcal O_{\iota_p}`$-submodule of level forms, namely those $`\varphi`$ with $`\lVert\varphi(g)\rVert_{\iota_p,g}\le 1`$ for all $`g`$, where the norm denotes the Weyl gauge for weights $`(\kappa,\epsilon)`$.
4. For every field automorphism $`\sigma`$ of $`\mathbb C`$,

   $`\displaystyle \mathrm{covol}_{\mathrm{sq}}\,(\Theta_{D,1}\circ y)\,\sigma\le\exp(n\cdot H).`$

Here $`1\in\mathrm{Twist}^{(m)}`$ is the distinguished element of the set of $`m`$-fold twists (no further property of it is used), $`\Theta_{D,\vartheta}=\iota^{\mathrm{lev}}_\vartheta\big|_{R}`$, and $`\mathrm{covol}_{\mathrm{sq}}\,z\,\sigma=\|\det \mathsf M_\sigma(z)\|`$, where $`\mathsf M_\sigma(z)`$ is the pairing matrix of $`z`$ for the constant family $`\sigma`$.

## Proof

Write $`P_s=P_D^{\mathrm{proj}}(s):\mathcal C_{\mathrm{ram}}\to R`$ for $`s\in\mathsf G`$, $`I=\mathcal C_{\mathrm{ram},\mathrm{int}}`$, and $`d_C=\dim_{\mathbb C}\mathcal C_D`$. We use natural-valued dimensions, viewed as real numbers in the real inequalities.

By the short-forms lemma ([Lemma A.718](grh_short_forms.md)), choose $`q\in\mathbb Q_{>0}`$, the complex-linear maps $`B_s=qP_s`$, and a subset $`S\subseteq I`$ spanning $`\mathcal C_{\mathrm{ram}}`$ over $`\mathbb C`$. The distinguished $`1`$ is the trivial twist ([Trivial twist](../definitions/grh_inst_one_twist.md)) used in that lemma. Its twist-place set is $`Q=\varnothing`$, so the additional $`m`$-fold power condition of [Definition A.487](../definitions/grh_m_fold_twist.md) is vacuous. The budget in the lemma is $`\Lambda`$ by [Definition A.362](../definitions/grh_budget.md), and the exponent is $`h_{\mathrm{main}}-m_D\mathrm{rem}+\Lambda\log b=H`$. Thus for every $`\varphi\in S`$, $`s\in\mathsf G`$, and field automorphism $`\sigma`$ of $`\mathbb C`$,

```math
\|\Theta_{D,1}(B_s\varphi)\|_\sigma^2\le \exp(H).
```

For each finite $`t\subseteq\mathsf G`$, the index clause of the short-forms lemma gives integrality index at most $`\#t\,d_C\,\Lambda`$ for any finitely indexed family in $`\bigcup_{s\in t}B_s(I)`$.

By [Lemma A.716](grh_enough_forms.md), $`\dim R>0`$ and there is a finite $`t\subseteq\mathsf G`$ such that

```math
\#t\,d_C\le 5\dim R\log(1+b^2),\qquad
\bigl(1-4/b^2\bigr)\dim R
\le \dim_{\mathbb C}\!\left(\sum_{s\in t}\mathrm{range}P_s\right).
```

The subspace sum is the supremum in that lemma. The natural-valued dimension in [Definition A.442](../definitions/grh_row_dim.md) is zero in infinite dimension, so $`\dim R>0`$ implies that $`R`$ is finite-dimensional.

To show $`\Lambda>0`$, put $`L_X=\log x^{(D)}`$ and $`L_B=\log b_D=\log b`$. Admissibility ([Definition A.373](../definitions/grh_data_2.md)) gives $`m_D\ge\exp(L_X/2)`$, $`m_D=2^{j+1}`$, and $`32L_X\ge s_D=22(j+1)`$ for some $`j\in\mathbb N`$. Hence $`s_D\ge22`$, and the scale inequalities give

```math
L_B\ge 10^6\log x_{1,D}\ge 10^{12}L_X>0.
```

Since $`N_0`$ divides the positive integer $`2(d+1)`$, we have $`N_0>0`$. The identity unit gives $`\varphi(N_0)\ge1`$. Applying [Lemma A.368](grh_card_infinite_place_e.md) to $`E_D=E(P,s_D)`$ yields

```math
f_D=3^{\lfloor\log_3 s_D\rfloor+5}2^{s_D}\varphi(N_0)
\ge 2^{s_D}=m_D^{22}\ge \exp(11L_X).
```

The modulus $`N_1(P,s_D)=N_0\,3^{\lfloor\log_3 s_D\rfloor+5}2^{s_D}`$ of [Definition A.365](../definitions/grh_parameters_n1.md) is positive, so rounding in [Definition A.356](../definitions/grh_data_a.md) gives $`a_D^{\mathrm{round}}\ge xb=\exp(L_X+L_B)`$. Multiplying these lower bounds and using $`L_B^3=\exp(3\log L_B)`$ gives

```math
\exp\!\bigl(11L_X+(L_X+L_B)+3\log L_B\bigr)\le\Lambda.
```

This is a logarithmic lower bound in the sense of [Definition A.377](../definitions/grh_has_log_lower.md), so [Lemma A.378](grh_has_log_bound_pos.md) gives $`\Lambda>0`$.

Set $`Y=\bigcup_{s\in t}B_s(S)\subseteq R`$. Choose a basis $`y=(y_0,\ldots,y_{n-1})`$ of the finite-dimensional span of $`Y`$ from $`Y`$, with $`n=\dim_{\mathbb C}\mathrm{span}_{\mathbb C}Y`$. This proves item 1. For each $`s`$, linearity and the spanning property of $`S`$ give $`\mathrm{span}_{\mathbb C}B_s(S)=B_s(\mathcal C_{\mathrm{ram}})=\mathrm{range}B_s`$. Since $`q\ne0`$, we have $`\mathrm{range}B_s=\mathrm{range}P_s`$. Thus

```math
\mathrm{span}_{\mathbb C}Y=\sum_{s\in t}\mathrm{range}P_s,
```

and the dimension bound of [Lemma A.716](grh_enough_forms.md) proves item 2.

Set $`\delta=\#t\,d_C\,\Lambda`$. Multiplying the cardinality bound of [Lemma A.716](grh_enough_forms.md) by $`\Lambda>0`$ gives $`\delta\le 5\dim R\log(1+b^2)\Lambda`$. Since $`S\subseteq I`$, each $`y_i`$ belongs to $`\bigcup_{s\in t}B_s(I)`$. Apply the index clause of [Lemma A.718](grh_short_forms.md) to $`y`$. It supplies a single $`e:\mathbb N\to\mathbb R`$ with $`\sum_{l\in U}e(l)\le\delta`$ for every finite $`U\subseteq\mathbb N`$, and a matrix $`u`$ for each prime, place, and permitted twist. The integral target uses $`\kappa=\kappa_Y`$ and $`\epsilon=e_D^{\mathrm{det}}(m_D)`$, as in [Definition A.717](../definitions/grh_index_le.md). These are the witnesses in item 3.

For item 4, fix $`\sigma`$ and put $`z=\Theta_{D,1}\circ y`$. Since $`Q=\varnothing`$, the level-places datum $`S_1=\mathsf P_D(1)`$ consists of the finite chosen-place family and has the required injective, conjugate-disjoint place map on $`E_D`$ ([Level places attached to admissible data and a tame character](../definitions/grh_data_level_places.md)). Let $`H_1`$ be the final residue-level subgroup ([The final residue-level subgroup](../definitions/grh_last_res_level.md)) and let $`\chi_1`$ be its character. By [Definition A.338](../definitions/grh_iota_at_level.md), the codomain of $`\iota^{\mathrm{lev}}(1)`$ is $`\mathcal A^{\mathrm{lev}}_{S_1}(H_1,\chi_1,\kappa_Y,e_D^{\mathrm{det}}(m_D))`$ on the standard final space with matrix index set $`I_{Y,D}(m_D)`$ and the chosen archimedean embeddings. By [Definition A.440](../definitions/grh_data_theta.md), $`\Theta_{D,1}`$ restricts this lift to $`R`$, so all $`z_a`$ lie in that same level space.

Every $`y_a\in Y`$ has the form $`B_s\varphi`$ with $`s\in t`$ and $`\varphi\in S`$, so the short-forms lemma gives $`\|z_a\|_\sigma^2\le\exp(H)`$. Apply [Lemma A.170](grh_covolume_sq_le.md) in this level space with family length $`n`$ and exponent $`H`$. Its pairing matrix applies the same $`\sigma`$ to the coordinates of every row before pairing ([Class-sum Gram pairing matrix of coordinatewise conjugated level forms](../definitions/grh_pairing_matrix.md)). Thus it is $`\mathsf M_\sigma(z)`$ for the constant automorphism family in [Definition A.169](../definitions/grh_covolume_sq.md). Hence

```math
\mathrm{covol}_{\mathrm{sq}}(\Theta_{D,1}\circ y,\sigma)\le\exp(nH).
```

For $`n=0`$ the norm hypothesis is vacuous and the empty determinant gives $`1=\exp(0H)`$. The choice of $`\sigma`$ was arbitrary. $`\qquad\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/LongForms.lean#L78-L92)

```lean
lemma Data.exists_family_covolumeSq_le (D : Data P) : ∃ n, ∃ y : Fin n → _, LinearIndependent ℂ y ∧
    (1 - 4 / D.b ^ 2) * D.rowDim ≤ n ∧
  (∃ δ ≤ 5 * D.rowDim * log (1 + D.b ^ 2) * D.budget, D.IndexLe y δ) ∧ ∀ σ,
  covolumeSq (D.Θ 1 ∘ y) σ ≤ exp (n * (D.mainHeight - D.m * D.remainder + D.logB * D.budget)) := by
  obtain ⟨⟨q, q0, B, hB, ⟨S, hS, sp, size⟩, index⟩, -, -, t, ht, big⟩ :=
    D.short_forms, D.enough_forms
  -- the family: a basis among the translates
  let Y := Set.image2 (B ·) t S
  obtain ⟨y, hy, -, i⟩ := exists_fun_fin_finrank_span_eq ℂ Y
  rw [(by simp [Y, ← Set.iUnion_image_left, span_iUnion₂, sp]
          simp [hB, range_smul, q0.ne'] : iSup _ = span ℂ Y)] at big
  -- index and length
  exact ⟨_, y, i, big, ⟨_, mul_le_mul_of_nonneg_right ht (HasLogBound.pos D).le, index t _ y
    (Set.image2_subset_left hS <| hy ·)⟩, fun σ ↦ covolumeSq_le
    (have ⟨s, _, φ, h, e⟩ := hy ·; by simpa [e] using size φ h s σ)⟩
```
