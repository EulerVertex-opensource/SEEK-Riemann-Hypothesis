---
type: lemma
title: "Trivial rational stabilizers at the initial column level"
status: draft
source:
  kind: note
depends_on: [grh_class_aut_eq_bot_of_le_chosen_level, grh_card_x]
uses_definitions: [grh_column_level, grh_parameters_2, grh_data_2, grh_chosen_level, grh_class_aut]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.classAut_columnLevel_eq_bot"
  module: "New.Columns.ColumnDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ColumnDefs.lean"
  lines: "66-67"
  statement_hash: "cf195b12d14e"
  proof_hash: "768d386b88e2"
---

## Statement

Let $`P`$ be a [parameter datum](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) for $`P`$. Let $`E`$ be the CM field of $`D`$ and let $`X=X_0`$ be the disjoint union of $`\{0,\ldots,\max(n_0-1,0)-1\}`$ and a singleton, where $`n_0`$ is the rank of $`D`$ at stage $`0`$ and the first set is empty when $`\max(n_0-1,0)=0`$. Write $`e`$ for the singleton index. Let $`G=G_f(E,X)`$ be the group of invertible $`X\times X`$ matrices over the finite adeles of $`E`$ satisfying $`g^*g=I_X`$, where $`*`$ is conjugate transpose for the CM involution. Let $`\Gamma_{I_X,f}`$ be the image in $`G`$ of the corresponding unitary group over $`E`$.

Let $`K_{\mathrm{chosen}}`$ be the [principal congruence subgroup at the chosen places](../definitions/grh_chosen_level.md) on $`X`$. The stage-zero [column level](../definitions/grh_column_level.md) $`K=K^{\mathrm{col}}_0`$ is the intersection of $`K_{\mathrm{chosen}}`$ with the subgroup of $`G`$ consisting of matrices whose entries and inverse entries lie in the ring $`\widehat{\mathcal O}_E`$ of integral finite adeles and whose $`e`$-row agrees with that of $`I_X`$ modulo $`\pi\widehat{\mathcal O}_E`$, where the chosen algebraic integer $`\pi`$ of $`D`$ is viewed in the finite adeles. For every $`g\in G`$, the stabilizer of the coset $`gK`$ under left multiplication by $`\Gamma_{I_X,f}`$ is trivial:

```math
\Gamma_{I_X,f}\cap gKg^{-1}=\{1\}.
```

## Proof

The definition of the column level gives $`K\subseteq K_{\mathrm{chosen}}`$ because $`K_{\mathrm{chosen}}`$ is the first factor in the subgroup intersection.

Write $`n(j)=n_j`$ for the rank of $`D`$ at stage $`j`$, and let $`k`$, $`t`$, and $`m`$ be the column rank, the parameter $`t`$, and the number of theta lifts of $`D`$. By the [cardinality of the basis index set](grh_card_x.md), we have $`|X|=n(0)`$. The rank formula $`n(j)=k+j(t+1)`$ and the nonnegativity of the natural-number parameters give

```math
|X|=n(0)=k\le k+m(t+1)=n(m)\le 2n(m).
```

The [triviality of rational stabilizers below the chosen congruence level](grh_class_aut_eq_bot_of_le_chosen_level.md) applies to any subgroup of the finite adelic unitary group on a finite index set, provided that the subgroup lies in the chosen level on that set and that the set has cardinality at most $`2n(m)`$. The inclusion and inequality just proved verify these two conditions for $`K`$ and $`X`$. Hence for every $`g\in G`$ the stabilizer subgroup $`\Gamma_{I_X,f}\cap gKg^{-1}`$ at $`g`$ is trivial. By definition, its elements are precisely the $`\gamma\in\Gamma_{I_X,f}`$ such that $`g^{-1}\gamma g\in K`$. The trivial subgroup is $`\{1\}`$, as claimed.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ColumnDefs.lean#L66-L67)

```lean
lemma classAut_columnLevel_eq_bot : ∀ g, classAut stdRatPoints (D.columnLevel 0) g = ⊥ :=
  D.classAut_eq_bot_of_le_chosenLevel inf_le_left (by grind [card_X])
```
