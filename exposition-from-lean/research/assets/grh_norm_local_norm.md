---
type: lemma
title: "The local norm preserves the absolute value at finite places"
status: draft
source:
  kind: note
depends_on: [lib_local_norm_valuation]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "norm_localNorm"
  module: "Lib.Adelic.Adeles.NormAbsValue"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/NormAbsValue.lean"
  lines: "23-24"
  statement_hash: "075c6eff7282"
  proof_hash: "11cbce262d62"
---

## Statement

Let $`K`$ and $`L`$ be number fields with a specified $`K`$-algebra structure on $`L`$. Let $`w`$ be a finite place of $`L`$, and let $`v`$ be the finite place of $`K`$ obtained by contracting $`w`$ along the given embedding. Write $`L_w`$ and $`K_v`$ for the corresponding completions. Let $`\mathrm{N}_{L_w/K_v}\colon L_w^\times\to K_v^\times`$ be the local norm, defined by inserting a unit at $`w`$ in a finite idele with all other components equal to $`1`$, applying the finite adelic algebra norm, and taking the component at $`v`$. Then for every $`y\in L_w^\times`$,

```math
\lVert \mathrm{N}_{L_w/K_v}(y)\rVert_v=\lVert y\rVert_w,
```

where the norms are the real-valued norms on the underlying elements of the two completions.

## Proof

The cited result is stated for the field norm $`\mathrm{N}_{L_w/K_v}`$ of the finite extension $`L_w/K_v`$. The local norm of this project is defined adelically, so we first identify the two. The algebra norm commutes with the base change $`\mathbb A_{K,f}\to K_v`$. Under this base change $`\mathbb A_{L,f}=L\otimes_K\mathbb A_{K,f}`$ becomes $`L\otimes_KK_v=\prod_{w'\mid v}L_{w'}`$, the idele $`[y]_w`$ becomes the element with component $`y`$ at $`w`$ and $`1`$ at the other places above $`v`$, and the norm of $`\prod_{w'\mid v}L_{w'}`$ over $`K_v`$ is the product of the field norms of the factors. Hence the $`v`$-component of $`\mathrm{N}_{\mathbb A_L/\mathbb A_K}([y]_w)`$ is the field norm of $`y`$ from $`L_w`$ to $`K_v`$; this is also the computation behind the norm of a single-place idele.

The norms $`\lVert\cdot\rVert_v`$ and $`\lVert\cdot\rVert_w`$ are the normalized absolute values of $`K_v`$ and $`L_w`$. With $`q`$ the residue cardinality of $`K_v`$ and $`f`$ the residue degree of $`L_w/K_v`$, these are exactly $`|\cdot|_K`$ and $`|\cdot|_L`$ in the [valuation of a local norm](../library/neukirch_algebraic_number_theory/assets/lib_local_norm_valuation.md). That result gives $`|\mathrm{N}_{L_w/K_v}(y)|_K=|y|_L`$, which is the claim. The extension $`L_w/K_v`$ is separable because the characteristic is $`0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/NormAbsValue.lean#L23-L24)

```lean
@[simp] lemma norm_localNorm y : ‖(localNorm K w y).1‖ = ‖y.1‖ := by
  simp [← finIdeleAbs_locIdele, ← adeleNorm_locIdele, finIdeleAbs_adeleNorm]
```
