---
type: lemma
title: "The rank-twisted space character of a chain lift equals its base change"
status: draft
source:
  kind: note
depends_on: [grh_space_char_rank_twist, grh_card_x]
uses_definitions: [lib_base_change_u1_gl1, grh_data_2, grh_rank_twist, grh_chain_char, grh_data_x, grh_parameters_2, grh_data_e, grh_data_tame_char, grh_data_mu_0, grh_upsilon_u1, grh_space_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.spaceChar_rankTwist"
  module: "New.Seesaw.LiftCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LiftCharacters.lean"
  lines: "178-180"
  statement_hash: "29bc8700c345"
  proof_hash: "fd556f52abc4"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, and let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$. For every [weight-zero tame character](../definitions/grh_data_tame_char.md) $`\vartheta`$ for $`D`$ and every $`j,i\in\mathbb N`$, let $`I_{X_j}=\mathrm{Fin}(n_j-1)\sqcup\{*\}`$ be the [basis index set](../definitions/grh_data_x.md) at stage $`j`$, with $`\mathrm{Fin}(n_j-1)=\{0,\dots,\max(n_j-1,0)-1\}`$, set $`h=|I_{X_j}|`$, and let $`\nu=\mu_i^0\vartheta^i=\mu_i^0\,\vartheta_{\mathrm{aut}}^i`$ be the [chain character](../definitions/grh_chain_char.md), where $`\mu_i^0`$ is the [indexed norm-one adelic character](../definitions/grh_data_mu_0.md) and $`\vartheta_{\mathrm{aut}}`$ is the underlying norm-one adelic character of $`\vartheta`$. Let $`\upsilon`$ be the splitting character in the Weil data of $`E`$ and $`\upsilon_{U(1)}`$ its [restriction to the norm-one ideles](../definitions/grh_upsilon_u1.md). The [rank twist](../definitions/grh_rank_twist.md) of $`\nu`$ for $`I_{X_j}`$ is $`\nu\,\upsilon_{U(1)}^{\lfloor h/2\rfloor}`$. Its [twisted base change](../definitions/grh_space_char.md) $`\chi_{\nu\upsilon_{U(1)}^{\lfloor h/2\rfloor},h}`$ in rank $`h`$ equals the [base change](../library/rogawski_automorphic_representations_unitary/definitions/lib_base_change_u1_gl1.md) $`\mathrm{BC}(\nu)`$ of $`\nu`$ as a Hecke character of $`E`$. Explicitly, for every idele $`x\in\mathbb A_E^\times`$,
```math
\bigl(\nu\,\upsilon_{U(1)}^{\lfloor h/2\rfloor}\bigr)(x/\bar x)\,\upsilon(x)^{-h}=\nu(x/\bar x).
```

## Proof

By [the cardinality of the basis index set](grh_card_x.md), $`|I_{X_j}|=n_j=k+j(t+1)`$, where $`k`$ is the truncated natural-number difference $`(r+1)-m`$ of the entries $`r,m`$ of $`D`$ and $`t=5r`$. In particular, $`k=|I_{X_0}|\ge 1`$ because $`I_{X_0}`$ contains the point in its singleton summand. Thus $`r+1>m`$, and the truncated difference agrees with ordinary subtraction.

The conditions on $`D`$ express $`m`$ as a positive power of $`2`$ and $`r`$ as a positive power of $`3`$. Hence $`m`$ is even and $`r`$ is odd. It follows that $`k=r+1-m`$ is even and $`t+1=5r+1`$ is even. Consequently $`2\mid |I_{X_j}|`$ for every natural number $`j`$.

Apply [the general identity of the twisted base change of an even-rank twist with base change](grh_space_char_rank_twist.md) to the finite set $`I_{X_j}`$, the character $`\nu`$, and the Weil data on $`E`$ fixed by $`P`$. This result requires exactly the divisibility $`2\mid |I_{X_j}|`$ and gives equality of the twisted base change of the rank twist with $`\mathrm{BC}(\nu)`$. By the definitions of the rank twist, the twisted base change and the base change, evaluation of that equality at $`x`$ is the displayed formula.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LiftCharacters.lean#L178-L180)

```lean
/-- For the character ν of lift i and twist ϑ, applying `rankTwist` for X_j and then
`AutChar.spaceChar` in rank |X_j| gives the Hecke character x ↦ ν(x/x̄). -/
lemma Data.spaceChar_rankTwist {P} (D : Data P) ϑ j i :
  (rankTwist (D.chainChar ϑ i) (D.X j)).spaceChar (Fintype.card (D.X j)) =
  (D.chainChar ϑ i).baseChange := _root_.spaceChar_rankTwist (Even.two_dvd (by grind [card_X, n]))
```
