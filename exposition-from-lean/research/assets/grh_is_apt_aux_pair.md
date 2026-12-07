---
type: lemma
title: "Good label families are apt for each auxiliary pair of a twist"
status: draft
source:
  kind: note
depends_on: [grh_card_row_index, grh_omega_zpow_mul_pow_eq_one, grh_is_chosen_chosen_place, grh_r_odd, grh_t_odd]
uses_definitions: [grh_lift_index, grh_good_tuple_families, grh_is_apt, grh_aux_pair, grh_rank_diff, grh_pi_g_bar, grh_row_index, grh_data_level_places, grh_char_name, grh_faithful_char, grh_good_tuples, grh_data_chosen, grh_lift_tame_part]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isApt_auxPair"
  module: "New.Selmer.HeckeStableSubspaces"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/HeckeStableSubspaces.lean"
  lines: "22-30"
  statement_hash: "fecaca5d93b6"
  proof_hash: "50cbdf00ed71"
---

## Statement

Let $`P`$ be a parameter record, let $`D'`$ be admissible data for $`P`$, and let $`\vartheta'`$ be a twist of $`D'`$, with underlying tame character $`\vartheta'^{\mathrm{tame}}`$ and tame part $`\psi_{\vartheta'}`$. Write $`E`$ for the CM field of $`D'`$, $`m`$ for its number of theta lifts, $`r`$ for its row rank, $`t`$ for its natural number $`t`$, and $`M=M_\omega(s)`$ for the residue-character order parameter at its tower exponent $`s`$. For $`i\in\{0,1\}`$, let $`C_i`$ be the finite set of places $`w`$ of $`E`$ whose prime ideals contain both the prime $`g_i`$ of $`D'`$ and $`\overline{\pi_G}`$, the [conjugate of the image](../definitions/grh_pi_g_bar.md) of $`\pi_G`$ in $`\mathcal O_E`$. Write $`k_w`$ for the residue field at $`w`$.

Fix $`j\in\mathbb N`$ with $`1\le j\le m`$. Let $`c=(c_{i,w})_{i\in\{0,1\},\,w\in C_i}`$ be a family with $`c_{i,w}\in k_w[X]`$. Suppose $`c\in\mathcal T^{\mathrm{good}}`$, the set of [good tuple families](../definitions/grh_good_tuple_families.md) of $`D'`$. This means that for each $`i`$, every $`c_{i,w}`$ is a label of degree $`r`$ and satisfies $`c_{i,w}(x)\ne 0`$ for every $`x\in k_w`$ with $`x^M=1`$, and there is some $`w\in C_i`$ for which $`c_{i,w}`$ is a primitive label of degree $`r`$. A label of degree $`d`$ is a monic squarefree polynomial of degree $`d`$ with nonzero constant term. A primitive label is a label that is irreducible and has a root of multiplicative order $`|k_w|^d-1`$ in an algebraic closure of $`k_w`$.

Then $`O`$ and $`c`$ are [apt](../definitions/grh_is_apt.md) for $`\vartheta'`$, where $`O=O_{\vartheta'^{\mathrm{tame}},j}`$ is the [auxiliary pair](../definitions/grh_aux_pair.md) of $`D'`$ attached to $`\vartheta'^{\mathrm{tame}}`$ and $`j`$. Explicitly, let $`R=I_Y`$ be the [row index set](../definitions/grh_row_index.md), let $`N=R\sqcup\{0,\dots,t-1\}`$, and set $`\rho=|R|`$ and $`\delta=\max(|N|-|R|,0)`$.

- The level-place structure of $`O`$ equals the datum $`\mathsf P_{\vartheta'^{\mathrm{tame}}}`$ of [level places](../definitions/grh_data_level_places.md).
- There is an integer index $`\ell\in\mathbb N`$ with $`1\le\ell\le m`$ such that $`\psi_O=\omega^\ell\psi_{\vartheta'}`$ as families of residue characters, where $`\omega=(\omega_w)_w`$ is the family of residue characters of $`D'`$ and the power uses the image of $`\ell`$ in $`\mathbb Z`$.
- Both $`\rho`$ and $`\delta`$ are odd, and $`\rho\le r`$ and $`\delta\le t`$.
- Every $`c_{i,w}`$ is a label of degree $`\rho`$.
- For every $`k\in\{0,1\}`$, there is a chosen index $`(i,w)`$ with $`g_k\in w`$ such that either $`\rho=r`$ and $`c_{i,w}`$ is a primitive label of degree $`\rho`$, or $`\rho=1`$ and $`c_{i,w}=X-1`$.
- For every chosen index $`(i,w)`$, the twisted label has no root at $`1`$. This is the polynomial $`c_{i,w}^{(a_w^{-1})}`$ obtained from $`c_{i,w}`$ by scaling its roots by $`a_w^{-1}`$, where $`a_w=\mathrm{name}_{\omega_{k_w}}(\psi_O(w))\in k_w^\times`$ is the [name](../definitions/grh_char_name.md) of $`\psi_O(w)`$ relative to the [chosen faithful character](../definitions/grh_faithful_char.md) $`\omega_{k_w}`$ of $`k_w`$, the project's fixed character-to-unit isomorphism.

