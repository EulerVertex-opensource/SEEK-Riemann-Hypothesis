---
type: lemma
title: "The final congruence-level index in terms of triangle orders"
status: draft
source:
  kind: note
depends_on: [grh_rel_index_level_of, grh_modulus_residue_reduction, grh_std_level_index_level_of_subgroup]
uses_definitions: [grh_m_fold_twist, grh_triangle_order, grh_std_level_index, grh_level_of_2, grh_last_res_level, grh_data_u1d52a, grh_aux_pair, grh_row_index, grh_data_t, grh_grid_index, grh_data_level_places, grh_data_y, grh_block_number, grh_gram_factor, grh_rank_diff, grh_triangle_modulus, grh_aux_level, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_g_prod, grh_basis_number, grh_twist_gl]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.stdLevelIndex_lastResLevel_eq"
  module: "New.Exchange.ChainNorms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/ChainNorms.lean"
  lines: "19-37"
  statement_hash: "39137c577cb7"
  proof_hash: "f28bc20a02e9"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Write $`E`$ for the CM field of $`D`$, $`m`$ for its number of theta lifts, $`r`$ for its row rank, and $`t=5r`$ [↗](../definitions/grh_data_t.md). Write $`[t]=\{0,\ldots,t-1\}`$. Let $`R=I_Y`$ be the set of [row indices](../definitions/grh_row_index.md) and let $`I_{Y_j}=R\sqcup\bigsqcup_{a=1}^{j}[t]`$ be the [block index set](../definitions/grh_data_y.md), with the blocks ordered as written. There exist $`C\in\mathbb C`$ and $`k\in\mathbb Z`$, depending only on $`D`$, such that the following holds for every $`m`$-fold [twist](../definitions/grh_m_fold_twist.md) $`\vartheta\in\mathrm{Twist}^{(m)}`$ of $`D`$. This is a twist of weight zero whose residue characters $`\psi_w`$ satisfy $`\psi_w^n\ne 1`$ for every natural number $`1\le n\le m`$ and every place $`w`$ in its finite set $`Q_\vartheta`$. The underlying [tame character](../definitions/grh_data_tame_char.md) supplies the automorphic character, its weight-zero tame part, the condition $`\psi_w=1`$ off $`Q_\vartheta`$, disjointness of $`Q_\vartheta`$ from its conjugate, and coprimality of $`\prod_{w\in Q_\vartheta}\mathrm Nw`$ with $`gN`$, where $`g`$ is the [product of the two level primes](../definitions/grh_g_prod.md) and $`N`$ is the chosen prime level.

Let $`S`$ be the family of chosen places of $`D`$, and put $`M=\prod_{v\in S}\mathfrak p_v`$ and $`\mathfrak q_\vartheta=\prod_{w\in Q_\vartheta}\mathfrak p_w`$. Here $`\mathfrak p_v`$ denotes the prime ideal of a place $`v`$, and $`k_v`$ denotes its residue field. In the finite adelic unitary group on the index set $`I_{Y_m}`$ for the identity Hermitian form, let $`K_0`$ be the stabilizer of the standard integral lattice. Let $`J_m(\vartheta)\subseteq K_0`$ consist of the elements whose reductions are the identity at the places in $`S`$ and are block upper triangular for $`I_{Y_m}`$ at the places in $`Q_\vartheta`$. Let $`\delta_\vartheta=\delta_O`$ be the [Gram factor](../definitions/grh_gram_factor.md) of the [auxiliary pair](../definitions/grh_aux_pair.md) $`O=O_{\vartheta,1}`$ at index $`1`$ for the underlying tame character. For each $`j\in\mathbb N`$, let $`N_j(\vartheta)=\#\mathrm{GL}_{I_{Y_j}}(\mathcal O_E/(M\mathfrak q_\vartheta))`$, the [triangle order](../definitions/grh_triangle_order.md) $`\lvert\mathrm{GL}_{I_{\mathrm{false}}(0,j)}(R_{\mathrm{false}})\rvert`$ for $`\vartheta`$. Then, in $`\mathbb C`$,

```math
[K_0:J_m(\vartheta)]
= C\,\bigl(\#(\mathcal O_E/\mathfrak q_\vartheta)\bigr)^k\,\delta_\vartheta^m\,
\frac{N_m(\vartheta)}{N_0(\vartheta)N_1(\vartheta)^m}.
```

The equality uses the natural-number index and cardinalities embedded in $`\mathbb C`$. The index is finite, the denominator is nonzero, and the residue ring for the empty twist modulus has one element.

## Proof

Fix $`P`$ and $`D`$. The [chosen basis numbering](../definitions/grh_basis_number.md) $`\beta`$ gives $`\#R=r`$. For the grid $`z=\mathrm{false}`$ at $`(0,j)`$, the first two block constructions in the [index set](../definitions/grh_grid_index.md) $`I_{\mathrm{false}}(0,j)`$ add zero blocks and the last appends $`j`$ copies of $`[t]`$. Thus its index set identifies with $`I_{Y_j}`$. Let $`B_j(k_v)\subseteq\mathrm{GL}_{I_{Y_j}}(k_v)`$ be the block upper triangular subgroup for that ordered decomposition, that is, for the [block number](../definitions/grh_block_number.md) $`\mathrm{blk}_j`$.

