---
type: definition
title: "Two-step transition map on S(2i) ⊗ S(2i+1)"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "TensorChain.liftInPairs"
  module: "Lib.Weil.GaussSum.LocalHomUnit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/LocalHomUnit.lean"
  lines: "124-125"
  statement_hash: "845b7b827671"
  proof_hash: "67b83fd4b497"
---

## Statement

The two-step transition map $`b^{(2)}_i`$ turns the two consecutive bilinear actions $`b_{2i}`$ and $`b_{2i+1}`$ into one linear map out of $`S_{2i}\otimes_{\mathbb C} S_{2i+1}`$, sending $`x\otimes y`$ to the composite $`b_{2i+1}(y)\circ b_{2i}(x)`$.

**Scope and conventions.** $`(S_j)_{j\in\mathbb N}`$ and $`(M_j)_{j\in\mathbb N}`$ are families of $`\mathbb C`$-vector spaces. For each $`j`$, $`b_j : S_j \to \mathrm{Hom}_{\mathbb C}(M_j, M_{j+1})`$ is $`\mathbb C`$-linear in $`S_j`$, and each $`b_j(s)`$ is $`\mathbb C`$-linear. Since $`2(i+1)=(2i+1)+1`$, the composite $`b_{2i+1}(y)\circ b_{2i}(x)`$ is a map $`M_{2i}\to M_{2(i+1)}`$.

**Definition.** For each $`i\in\mathbb N`$, we write
```math
b^{(2)}_i : S_{2i}\otimes_{\mathbb C} S_{2i+1}\to\mathrm{Hom}_{\mathbb C}\big(M_{2i},M_{2(i+1)}\big)
```
for the unique $`\mathbb C`$-linear map, given by the universal property of the tensor product, such that
```math
b^{(2)}_i(x\otimes y)=b_{2i+1}(y)\circ b_{2i}(x)\qquad(x\in S_{2i},\ y\in S_{2i+1}).
```

The bilinear map being lifted is $`(x,y)\mapsto b_{2i+1}(y)\circ b_{2i}(x)`$, obtained from composition of linear maps by precomposing its two arguments with $`b_{2i+1}`$ and $`b_{2i}`$ and then swapping the arguments to $`(x,y)`$ order.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/LocalHomUnit.lean#L124-L125)

```lean
def TensorChain.liftInPairs i : S (2 * i) ⊗[ℂ] S (2 * i + 1) →ₗ[ℂ] M (2 * i) →ₗ[ℂ] M (2 *
  (i + 1)) := lift ((LinearMap.llcomp ..).compl₁₂ (b _) (b _)).flip
```