## Proof

By the definition of $`\mathcal T^{\mathrm{good}}`$, membership in this family set is membership in the product of the two sets $`\mathrm{Lab}^{\mathrm{good}}_{r,M}`$ of [allowed polynomial tuples with a primitive label](../definitions/grh_good_tuples.md), after currying the family. The filter condition defining $`\mathrm{Lab}^{\mathrm{good}}_{r,M}`$ therefore gives for each $`i`$ a degree-$`r`$ label at every $`w\in C_i`$, the exclusion of every root $`x\in k_w`$ with $`x^M=1`$, and a witness $`w\in C_i`$ carrying a primitive label. Here the degree parameter is $`|R|=r`$ by [the cardinality of the row index set](grh_card_row_index.md).

The first component of $`O`$ is the level-place structure $`\mathsf P_{\vartheta'^{\mathrm{tame}}}`$. Its chosen indices are the pairs $`(i,w)`$ with $`w\in C_i`$, each sent to its [underlying place](../definitions/grh_data_chosen.md) $`w`$. The tame part of $`O`$ is the [lifted tame residue-character family](../definitions/grh_lift_tame_part.md) $`\mu_{j,w}=\omega_w^{j}\psi_{\vartheta',w}`$, with $`j`$ viewed in $`\mathbb Z`$. Thus $`j`$ itself witnesses the required tame-part equality. The index set $`N`$ has cardinality $`|R|+t`$, so $`\rho=r`$ and $`\delta=t`$, with the [rank difference](../definitions/grh_rank_diff.md) already nonnegative. [The oddness](grh_r_odd.md) of $`r`$ and [the oddness](grh_t_odd.md) of $`t`$ give the two oddness conditions, and both rank bounds hold with equality.

The label condition now follows from the filter condition at each chosen index. For each $`k\in\{0,1\}`$, take the primitive-label witness $`w\in C_k`$ from that same filter condition for the $`k`$-th tuple. Its index in $`O`$ is $`(k,w)`$, and $`g_k\in w`$ by the definition of $`C_k`$. Since $`\rho=r`$, this witness satisfies the primitive-label alternative.

Fix a chosen index $`(i,w)`$. Since [chosen level places have trivial tame character](grh_is_chosen_chosen_place.md), the level-place equality gives $`\psi_{\vartheta'}(w)=1`$. The formula for the tame part and [the modulus power of an integer twist at a finite place](grh_omega_zpow_mul_pow_eq_one.md) then give $`\psi_O(w)^M=1`$. Since character names preserve power-one relations, the field element underlying $`a_w`$ satisfies $`a_w^M=1`$. The root exclusion for $`c_{i,w}`$ therefore gives $`c_{i,w}(a_w)\ne 0`$.

For a polynomial $`f`$ of degree $`d`$ and a nonzero scalar $`u`$, one has $`f^{(u)}(ux)=u^d f(x)`$. Apply this with $`f=c_{i,w}`$, $`u=a_w^{-1}`$, and $`x=a_w`$, identifying units with their field elements. Since $`a_w^{-1}a_w=1`$, the twisted label evaluates at $`1`$ to $`(a_w^{-1})^r c_{i,w}(a_w)`$. Both factors are nonzero in $`k_w`$, so $`1`$ is excluded as a root. This proves the last condition of aptness for every chosen index.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/HeckeStableSubspaces.lean#L22-L30)

```lean
/-- For 1 ≤ j ≤ m every good family of labels is apt (`IsApt`) for the j-th auxiliary pair of a
twist. -/
lemma isApt_auxPair (j : D'.LiftIndex) {c} (h : c ∈ D'.goodTupleFamilies) :
  IsApt (D'.auxPair ϑ' j) c ϑ' := have h i := (mem_filter.1
    (mem_piFinset.1 (Finset.mem_map_equiv.1 h) i)).2; by refine ⟨rfl, by bound, ?_, ?_, ((h _).1 ·.2
    |>.1), (h · |>.2.elim fun w h ↦ ⟨⟨_, w⟩, w.2.2, .inl ⟨D'.card_rowIndex, h⟩⟩), fun i ↦ by
    erw [IsRoot.def, ← Units.mul_inv, scaleRoots_eval_mul]
    simp
    exact ((h _).1 _).2 _ (charName_pow_eq_one (k :=
      ResField _) (D'.omega_zpow_mul_pow_eq_one _ (isChosen_chosenPlace rfl _).2.1))⟩ <;>
    simp [D'.card_rowIndex, D'.r_odd, D'.t_odd, AuxPair.rankDiff]
```
