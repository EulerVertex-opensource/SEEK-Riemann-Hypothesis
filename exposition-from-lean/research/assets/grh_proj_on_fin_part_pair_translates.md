---
type: lemma
title: "Finite-part projection of paired Heisenberg translates"
status: draft
source:
  kind: note
depends_on: [grh_proj_on_fin_heis_op, grh_proj_on_translate_datum, grh_mem_integral_after, grh_not_is_chosen_of_n_mem, grh_is_split_level_pi_places, grh_reduction_eq_iff_idem_mul_mem]
uses_definitions: [grh_data_tame_char, grh_admissible_translations, grh_proj_on_fin_part, grh_pi_places, grh_pair_translates, grh_translate_datum, grh_heis_fin_part, grh_translate_sum, grh_residue_over_n, grh_fin_heis_op, grh_semichar, grh_parameters_2, grh_data_2, grh_data_e, grh_data_n_2, grh_data_pi, grh_data_n, grh_space_finite_part, grh_int_vacuum, grh_g_prod, grh_is_split_level_reduction]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.projOnFinPart_pairTranslates"
  module: "New.Seesaw.GoodDatumExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GoodDatumExists.lean"
  lines: "84-97"
  statement_hash: "305ac82cf170"
  proof_hash: "815987f784d0"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`\vartheta`$ be a [tame character](../definitions/grh_data_tame_char.md) of $`D`$. Let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$, let $`N`$ be the [level prime](../definitions/grh_data_n_2.md), and let $`S=\mathcal P_\pi`$ be the [set of finite places dividing](../definitions/grh_pi_places.md) the [chosen integer](../definitions/grh_data_pi.md) $`\pi`$. Put $`q=\prod_{w\in Q}\mathrm N(w)`$, where $`Q`$ is the finite set of places of $`\vartheta`$ and $`\mathrm N(w)`$ is the absolute norm of $`w`$.

Let $`t=(t_j)_{j\in\mathbb N}`$ be a tuple of finite adelic matrices, with rows indexed by $`X_{j+1}`$ and columns by $`X_j`$ in degree $`j`$. Here $`X_j=\mathrm{Fin}(\max(n_j-1,0))\sqcup\{e_j\}`$, with $`n_j`$ the [rank](../definitions/grh_data_n.md) and $`e_j`$ the distinguished last index. Assume $`t\in\mathrm{Adm}_D(q)`$, the set of [admissible translation families](../definitions/grh_admissible_translations.md), meaning that every entry of $`\pi_G\,t_j`$ is integral at every finite place not dividing $`q`$, for every $`j`$.

Let $`V_j`$ be the Hermitian Hom space from the standard definite space on $`X_j`$ to that on $`X_{j+1}`$. Write $`W_j=\mathcal W_f(V_j)`$ for the [finite part](../definitions/grh_space_finite_part.md), the complex span in $`\mathcal S(V_j)`$ of the finite Heisenberg translates of the vacuum, $`H_j(x)=\varrho_f(x)|_{\mathcal W_f(V_j)}`$ for the [finite Heisenberg operator restricted to the finite part](../definitions/grh_heis_fin_part.md), and $`v_j=H_j(t_j)\theta^{\mathrm{vac}}_{V_j}`$ for the [translate](../definitions/grh_translate_datum.md) of the [scaled vacuum](../definitions/grh_int_vacuum.md) $`\theta^{\mathrm{vac}}_{V_j}`$. Let $`\Pi_j=P^S_{V_j}|_{\mathcal W_f(V_j)}`$ be the [projection](../definitions/grh_proj_on_fin_part.md) on $`W_j`$ onto vectors that are vacua above $`S`$, given by averaging the finite Heisenberg operators of integral matrices after retaining their components at $`S\cup\overline S`$.

For each $`i\in\mathbb N`$ and each $`y\colon X_{2i+1}\to(\mathbb Z/N\mathbb Z)^S`$, let $`a(c)`$ be the [finite adele](../definitions/grh_residue_over_n.md) with component $`\widetilde c_w/N`$ at $`w\in S`$ and zero elsewhere, where $`\widetilde c_w`$ is the least nonnegative representative of $`c_w`$. Let $`A_y`$ have entry $`-a(y(u))`$ at $`(u,e_{2i})`$ and zero in all other columns. Let $`B_y`$ have entry $`-\overline{a(y(u))}`$ at $`(e_{2i+2},u)`$ and zero in all other rows. Then in $`W_{2i}\otimes_{\mathbb C}W_{2i+1}`$, the projection of the [pair translate sum](../definitions/grh_pair_translates.md) $`\mathrm{Pair}_D(v,i)`$ is

```math
(\Pi_{2i}\otimes\Pi_{2i+1})\left(\sum_{y\colon X_{2i+1}\to(\mathbb Z/N\mathbb Z)^S} H_{2i}(A_y)v_{2i}\otimes H_{2i+1}(B_y)v_{2i+1}\right)=v_{2i}\otimes v_{2i+1}.
```

## Proof

