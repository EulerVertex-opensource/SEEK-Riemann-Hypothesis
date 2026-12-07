---
type: definition
title: "Tuple idempotent: tensor product of label idempotents over a family of finite fields"
status: draft
depends_on: [grh_pi_tensor_elem, grh_label_idem, grh_faithful_char, grh_label_char]
uses_definitions: [grh_label_idem, grh_pi_tensor_elem]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "tupleIdem"
  module: "Lib.LocalGL.Green.LabelIdempotents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/LabelIdempotents.lean"
  lines: "108-108"
  statement_hash: "008e050f05e9"
  proof_hash: "543b0ec8e23c"
---

## Statement

The tuple idempotent is the image, under the [group-algebra tensor product map](grh_pi_tensor_elem.md) into the group algebra of the product group, of the family of label idempotents indexed by $`w\in\iota`$.

**Scope and conventions.** Let $`n`$ and $`\iota`$ be finite types. For each $`w\in\iota`$ let $`k_w`$ be a finite field, and let $`c=(c_w)_{w\in\iota}`$ with $`c_w\in k_w[X]`$. For each $`w`$, write $`G_w=\mathrm{GL}_n(k_w)`$. The label idempotent $`e_{c_w}\in\mathbb{C}[G_w]`$ is defined as follows. Let $`\Xi_w`$ be the evaluation on $`G_w`$ of the Hall function attached to $`c_w`$ using the chosen injective complex multiplicative character of the algebraic closure of $`k_w`$. Then

```math
e_{c_w}=\begin{cases}\displaystyle\sum_{g\in G_w}\frac{\Xi_w(1)}{|\mathrm{GL}_n(k_w)|}\,\overline{\Xi_w(g)}\;[g] & \text{if } c_w\text{ is monic and squarefree, }\deg c_w=|n|,\ c_w(0)\ne0,\\[1ex] 0 & \text{otherwise,}\end{cases}
```

where $`|n|=\mathrm{card}(n)`$ and $`[g]`$ denotes the basis element of $`g`$.

The map $`\bigotimes^{\mathrm{grp}}:\big(\prod_{w}\mathbb{C}[G_w]\big)\to\mathbb{C}\big[\prod_w G_w\big]`$ is the monoid homomorphism sending $`x=(x_w)`$ to

```math
\sum_{s\in\prod_w G_w}\Big(\prod_{w}x_w(s_w)\Big)[s],
```

where $`x_w(s_w)`$ is the coefficient of $`[s_w]`$ in $`x_w`$. This is the external tensor product $`\bigotimes_w x_w`$.

**Definition.**

```math
e^{\otimes}(n,c)\;:=\;\bigotimes^{\mathrm{grp}}\big((e_{c_w})_{w\in\iota}\big)=\bigotimes_{w\in\iota}e_{c_w}\in\mathbb{C}\Big[\prod_{w\in\iota}\mathrm{GL}_n(k_w)\Big].
```

The finite matrix index type $`n`$ is the explicit first argument, followed by the polynomial family $`c`$. The same $`n`$ is used in every factor. The family $`(e_{c_w})_{w\in\iota}`$ is the function $`w\mapsto e_{c_w}`$. Its codomain type depends on $`w`$ through $`k_w`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/LabelIdempotents.lean#L108-L108)

```lean
noncomputable def tupleIdem := piTensorElem (labelIdem n <| c ·)
```
