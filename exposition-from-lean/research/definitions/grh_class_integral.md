---
type: definition
title: "Class integral normalized at the subgroup $K$"
status: draft
depends_on: [grh_class_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "classIntegral"
  module: "Lib.Adelic.Hecke.ClassMean"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Hecke/ClassMean.lean"
  lines: "32-32"
  statement_hash: "a0748518062a"
  proof_hash: "bd0183c2194b"
---

## Statement

Let $`G`$ be a group, let $`\Gamma,K\le G`$, let $`W`$ be a $`\mathbb Q`$-module, and let $`f\colon G\to W`$ be any function. Define its right stabilizer and the subgroup $`H`$ by

```math
\mathrm{Stab}_R(f)=\{k\in G\mid \forall g\in G,\ f(gk)=f(g)\},
\qquad H=\mathrm{Stab}_R(f)\cap K.
```

For each double coset $`c\in\Gamma\backslash G/H`$, let $`g_c\in G`$ be a fixed representative of $`c`$. We write $`\int_{\Gamma\backslash G}f\,dg_K`$ for the class integral, the element of $`W`$ defined by

```math
\int_{\Gamma\backslash G}f\,dg_K
= [K:H]^{-1}\cdot
\left(\sum_{c\in\Gamma\backslash G/H}^{\mathrm{fin}}
\bigl(\#(\Gamma\cap g_c H g_c^{-1})\bigr)^{-1}\cdot f(g_c)\right).
```

Here the index $`[K:H]`$ is a natural number, taken to be zero if $`H`$ has infinite index in $`K`$. The cardinality $`\#(\Gamma\cap g_c H g_c^{-1})`$ is likewise a natural number, taken to be zero for an infinite stabilizer. Both natural numbers are cast to $`\mathbb Q`$ before inversion, with $`0^{-1}=0`$, and each dot denotes scalar multiplication on $`W`$. The finite-support sum $`\sum^{\mathrm{fin}}`$ is the sum over the finitely many nonzero summands when their support is finite, and is zero when their support is infinite.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Hecke/ClassMean.lean#L32-L32)

```lean
/-- The integral of f over Γ\G with vol K = 1: the class sum at the level K' of elements of K
fixing f, divided by [K : K']. -/
def classIntegral := ((rightStab f).relIndex K : ℚ)⁻¹ • classSum Γ (rightStab f ⊓ K) f
```