For each $`j`$, choose the natural-number exponent $`e_j`$ furnished by the cardinality of the block upper triangular subgroup for $`R`$ and $`[t]`$. This exponent works uniformly over the residue fields. In fact an element of $`B_j(k_v)`$ is invertible exactly when every diagonal block is invertible, and the entries of the blocks strictly above the diagonal are free. Its order is therefore

```math
\#B_j(k_v)=\#\mathrm{GL}_R(k_v)\,\bigl(\#\mathrm{GL}_{[t]}(k_v)\bigr)^j\,|k_v|^{e_j}.
```

For a twist $`\vartheta`$, write $`Q=Q_\vartheta`$ and set $`q=\prod_{w\in Q}|k_w|`$, $`T=\prod_{w\in Q}\#\mathrm{GL}_{[t]}(k_w)`$, $`A_j=\prod_{v\in S}\#\mathrm{GL}_{I_{Y_j}}(k_v)`$, and $`G_j=\prod_{w\in Q}\#\mathrm{GL}_{I_{Y_j}}(k_w)`$. The $`A_j`$ depend only on $`D`$. At exponent zero the modulus is $`\mathfrak q_\vartheta`$. Its absolute ideal norm counts the elements of $`\mathcal O_E/\mathfrak q_\vartheta`$. By multiplicativity of the norm and $`\mathrm N\mathfrak p_w=|k_w|`$, this count is $`q`$. For $`Q=\varnothing`$ the ideal is the unit ideal and its norm is $`1`$.

The [level places](../definitions/grh_data_level_places.md) $`\mathsf P_\vartheta`$ form a finite injective family $`S\sqcup Q`$ disjoint from its conjugate. Thus $`M\mathfrak q_\vartheta`$ is a nonzero product of distinct, pairwise comaximal prime ideals. By the Chinese remainder theorem, $`\mathcal O_E/(M\mathfrak q_\vartheta)\cong(\prod_{v\in S}k_v)\times(\prod_{w\in Q}k_w)`$. Each listed prime divides the modulus, so [compatibility of modulus and local reduction](grh_modulus_residue_reduction.md) identifies the corresponding projection of a reduced matrix, entry by entry, with its reduction at that place. A matrix reduces to the identity modulo $`M\mathfrak q_\vartheta`$ exactly when it reduces to the identity at every listed place. The two reduction kernels therefore coincide. Since no listed prime has its conjugate in the family, the [index formula for reduction modulo an ideal](grh_std_level_index_level_of_subgroup.md) applies with the trivial subgroup and matrix index set $`I_{Y_j}`$, giving $`N_j(\vartheta)`$ as the index of this kernel in the standard lattice stabilizer on $`I_{Y_j}`$. The [simultaneous-reduction index formula](grh_rel_index_level_of.md) for the same family and the trivial subgroup gives that same index as the order of the product of the local general linear groups, namely $`A_jG_j`$. Hence $`N_j(\vartheta)=A_jG_j`$.

Applying the simultaneous-reduction formula and the product formula for subgroup indices to the [final residue-level subgroup](../definitions/grh_last_res_level.md) $`L_\vartheta`$ gives

```math
[K_0:J_m(\vartheta)]
= A_m\prod_{w\in Q}\frac{\#\mathrm{GL}_{I_{Y_m}}(k_w)}{\#B_m(k_w)}
=\frac{A_mG_m}{G_0T^m q^{e_m}}.
```

Here the local subgroup at a chosen place is the identity subgroup, and at a twist place it is $`B_m(k_w)`$. Each local index is the order of the ambient finite group divided by the order of its subgroup, by Lagrange's theorem.

For the auxiliary pair at index $`1`$, the embedding of $`R`$ into $`I_{Y_1}=R\sqcup[t]`$ is the first summand inclusion. Let $`U`$ be the product, over $`v\in S`$, of the indices in $`\mathrm{GL}_{I_{Y_1}}(k_v)`$ of the subgroups fixing each coordinate vector indexed by $`R`$. This depends only on $`D`$. By the definition of the [auxiliary level subgroup](../definitions/grh_aux_level.md) $`\bar K_O`$, these are the chosen-place subgroups of the auxiliary level. At $`w\in Q`$ the subgroup is the range parabolic for the inclusion of $`R`$. By the index of the range parabolic subgroup it has the index of the parabolic defined by the predicate of lying outside $`R`$. That predicate is false on the first block and true on the second, so its block upper triangular subgroup is exactly $`B_1(k_w)`$. The index of the auxiliary level in the standard lattice stabilizer on $`I_{Y_1}`$ is therefore $`UG_1/(G_0Tq^{e_1})`$.