Put $`S^*=S\cup\overline S`$. Since [the set of primes dividing](grh_is_split_level_pi_places.md) $`\pi`$ is a split level at $`N`$, every $`w\in S^*`$ contains $`N`$ in its prime ideal. The coprimality requirement on $`\vartheta`$ gives $`\gcd(gN,q)=1`$, where $`g`$ is the [product of the two primes](../definitions/grh_g_prod.md), hence $`\gcd(N,q)=1`$. An integer Bézout identity for $`N`$ and $`q`$, mapped to $`\mathcal O_E`$, shows that $`w`$ cannot also contain $`q`$. Moreover, since [a finite place above the level prime and its conjugate are both unchosen](grh_not_is_chosen_of_n_mem.md), $`\bar w`$ is not chosen for $`D`$. Thus [local integrality after scaling an admissible translation](grh_mem_integral_after.md), with multiplier $`1`$ and place set $`S^*`$, makes every $`t_j`$ integral at all places of $`S^*`$. Applying [the fact that the projection fixes an integral Heisenberg translate of the scaled vacuum](grh_proj_on_translate_datum.md) and restricting to $`W_j`$ gives $`\Pi_jv_j=v_j`$ for every $`j`$.

For a finite adelic matrix $`x`$ of the shape of $`V_j`$, let $`I(x)`$ be $`1`$ if every entry of $`x`$ is integral at every place of $`S^*`$ and $`0`$ otherwise. This is the box indicator $`\mathbf 1_{\Lambda_{S^*}}(x)`$, by membership in the integral box and integrality of the product of a finite adele with the idempotent of a set of places. Since $`\Pi_jv_j=v_j`$, the [projection of a finite Heisenberg translate of a fixed vector](grh_proj_on_fin_heis_op.md) gives

```math
\Pi_j H_j(x)v_j=I(x)H_j(x)v_j.
```

The identity holds in $`W_j`$ because its inclusion into $`\mathcal S(V_j)`$ is injective and both operators are restrictions of the corresponding operators on $`\mathcal S(V_j)`$.

Fix $`i`$. By linearity, the projection acts on each summand by projecting its two factors. If $`I(A_y)=1`$, then for every $`u\in X_{2i+1}`$ and $`w\in S`$ the entry $`-\widetilde{y(u)_w}/N`$ of the last column is integral in $`E_w`$. Since $`a(y(u))`$ is zero outside $`S`$, the last-column integrality gives that $`-a(y(u))`$ is integral at every finite place and is unchanged by multiplication by the idempotent of $`S`$. Apply the [adelic integrality criterion for split-level reduction](grh_reduction_eq_iff_idem_mul_mem.md) with split level $`S`$ at the prime $`N`$, with residue tuple $`y(u)`$, and with both the integral local tuple and the finite adele equal to zero. The required equality of local components holds since restricting $`N\cdot 0`$ to $`S`$ gives zero. The criterion therefore gives $`y(u)`$ as the reduction of the zero tuple, which is zero because [componentwise split-level reduction](../definitions/grh_is_split_level_reduction.md) is a ring homomorphism. Thus $`y(u)=0`$ for every $`u`$, and $`y=0`$. Consequently every summand with $`y\ne 0`$ has zero projected first factor and hence vanishes.

For $`y=0`$, both $`A_y`$ and $`B_y`$ are zero by the formula for $`a`$. At zero the semicharacter $`\mathrm{sc}(0)`$ in the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) $`\varrho_f`$ is $`1`$, since its additive character is evaluated at zero. Also the finite adelic vector map sends zero to zero, so the argument of the Heisenberg representation is zero, and there it acts as the identity because a Heisenberg representation acts as the identity at zero. Hence $`H_j(0)=\mathrm{id}_{W_j}`$. The projected zero summand is therefore $`\Pi_{2i}v_{2i}\otimes\Pi_{2i+1}v_{2i+1}=v_{2i}\otimes v_{2i+1}`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GoodDatumExists.lean#L84-L97)

```lean
lemma projOnFinPart_pairTranslates (ϑ : D.TameChar) {t} (ht : t ∈ D.admissibleTranslations
  ϑ.levelNorm) i : TensorProduct.map (projOnFinPart _ D.piPlaces) (projOnFinPart _ D.piPlaces)
  (D.pairTranslates (D.translateDatum t) i) = D.translateDatum t _ ⊗ₜ D.translateDatum t _ := by
  have {j y} : projOnFinPart _ D.piPlaces (heisFinPart _ y (D.translateDatum t j)) =
    boxIndicator .. • heisFinPart _ y _ := Subtype.ext (projOn_finHeisOp _
    (by exact D.projOn_translateDatum (D.mem_integralAfter ht fun w ↦ by grind
    [not_isChosen_of_N_mem, D.isSplitLevel_piPlaces.natCast_mem_iff, star_star,
    w.2.notMem_of_isCoprime_of_mem ϑ.7.coprime_mul_left.cast])) y)
  simp [pairTranslates, translateSum, *, ite_tmul]
  rw [Fintype.sum_eq_single 0 fun y hy ↦ ite_eq_right fun e ↦
    hy (funext fun i ↦ (D.isSplitLevel_piPlaces.reduction_eq_iff.2 (by
    cases i <;> simp_all [mem_integralBox, idem_mul_mem_Ô, or_imp])).symm.trans (map_zero _))]
  simp [← Pi.zero_def, residueOverN, heisFinPart, LinearMap.restrict_apply, finHeisOp,
    stdLattice.semichar]
```
