---
type: definition
title: "Doubled Harish–Chandra parameter on $V$"
status: draft
depends_on: [grh_hc_parameter, grh_aux_pair_kappa, grh_aux_pair_det_exp, grh_aux_pair_2, grh_is_conj_apart]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.paramV"
  module: "New.Forms.AuxiliaryPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Forms/AuxiliaryPair.lean"
  lines: "74-74"
  statement_hash: "268959d4b911"
  proof_hash: "eec1ed73d8bc"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`w`$, with a complex embedding inducing $`w`$. Let $`r`$ and $`n`$ be finite index sets and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`E`$, $`r`$ and $`n`$. Write $`V_E^\infty`$ for the set of infinite places of $`E`$.

The auxiliary pair $`O`$ consists of the following data and conditions.

- A level datum with finite index sets $`I_{\mathrm{ch}}`$ and $`I_{\mathrm{tw}}`$ for the families of chosen places $`w^{\mathrm{ch}}_i`$ and twist places $`w^{\mathrm{tw}}_j`$, which are finite places of $`E`$. Their combined family is [injective and conjugate-disjoint](grh_is_conj_apart.md): it is injective and $`\overline{w_i}\ne w_j`$ for all indices $`i,j`$. Write $`S`$ for the set of finite places occurring in the two families.
- A sign function $`s\colon r\to\mathbb Z^\times`$ and a space $`W`$ with those signs. The space consists of a matrix $`J`$ over $`E`$, indexed by $`r\times r`$, and an invertible adelic matrix $`x`$ indexed by $`r\times r`$. The adelic Gram matrix $`x^*Jx`$, with $`J`$ embedded in the adeles and $`*`$ denoting conjugate transpose, is the standard form given by $`\mathrm{diag}(s)`$ at infinite places and the identity at finite places.
- An injection $`r\hookrightarrow n`$, a numbering function $`\mathrm{ord}\colon r\to\mathbb N`$, and the rank inequality $`|r|<|n|`$.
- Column multiplicity functions $`k^+_O,k^-_O\colon V_E^\infty\times\mathbb N\to\mathbb N`$.
- A continuous circle-valued character $`\mu`$ of the norm-one adeles of $`E`$, trivial on rational points, an integer weight function $`\mathrm{wt}_O`$ on $`V_E^\infty`$, and a family $`\psi`$ of complex-valued multiplicative characters of the finite residue fields. It is required that $`\mu`$ has weight $`\mathrm{wt}_O`$ and tame part $`\psi`$: all but finitely many $`\psi_v`$ are trivial and, on norm-one adeles with integral finite part, $`\mu`$ is the product of the infinite components raised to the corresponding integer weights and the values of $`\psi_v`$ on the finite reductions. It is also required that $`\psi_v=1`$ at every finite place $`v\notin S`$.

Set $`N=|n|`$. For $`w\in V_E^\infty`$ and $`h\in\mathbb N`$, put

```math
\kappa(w,h)=k^+_O(w,h)+k^-_O\bigl(w,\max(N-h,0)\bigr),
\qquad e_O(w)=-\sum_{1\le h< N}k^-_O(w,h),
```

where $`e_O(w)`$ is computed in $`\mathbb Z`$. These are the [mixed weight](grh_aux_pair_kappa.md) and the [determinant exponent](grh_aux_pair_det_exp.md) of $`O`$. For each $`w\in V_E^\infty`$ and each index $`i\in n`$ of the rank-$`N`$ target space $`V`$ (distinct from the source row index set $`r`$ of $`W`$), let $`p\in\{0,\ldots,N-1\}`$ be the zero-based position of $`i`$ under the fixed enumeration $`n\simeq\{0,\ldots,N-1\}`$. We write $`l_V(w,i)`$ for the doubled Harish–Chandra parameter on $`V`$, defined by

```math
\lambda_{w,p}=e_O(w)+\sum_{p< h< N}\kappa(w,h),
\qquad l_V(w,i)=2\lambda_{w,p}+N-1-2p\in\mathbb Z.
```

The sums are over natural numbers $`h`$, with an empty sum equal to zero. The entries in the formula for $`l_V`$ are combined using integer arithmetic.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Forms/AuxiliaryPair.lean#L74-L74)

```lean
/-- Twice the Harish-Chandra parameter λ + ρ of the weight (κ, e) of O on V, at the place w,
listed along the standard numbering of the basis. -/
noncomputable def AuxPair.paramV w i := hcParameter O.κ O.detExp (card n) w (equivFin n i)
```
