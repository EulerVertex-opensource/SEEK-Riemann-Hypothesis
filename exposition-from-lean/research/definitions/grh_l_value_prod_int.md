---
type: definition
title: "Integer-indexed L-value product ratio for a split tame character datum"
status: draft
depends_on: [grh_l_value_prod, grh_split_tame_char, grh_aut_char, grh_aut_char_l, grh_cm_type_2, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "lValueProdInt"
  module: "Lib.SiegelWeil.Tower.LargeSideConstantTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean"
  lines: "29-29"
  statement_hash: "98137b09939e"
  proof_hash: "781f1f2dc869"
uses_definitions: []
---

## Statement

For a [split tame character](grh_split_tame_char.md) $`\mathfrak c`$ of weight $`\mu`$ over a field $`E`$ with a CM type, and an integer $`e\in\mathbb Z`$, we write $`\Pi_{\mathfrak c}(e)`$ for the real number given by the ratio of the [L-value product](grh_l_value_prod.md) at index $`e^+`$ to the one at index $`(-e)^+`$.

**Scope and conventions.** For any subset $`S`$ of the finite places of $`E`$, a [character](grh_aut_char.md) $`\nu\in\widehat{[U(1)]}`$ and $`n\in\mathbb N`$, the L-value product is the real number

```math
\mathcal L(S,\nu,n)=\Big(\prod_{w\in S}^{\mathrm{fin}} q_w\Big)^{n^2}\cdot\prod_{z=1}^{n}\big\|L^S(\nu,z)\big\|^{2}.
```

Here $`\prod^{\mathrm{fin}}`$ is the finite-support product over $`w\in S`$ of the natural numbers $`q_w`$, the residue field cardinalities. It is computed in $`\mathbb N`$ and then viewed in $`\mathbb R`$. No finiteness of $`S`$ is assumed. If the support of the family is infinite, the finite-support product is $`1`$ by convention. The exponent is $`n^2`$, and the product over $`z`$ runs over $`\{1,\dots,n\}\subset\mathbb N`$. The norm $`\|\cdot\|`$ is real-valued, so $`\mathcal L`$ takes values in $`\mathbb R`$. Here $`L^S(\nu,\cdot)`$ is the [partial Hecke L-function](grh_aut_char_l.md) of $`\nu`$.

Let $`S`$ be the finite set of finite places supplied by $`\mathfrak c`$, and let $`\nu`$ be its character. The definition is

```math
\Pi_{\mathfrak c}(e)=\frac{\mathcal L(S,\ \nu,\ e^{+})}{\mathcal L(S,\ \nu,\ (-e)^{+})},
```

where $`e^+=\max(e,0)`$ and $`(-e)^+=\max(-e,0)`$, as natural numbers.

For $`e=0`$ both products are $`1`$ (empty product, exponent $`0`$), so the value is $`1`$. For $`e>0`$ the value is $`\mathcal L(S,\nu,e)`$. For $`e<0`$ it is $`1/\mathcal L(S,\nu,-e)`$. Division is real division with the convention $`x/0=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean#L29-L29)

```lean
noncomputable def lValueProdInt := lValueProd 𝔠.S 𝔠.ν e.toNat / lValueProd 𝔠.S 𝔠.ν (-e).toNat
```
