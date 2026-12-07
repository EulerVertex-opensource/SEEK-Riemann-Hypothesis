---
type: definition
title: "Evaluation at X of the Hecke polynomial with vector coefficients t_i"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "heckePolyEval"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "162-163"
  statement_hash: "39711cd91508"
  proof_hash: "05ef6c2cb122"
---

## Statement

We write $`\mathcal H_w[t](X)`$ for the vector in $`W`$ obtained by evaluating at $`X\in\mathbb{C}`$ the Hecke-type polynomial with coefficients $`t_i\in W`$ and local norm $`q_w`$.

**Scope and conventions.** Let $`E`$ be a number field; no CM assumption is made. Let $`n`$ be a finite set, and put $`N=|n|`$. Let $`W`$ be a complex vector space, that is, an additive commutative group with a $`\mathbb{C}`$-module structure. Let $`w`$ be a finite place of $`E`$, and let $`q_w=\mathrm N(\mathfrak p_w)\in\mathbb{N}`$ be the absolute norm of the prime ideal $`\mathfrak p_w`$ of $`w`$. Let $`t:\mathbb{N}\to W`$ and $`X\in\mathbb{C}`$.

**Definition.**

```math
\mathcal H_w[t](X)=\sum_{i=0}^{N}\Big((-X)^i\,q_w^{\binom{i}{2}}\Big)\cdot t_i\ \in W .
```

Here $`\binom{i}{2}=i(i-1)/2`$ is the binomial coefficient. The scalar $`(-X)^i\,q_w^{\binom i2}\in\mathbb{C}`$ acts on $`t_i`$ through the $`\mathbb{C}`$-module structure on $`W`$, with $`q_w`$ viewed in $`\mathbb{C}`$. The sum is over $`\{0,1,\dots,N\}`$, so $`i`$ runs from $`0`$ to $`N`$ inclusive.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L162-L163)

```lean
noncomputable def heckePolyEval := ∑ i ∈ .range (Fintype.card n + 1),
  ((-X) ^ i * w.q ^ i.choose 2) • t i
```
