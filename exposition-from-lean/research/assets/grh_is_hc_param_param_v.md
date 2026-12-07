---
type: lemma
title: "Harish–Chandra parameter of an auxiliary pair on V"
status: draft
source:
  kind: note
depends_on: [grh_is_hc_param_hc_parameter]
uses_definitions: [grh_is_hc_param_2, grh_aux_pair_kappa, grh_aux_pair_det_exp, grh_param_v, grh_aux_pair_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.isHCParam_paramV"
  module: "New.Forms.AuxiliaryPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Forms/AuxiliaryPair.lean"
  lines: "79-79"
  statement_hash: "38612caf43c3"
  proof_hash: "36843b189fc3"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`r`$ and $`n`$ be finite index types, let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`E`$ with index sets $`r`$ and $`n`$, and put $`N=|n|`$. At an infinite place $`w`$ of $`E`$, write $`k_w^+(h)=k^+_O(w,h)`$ and $`k_w^-(h)=k^-_O(w,h)`$ for $`h\in\mathbb N`$, the column multiplicities of $`O`$. The weight data of $`O`$ on $`V`$ are the [mixed weight](../definitions/grh_aux_pair_kappa.md) $`\kappa_w(h)=\kappa_O(w,h)`$ and the [determinant exponent](../definitions/grh_aux_pair_det_exp.md) $`e_w=e_O(w)`$,

```math
\kappa_w(h)=k_w^+(h)+k_w^-(\max\{N-h,0\}),\qquad e_w=-\sum_{1\le h< N}k_w^-(h)\in\mathbb Z.
```

The entries of twice the Harish–Chandra parameter, numbered from zero, are

```math
H_w(p)=2\left(e_w+\sum_{p< h< N}\kappa_w(h)\right)+N-1-2p,\qquad p\in\mathbb N,\ p< N.
```

For every infinite place $`w`$, the [doubled Harish–Chandra parameter](../definitions/grh_param_v.md) $`i\mapsto l_V(w,i)`$ from $`n`$ to $`\mathbb Z`$ is injective, and for every $`i\in n`$ there exists $`p\in\mathbb N`$ with $`p< N`$ such that $`l_V(w,i)=H_w(p)`$.

## Proof

Let $`b`$ be the fixed bijection from $`n`$ to $`\{0,\ldots,N-1\}`$ used in the definition of $`l_V`$, and write $`b(i)`$ for its value viewed as a natural number. Fix an infinite place $`w`$. By the definition of $`l_V`$, we have $`l_V(w,i)=H_w(b(i))`$. Since $`b(i)< N`$, taking $`p=b(i)`$ proves the required existence for each $`i`$.

For natural numbers $`p< q< N`$, the indices $`p< h< N`$ split into $`p< h\le q`$ and $`q< h< N`$. Subtracting the two parameter entries in $`\mathbb Z`$ therefore gives

```math
H_w(p)-H_w(q)=2\sum_{p< h\le q}\kappa_w(h)+2(q-p)>0.
```

The sum is nonnegative because each $`\kappa_w(h)`$ is a natural number, and $`q-p>0`$. Thus $`H_w`$ is strictly decreasing on the indices $`p< N`$ and hence injective there. If two values of $`l_V(w,\cdot)`$ agree, their indices under $`b`$ agree by injectivity of $`H_w`$, and the original indices agree by injectivity of $`b`$. This proves both clauses of the statement that $`l_V`$ is [twice the Harish–Chandra parameter](../definitions/grh_is_hc_param_2.md) of $`(\kappa_O,e_O)`$ at every $`w`$. The same conclusion is the [Harish-Chandra parameter result indexed by a finite type](grh_is_hc_param_hc_parameter.md), applied with the index type $`n`$ and the weight data $`(\kappa,e)`$, since its parameter family is exactly the one defining $`l_V`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Forms/AuxiliaryPair.lean#L79-L79)

```lean
/-- For an auxiliary pair O, at each infinite place the entries of `AuxPair.paramV` are distinct and
each is an entry of twice the Harish-Chandra parameter of the weight (κ, e) of O on V
(`IsHCParam`). -/
lemma AuxPair.isHCParam_paramV : IsHCParam O.κ O.detExp O.paramV := isHCParam_hcParameter _ _ _
```
