---
type: lemma
title: "Principal congruence level of any multiple of $\\overline{\\pi_G}$ lies in the chosen level"
status: draft
source:
  kind: note
depends_on: [grh_principal_level_le_level_of]
uses_definitions: [grh_pi_g_bar, grh_chosen_level, grh_parameters_2, grh_data_2, grh_level_of_2, grh_chosen_place, grh_principal_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.principalLevel_le_chosenLevel"
  module: "New.Data.ChosenPlaceLevels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/ChosenPlaceLevels.lean"
  lines: "62-63"
  statement_hash: "478a0737033b"
  proof_hash: "e027b13deb67"
---

## Statement

Let $`P`$ be [parameters](../definitions/grh_parameters_2.md), $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$, $`E`$ the field of $`D`$ (a CM number field), $`n`$ a finite set, and $`a\in\mathcal O_E`$ an integer of $`E`$ with $`\overline{\pi_G}\mid a`$, where $`\overline{\pi_G}`$ is the [complex conjugate of the image](../definitions/grh_pi_g_bar.md) of $`\pi_G`$. Then
```math
K(a)\le K_{\mathrm{chosen}}
```
as subgroups of $`G_f(E,n)`$. Here the principal congruence level $`K(a)`$ is the set of $`g`$ in $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ with all entries of $`g-1`$ in $`a\widehat{\mathcal O}_E`$. The group $`K_{\mathrm{chosen}}`$ is the [congruence subgroup at the chosen finite places](../definitions/grh_chosen_level.md), the [congruence level subgroup](../definitions/grh_level_of_2.md) $`K(\mathbf w,\{1\})`$ for the family $`\mathbf w`$ of chosen places and the trivial subgroup; it consists of the elements of $`K_0`$ whose reduction at every chosen place is trivial. The chosen places are the finite places of $`E`$ whose ideal contains both $`\overline{\pi_G}`$ and some level prime $`g_i`$. No nonvanishing of $`a`$, nonemptiness of $`n`$, or nonemptiness of the family of chosen places is assumed.

## Proof

By definition $`K_{\mathrm{chosen}}=K(\mathbf w,\{1\})`$. The index set is $`\iota=\coprod_{i\in\{0,1\}}\mathcal P_i`$, where $`\mathcal P_i`$ is the set of [chosen places above](../definitions/grh_chosen_place.md) $`g_i`$, and $`\mathbf w`$ sends $`x=(i,w)`$ to the underlying finite place $`w`$ of $`E`$. The [inclusion of a principal congruence subgroup in a level defined by residue reduction](grh_principal_level_le_level_of.md) says that for any family $`\mathbf w=(w_x)_{x\in\iota}`$ of finite places in $`\Sigma_f`$ and any subgroup $`H`$, if $`a\in\mathfrak p_{w_x}`$ for every $`x\in\iota`$, then $`K(a)\le K(\mathbf w,H)`$. Its reason is as follows. Take $`g`$ in $`K(a)`$. Then $`g`$ lies in $`K_0`$, and every entry of $`g-1`$ lies in $`a\widehat{\mathcal O}_E`$. At a place $`w_x`$ whose ideal contains $`a`$, the local component of $`a\widehat{\mathcal O}_E`$ lies in the maximal ideal of the local integers. Hence the reduction of $`g`$ at $`w_x`$ is the identity matrix. Therefore the reduction family of $`g`$ is the identity of $`\prod_x\mathrm{GL}_n(k_{w_x})`$, which lies in $`H`$ because $`H`$ is a subgroup. So $`g\in K(\mathbf w,H)`$. Apply it with the family of chosen places and $`H=\{1\}`$. It remains to show $`a\in\mathfrak p_w`$ for every $`x=(i,w)\in\iota`$. Fix $`x=(i,w)`$. Then $`w\in\mathcal P_i`$, so $`\overline{\pi_G}\in\mathfrak p_w`$ and $`g_i\in\mathfrak p_w`$. Since $`\overline{\pi_G}\mid a`$ and ideals are closed under multiples, $`a\in\mathfrak p_w`$. This is the pointwise statement, and it holds for every $`x`$. Applying the lemma with $`H=\{1\}`$ gives $`K(a)\le K(\mathbf w,\{1\})=K_{\mathrm{chosen}}`$. The argument covers the degenerate cases. If $`a=0`$ then $`\overline{\pi_G}\mid 0`$ holds trivially and the hypothesis is still just membership of $`0`$ in each ideal. If the chosen-place family is empty, the premise is vacuous.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/ChosenPlaceLevels.lean#L62-L63)

```lean
lemma principalLevel_le_chosenLevel {a} (h : D.piGBar ∣ a) : principalLevel n a ≤ D.chosenLevel :=
  principalLevel_le_levelOf (Ideal.mem_of_dvd _ h ·.2.2.1)
```
