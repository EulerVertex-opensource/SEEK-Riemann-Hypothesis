---
type: lemma
title: "Integral unitary elements supported at the level prime lie in the chosen congruence subgroup"
status: draft
source:
  kind: note
depends_on: [grh_inf_supported_on_le_principal_level, grh_not_is_chosen_of_n_mem, grh_principal_level_le_chosen_level]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_data_n_2, grh_supported_on, grh_data_x, grh_chosen_level, grh_pi_g_bar, grh_is_chosen, grh_kf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.mem_chosenLevel_of_supportedOn"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "166-168"
  statement_hash: "33cde9aa4132"
  proof_hash: "f486ed7017f4"
---

## Statement

Let $`P`$ be a parameter datum and $`D`$ an admissible datum for $`P`$. Write $`E`$ for its CM number field and $`N`$ for its [selected level prime](../definitions/grh_data_n_2.md). Let $`j\in\mathbb N`$ and let $`I=X_j=\{0,\ldots,\max\{n_j-1,0\}-1\}\sqcup\{\ast\}`$ be the [basis index set](../definitions/grh_data_x.md) at stage $`j`$, where $`n_j=\max\{r+1-m,0\}+j(5r+1)`$ is the rank at stage $`j`$, $`r`$ is the row rank and $`m`$ the number of theta lifts of $`D`$. Let $`S`$ be any subset of the finite places of $`E`$. Assume that for every $`w\in S`$, the image of $`N`$ in $`\mathcal O_E`$ belongs to the prime ideal $`\mathfrak p_w`$ corresponding to $`w`$.

Let $`K_0=K_0(E,I)`$ be the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of the finite adelic unitary group on $`I`$, consisting of matrices whose entries and inverse entries are integral at every finite place. Write $`a=\overline{\pi_G}`$ for the [complex conjugate of the image](../definitions/grh_pi_g_bar.md) of $`\pi_G`$ in $`\mathcal O_E`$, where $`\pi_G`$ is the level element of $`D`$. Let $`K_{\mathrm{chosen}}`$ be the [congruence subgroup at the chosen places](../definitions/grh_chosen_level.md), the subgroup of $`K_0`$ whose reduction is the identity at each finite place $`v`$ with $`a\in\mathfrak p_v`$ and $`g_i\in\mathfrak p_v`$ for some $`i\in\{0,1\}`$, with the level prime $`g_i`$ of $`D`$ viewed in $`\mathcal O_E`$. Then every $`g\in K_0`$ whose local component is the identity outside $`S\cup\overline S`$ belongs to $`K_{\mathrm{chosen}}`$, where $`\overline S=\{\overline w:w\in S\}`$ and $`\overline w`$ is the complex-conjugate place.

## Proof

Fix $`w\in S`$. By hypothesis, $`N\in\mathfrak p_w`$ after casting $`N`$ into $`\mathcal O_E`$. Since [a finite place above the level prime and its conjugate are both unchosen](grh_not_is_chosen_of_n_mem.md), neither $`w`$ nor $`\overline w`$ is [chosen](../definitions/grh_is_chosen.md). By definition, this says that $`a\notin\mathfrak p_w`$ and $`a\notin\mathfrak p_{\overline w}`$. Thus the two nonmembership conditions in the [principal level containment for integral unitary matrices supported away from the level](grh_inf_supported_on_le_principal_level.md) hold at every $`w\in S`$.

Apply that lemma with the index set $`I`$ and the integer $`a`$. The subgroup $`G_{f,S}`$ of [elements supported](../definitions/grh_supported_on.md) on $`S\cup\overline S`$ consists exactly of elements whose local components are the identity outside $`S\cup\overline S`$. The lemma therefore puts every element of $`K_0`$ with the stated support condition in the principal congruence subgroup $`K(a)`$, the subgroup of $`K_0`$ for which every entry of $`g-1`$ lies in $`a\widehat{\mathcal O}_E`$. Since $`\overline{\pi_G}=a`$ divides $`a`$, the [containment of the principal level of any multiple](grh_principal_level_le_chosen_level.md) of $`\overline{\pi_G}`$ in the chosen level gives $`K(a)\subseteq K_{\mathrm{chosen}}`$. Composing the two inclusions proves the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L166-L168)

```lean
lemma mem_chosenLevel_of_supportedOn {S} (h : ∀ w ∈ S, ↑D.N ∈ w.1) :
    Kf .. ⊓ Gf.supportedOn (D.X j) S ≤ D.chosenLevel := (inf_supportedOn_le_principalLevel
  (D.not_isChosen_of_N_mem <| h · ·)).trans (D.principalLevel_le_chosenLevel dvd_rfl)
```
