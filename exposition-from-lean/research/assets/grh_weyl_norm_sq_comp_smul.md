---
type: lemma
title: "Scaling the Weyl squared norm after composition with a multiplicative map"
status: draft
source:
  kind: note
depends_on: [grh_weyl_norm_sq_smul]
uses_definitions: [grh_weyl_norm_sq, grh_std_tableau, grh_is_std_tableau_set, grh_weyl_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylNormSq_comp_smul"
  module: "Lib.GLn.Branching.BranchingVector"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Branching/BranchingVector.lean"
  lines: "31-32"
  statement_hash: "8a123f630c65"
  proof_hash: "e7d0fd668070"
---

## Statement

Let $`\Phi`$ be a finite set, let $`n`$ be a family of finite sets indexed by $`\Phi`$, and let $`\kappa:\Phi\to\mathbb N\to\mathbb N`$. Set $`I_{n,\kappa}=\prod_{\tau\in\Phi}\mathcal T^{\mathrm{std}}(n(\tau),|n(\tau)|,\kappa(\tau))`$, where the set $`\mathcal T^{\mathrm{std}}(m,N,k)`$ of [chosen standard tableaux](../definitions/grh_std_tableau.md) consists of the fillings in the set selected by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](../definitions/grh_is_std_tableau_set.md) for $`(m,N,k)`$. For $`v:I_{n,\kappa}\to\mathbb C`$, write $`\|v\|_{G_{n,\kappa}}^2=\mathrm{Re}(\overline v^{\mathsf T}G_{n,\kappa}v)`$ for the [Weyl squared norm](../definitions/grh_weyl_norm_sq.md), where $`G_{n,\kappa}`$ is the integer [Weyl Gram matrix](../definitions/grh_weyl_gram.md) with its entries mapped to $`\mathbb C`$.

Fix $`\xi:I_{n,\kappa}\to\mathbb C`$. Let $`F`$ be a set of maps $`\mathbb C\to\mathbb C`$, each element of $`F`$ being determined by its underlying function, such that each of these maps preserves multiplication. For every $`\sigma\in F`$ and every $`t\in\mathbb C`$, with scalar multiplication of functions defined pointwise,

```math
\bigl\|\sigma\circ(t\cdot\xi)\bigr\|_{G_{n,\kappa}}^2=|\sigma(t)|^2\,\|\sigma\circ\xi\|_{G_{n,\kappa}}^2.
```

## Proof

Multiplicativity of $`\sigma`$ gives $`\sigma\circ(t\cdot\xi)=\sigma(t)\cdot(\sigma\circ\xi)`$ pointwise, and the squared Weyl norm satisfies $`\|a\cdot v\|_{G_{n,\kappa}}^2=|a|^2\|v\|_{G_{n,\kappa}}^2`$ for every $`a\in\mathbb C`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Branching/BranchingVector.lean#L31-L32)

```lean
@[simp] lemma weylNormSq_comp_smul {F} [FunLike F ℂ ℂ] [MulHomClass F ℂ ℂ] (σ : F) t :
  weylNormSq (σ ∘ (t • ξ)) = ‖σ t‖ ^ 2 * weylNormSq (σ ∘ ξ) := by convert weylNormSq_smul ..; aesop
```