The [rank difference](../definitions/grh_rank_diff.md) in the auxiliary pair is $`\Delta_O=(r+t)-r=t`$. Its [product of general linear groups at the twist places](../definitions/grh_twist_gl.md) $`\mathcal G^{\mathrm{tw}}_{\mathsf P_\vartheta,R}=\prod_{w\in Q_\vartheta}\mathrm{GL}_R(k_w)`$ has order $`G_0`$ because $`I_{Y_0}=R`$. The auxiliary pair's modulus at exponent $`1`$ is $`M\mathfrak q_\vartheta`$, so the general linear group on $`R`$ over that residue ring has order $`N_0(\vartheta)=A_0G_0`$. Substituting these quantities into the definition of $`\delta_O`$ gives

```math
\delta_\vartheta
=\frac{UG_1}{G_0Tq^{e_1}}\,\frac{G_0^2q^{tr}}{A_0G_0}
=\frac{U}{A_0}\frac{G_1}{T}\,q^{tr-e_1}.
```

The orders and indices used here are positive because the groups are finite and contain the identity. Each residue field has positive cardinality. All products over an empty family are $`1`$, so the same calculations apply to the trivial twist $`\mathbf 1`$, which has $`Q_{\mathbf 1}=\varnothing`$. For that twist $`N_j(\mathbf 1)=A_j`$ and $`\delta_{\mathbf 1}=U/A_0`$. Choose, with the exponent calculation performed in $`\mathbb Z`$,

```math
C=A_0\left(\frac{A_1}{\delta_{\mathbf 1}}\right)^m,
\qquad
k=(e_1-tr)m-e_m.
```

Using the formulas above and cancelling the nonzero factors gives

```math
\begin{aligned}
Cq^k\delta_\vartheta^m\frac{N_m(\vartheta)}{N_0(\vartheta)N_1(\vartheta)^m}
&=A_0\left(\frac{A_1A_0}{U}\right)^m q^k
  \left(\frac{UG_1}{A_0T}\right)^m q^{m(tr-e_1)}
  \frac{A_mG_m}{A_0G_0(A_1G_1)^m}\\
&=\frac{A_mG_m}{G_0T^m q^{e_m}}\\
&=[K_0:J_m(\vartheta)].
\end{aligned}
```

Both choices are independent of $`\vartheta`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/ChainNorms.lean#L19-L37)

```lean
/-- There are a number C and an integer k such that, for all m-fold twists ϑ of modulus Q, [K₀ :
J_m] = C·N(Q)^k·δ^m·N_m/(N₀N₁^m). Here J_m is the level of `Data.lastResLevel`, δ =
`AuxPair.gramFactor` of the first auxiliary pair, N_n = `Data.triangleOrder` false ϑ n. -/
lemma stdLevelIndex_lastResLevel_eq : ∃ C, ∃ k : ℤ, ∀ ϑ :
  D.MFoldTwist, let w := triangleOrder false ϑ; stdLevelIndex (levelOf _ (D.lastResLevel ϑ)) = C *
    card (D.𝔪 ϑ 0).ResRing ^ k * (D.auxPair ϑ 1).gramFactor ^ D.m * w D.m / (w 0 * w 1 ^ D.m) := by
  choose k K using card_parabolic_blockNumber D.RowIndex (Fin _)
  use D.triangleOrder false 1 0 * (D.triangleOrder false 1 1 / (D.auxPair .one 1).gramFactor) ^ D.m,
    (k 1 - D.t * card D.RowIndex) * D.m - k D.m, fun ϑ ↦ ?_
  let := Prop.linearOrder
  have f n w : _ = Nat.card (GL (D.GridIndex false 0 n) _) :=
    K n (ResField ((D.levelPlaces ϑ).twistPlace w)) ▸ index_mul_card _
  simp +instances [inf_top_eq, inf_bot_eq, ↓fun R [CommRing R] ↦ (ext fun _ ↦ forall₂_congr
    (by simp! [lt_iff_le_and_ne]) : parabolic (R := R) (· ∉ Set.range (.inl : D.RowIndex ↪ D.Y 1)) =
    parabolic (blockNumber 1)), AuxPair.gramFactor, auxPair, AuxPair.rankDiff, triangleOrder,
    triangleModulus, lastResLevel, ← f 1, ← f D.m, auxLevel, index_rangeParabolic,
    card_levelModulus_resRing, LevelPlaces.card_GL_levelModulus, field, card_ResField,
    relIndex_levelOf, Nat.card_pi, index_pi_univ, div_pow,
    prod_eq_zero_iff, zpow_sub₀, zpow_add₀, zpow_mul, prod_pow,
    -Nat.card_eq_fintype_card, Bool.cond_false, -Bool.cond_eq_ite,
    @univ_eq_empty (D.levelPlaces .one).TwistIndex _ ⟨nofun⟩]
  field_simp [prod_eq_zero_iff, NeZero.ne]; ring!
```
