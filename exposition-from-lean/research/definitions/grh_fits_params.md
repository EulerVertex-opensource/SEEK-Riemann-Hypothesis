---
type: definition
title: "When an integer parameter fits an auxiliary pair"
status: draft
depends_on: [grh_params_correspond, grh_param_v, grh_aux_pair_2, grh_is_match_2, grh_fock_dual_pair_std, grh_hc_param_has_gap, grh_is_matched_pair, grh_centred_param, grh_fock_dual_pair_swap]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.FitsParams"
  module: "New.Forms.AuxiliaryPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Forms/AuxiliaryPair.lean"
  lines: "85-90"
  statement_hash: "1d32b6620921"
  proof_hash: "6e5cd8d0386a"
uses_definitions: [grh_neg_count]
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place. Let $`r`$ and $`n`$ be finite sets, let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`E`$, $`r`$ and $`n`$, and let $`l\colon V_E^\infty\times r\to\mathbb Z`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. Write $`R=|r|`$, $`N=|n|`$, $`\varepsilon_O(c)\in\mathbb Z^\times=\{1,-1\}`$ for the signs of $`O`$, and $`r_\pm=\#\{c\in r:\varepsilon_O(c)=\pm1\}`$, so that $`r_-=\#\varepsilon_O^{-1}(-1)`$ is the number of indices with sign $`-1`$. Write $`k^+(w,i)=k^+_O(w,i)`$ and $`k^-(w,i)=k^-_O(w,i)`$ for the column multiplicities of $`O`$, for $`w\in V_E^\infty`$ and $`i\in\mathbb N`$, with $`0\in\mathbb N`$.

We say that $`l`$ fits $`O`$ if the following four conditions hold.

1. Correspondence. Put $`\gamma(w)=r_-`$ and $`\gamma'(w)=\lfloor N/2\rfloor+\mathrm{wt}_O(w)`$, both regarded as integers. For $`a\in n`$, let $`p(a)\in\{0,\ldots,N-1\}`$ be its zero-based index under a fixed enumeration of $`n`$. The [doubled Harish–Chandra parameter](grh_param_v.md) on $`V`$ $`l_V(w,\cdot)`$ is given by

   $`\displaystyle l_V(w,a)=2\left(-\sum_{1\le h< N} k^-(w,h)+\sum_{p(a)< h< N}\bigl(k^+(w,h)+k^-(w,N-h)\bigr)\right)+N-1-2p(a).`$

   Here the sums range over natural numbers, their values are taken in $`\mathbb Z`$, and an empty sum is zero. For every $`w\in V_E^\infty`$, the ordered parameters $`(l_V(w,\cdot),-l(w,\cdot))`$ are required to be [matched](grh_is_match_2.md) for the [standard Fock dual pair](grh_fock_dual_pair_std.md) $`T_w=T^{\mathrm{std}}_{\gamma(w),-\gamma'(w)}`$ for the sign vectors $`(\mathbf 1,\varepsilon_O)`$, where $`\mathbf 1`$ is the constant positive sign on $`n`$ and negation is pointwise; that is, $`l`$ and $`l_V`$ [correspond](grh_params_correspond.md) for $`\varepsilon_O,\mathbf 1,\gamma,\gamma'`$. The standard dual-pair data have sign $`+1`$, integer entries $`\gamma(w)`$ and $`-\gamma'(w)+N`$, and variables indexed by $`n\times r`$ via the identity. The matching condition requires that $`l_V(w,\cdot)`$ [has gap](grh_hc_param_has_gap.md) $`500(N+R)^3`$ and that $`-l(w,\cdot)`$ has gap $`500(R+N)^3`$. For every $`a\in n`$, there must be a $`c\in r`$ such that $`a`$ and $`c`$ are [matched](grh_is_matched_pair.md) for these data and parameters, or the absolute value of the [doubled centred parameter](grh_centred_param.md) $`\xi_a`$ of $`l_V(w,\cdot)`$ for $`T_w`$ at $`a`$ must be strictly less than $`N-R`$. For every $`c\in r`$, there must be an $`a\in n`$ forming such a matched pair, or the absolute value of the doubled centred parameter $`\xi^{\mathrm{swap}}_c`$ of $`-l(w,\cdot)`$ for the [swapped pair](grh_fock_dual_pair_swap.md) $`T_w^{\mathrm{swap}}`$ at $`c`$ must be strictly less than $`R-N`$. These two bounds use integer subtraction.
2. Order. For every $`w\in V_E^\infty`$ and every $`c\in r`$,

   $`\displaystyle \mathrm{ord}_O(c)=\#\{c'\in r:\varepsilon_O(c')=\varepsilon_O(c)\ \text{and}\ \varepsilon_O(c)l(w,c)<\varepsilon_O(c)l(w,c')\}.`$

   The products use the integer values of the signs. The strict comparison counts precisely the indices of the same sign with larger signed parameter, so ties contribute zero. The same number $`\mathrm{ord}_O(c)`$ must satisfy the equation at every infinite place.
3. Vanishing of $`k^+`$. For every $`\tau\in V_E^\infty`$ and every $`i\in\mathbb N`$, if $`r_+< i`$, then $`k^+(\tau,i)=0`$.
4. Vanishing of $`k^-`$. For every $`\tau\in V_E^\infty`$ and every $`i\in\mathbb N`$, if $`r_-< i`$, then $`k^-(\tau,i)=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Forms/AuxiliaryPair.lean#L85-L90)

```lean
/-- The parameter l on W fits O: it corresponds to `AuxPair.paramV` for the weights r₋ and ⌊n/2⌋ +
wt(μ), O numbers vectors of sign ± by decreasing ±l, and k^± has length at most r_±
(r_± the number of signs ± on W; k^±(τ, i) = `colsPlus`, `colsMinus`, numbers of columns of
height i). -/
structure AuxPair.FitsParams l where
  paramsCorrespond :
    ParamsCorrespond (fun _ ↦ negCount O.signs) ((card n / 2 : ℕ) + O.weight ·) l O.paramV O.signs 1
  ord_eq w c : O.ord c = #{c' | O.signs c' = O.signs c ∧ O.signs c * l w c < O.signs c * l w c'}
  colsPlus_eq_zero τ i : card {c // O.signs c = 1} < i → O.colsPlus τ i = 0
  colsMinus_eq_zero τ i : negCount O.signs < i → O.colsMinus τ i = 0
```
