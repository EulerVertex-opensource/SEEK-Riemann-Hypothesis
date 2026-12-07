---
type: lemma
title: "Pullback of index divisibility along a linear map"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_index_dvd]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IndexDvd.comap"
  module: "New.Core.ModuleIndex"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Core/ModuleIndex.lean"
  lines: "22-25"
---

## Statement

Let $`O`$ be a commutative ring, let $`U`$ and $`V`$ be $`O`$-modules, let $`M,N\subseteq V`$ and $`M',N'\subseteq U`$ be $`O`$-submodules, and let $`z\in O`$. Suppose that the [index](../definitions/grh_index_dvd.md) of $`N`$ in $`M`$ divides $`z`$, $`[M:N]\mid z`$. Let $`f\colon U\to V`$ be an $`O`$-linear map such that $`M'\subseteq f^{-1}(M)`$ and every $`x\in M'`$ with $`f(x)\in N`$ lies in $`N'`$. Then $`[M':N']\mid z`$.

## Proof

Let $`\Phi_0,\dots,\Phi_{n-1}\in M'`$. Then $`f(\Phi_k)\in M`$ for every $`k`$, so by the definition of $`[M:N]\mid z`$ [↗](../definitions/grh_index_dvd.md) there is an $`n\times n`$ matrix $`m`$ over $`O`$ with $`\det m\mid z`$ and $`\sum_k m_{ik}f(\Phi_k)\in N`$ for every $`i`$. Put $`x_i=\sum_k m_{ik}\Phi_k`$. Then $`x_i\in M'`$, and $`f(x_i)=\sum_km_{ik}f(\Phi_k)\in N`$ by linearity, so $`x_i\in N'`$ by the second hypothesis. The same matrix $`m`$ therefore witnesses $`[M':N']\mid z`$ for the family $`(\Phi_k)`$.

## Formalization

```lean
/-- `IndexDvd` pulls back along a linear map f: U → V: if it holds for (M, N, z), f(M') ⊆ M and
every x in M' with f(x) in N lies in N', then it holds for (M', N', z). -/
lemma IndexDvd.comap (h : IndexDvd M N z) (f : U →ₗ[O] V) : M' ≤ M.comap f → (∀ x ∈ M', f x ∈ N →
  x ∈ N') → IndexDvd M' N' z
```
