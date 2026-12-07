---
type: definition
title: "The divided splitting of the coordinates of the j-th auxiliary pair into the big and the small block"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_lift_index, grh_data_twist, grh_aux_pair, grh_divided_splitting, grh_member_index, grh_small_classes, grh_row_index, grh_data_t, grh_fits_ranks, grh_schur_det_exp]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "splittingV"
  module: "New.Rows.ComparisonForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/ComparisonForms.lean"
  lines: "38-42"
uses_definitions: [grh_big_index]
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md), $`D`$ an [admissible datum](grh_data_2.md) over $`P`$ with number of lifts $`m`$, row rank $`r`$, [row index set](grh_row_index.md) $`R`$ and $`t=5r`$ [↗](grh_data_t.md), let $`j`$ be in the [lift index set](grh_lift_index.md) and $`\vartheta`$ a [twist](grh_data_twist.md) of $`D`$. Let $`O_{\vartheta,j}`$ be the [auxiliary pair](grh_aux_pair.md) of $`D`$ at the tame character of $`\vartheta`$ and $`j`$; its coordinate set is $`n=R\sqcup\mathrm{Fin}(t)`$ and its embedding is $`u(x)=\mathrm{inl}(x)`$. Let $`B_j`$ be the big index set and $`C=\mathrm{Fin}(2m)\sqcup\mathrm{Fin}(m)`$ the carrier index set (as in the [member choices](grh_member_index.md) node), and $`S=R\sqcup S'`$ with $`S'=\mathrm{Fin}(((t\mathbin{\dot{-}}9m)\mathbin{\dot{-}}1)\mathbin{\dot{-}} r)`$ the small index set (as in the [small classes](grh_small_classes.md) node). Then $`|S'|+|B_j|=t`$ (since $`|B_j|=r+9m+1`$ and $`t\ge r+9m+1`$ for admissible data), and we fix the bijection $`\nu:S'\sqcup B_j\to\mathrm{Fin}(t)`$ chosen from this equality of cardinalities.

The divided splitting $`V_{\vartheta,j}`$ is the [divided splitting](grh_divided_splitting.md) of $`O_{\vartheta,j}`$ along $`z:R\hookrightarrow S`$, $`z(x)=\mathrm{inl}(x)`$, with first block $`B_j`$, second block $`S`$, and divided index set $`C`$, given by:

1. the bijection $`\varepsilon:B_j\sqcup S\to R\sqcup\mathrm{Fin}(t)`$,

   $`\displaystyle \varepsilon(\mathrm{inl}b)=\mathrm{inr}\nu(\mathrm{inr}b),\qquad \varepsilon(\mathrm{inr}\mathrm{inl}x)=\mathrm{inl}x,\qquad \varepsilon(\mathrm{inr}\mathrm{inr}s)=\mathrm{inr}\nu(\mathrm{inl}s)`$

   for $`b\in B_j`$, $`x\in R`$, $`s\in S'`$ (so $`\varepsilon(\mathrm{inr}z(x))=u(x)`$);
2. the fixed embedding $`f:R\hookrightarrow B_j`$, $`f(x)=\mathrm{inl}(\mathrm{inl}x)`$;
3. the divided embedding $`d:C\hookrightarrow B_j`$, an injection chosen from $`|C|=3m\le|B_j|`$;
4. the column conditions for $`k^+_{O_{\vartheta,j}}`$ on $`B_j`$ and $`k^-_{O_{\vartheta,j}}`$ on $`S`$, which hold for admissible data.

Only the auxiliary pair depends on $`\vartheta`$; the bijection and both embeddings are the same for all twists.

## Formalization

```lean
def splittingV : DividedSplitting (BigIndex j) D.SmallIndex D.CarrierIndex (D.auxPair ϑ j)
  inl := have := rank_bounds_card_bigIndex j; ⟨.trans (.sumComm ..) (.trans
    (.sumAssoc ..) (.sumCongr 1 (equivFinOfCardEq (by simp [*]; lia)))), by tauto, inl.trans inl,
    (nonempty_of_card_le (by simp; lia)).some, by
    simp [HasColumnsBelow, schurDetExp, FitsRanks, funext_iff, *]; grind [auxPair]⟩
```
