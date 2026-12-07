---
type: lemma
title: "Cofinite avoidance of prescribed finite places, their conjugates, and primes above a nonzero natural number"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place, grh_cm_conj]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "eventually_notMem_star_notMem"
  module: "Lib.GaloisRep.Main.SplitPlaceCount"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/SplitPlaceCount.lean"
  lines: "16-18"
  statement_hash: "33561806d375"
  proof_hash: "d78a900ddd65"
---

## Statement

Let $`E`$ be a CM number field with ring of integers $`\mathcal O_E`$. Let $`\ell\in\mathbb N`$ satisfy $`\ell\ne 0`$, and let $`S`$ be a finite set of [finite places](../definitions/grh_fin_place.md) of $`E`$, viewed as nonzero prime ideals of $`\mathcal O_E`$. For a finite place $`w`$, write $`w^*=c^{-1}(w)`$, where $`c`$ is complex conjugation on $`\mathcal O_E`$. Then for all but finitely many finite places $`w`$ of $`E`$,

```math
w\notin S,\qquad w^*\notin S,\qquad \ell\cdot 1_{\mathcal O_E}\notin w.
```

## Proof

The involution on finite places defines $`w^*`$ by pulling back $`w`$ along complex conjugation and gives $`(w^*)^*=w`$. Thus if $`w^*\in S`$, then $`w=(w^*)^*`$ lies in $`\{v^*:v\in S\}`$. Conversely, if $`w=v^*`$ for some $`v\in S`$, then $`w^*=v\in S`$. Hence the places with $`w^*\in S`$ form the finite set $`\{v^*:v\in S\}`$, the image of $`S`$ under the involution.

Write $`\Sigma_f(E)`$ for the set of finite places of $`E`$. Since $`\ell\ne 0`$, the principal ideal $`(\ell\cdot 1_{\mathcal O_E})`$ is nonzero. A nonzero principal ideal of $`\mathcal O_E`$ has only finitely many prime ideal divisors, so $`T=\{w\in\Sigma_f(E):\ell\cdot 1_{\mathcal O_E}\in w\}`$ is finite. The set of places where at least one of the three conditions fails is exactly

```math
S\cup\{v^*:v\in S\}\cup T.
```

This is a finite union of finite sets, so its complement belongs to the cofinite filter on $`\Sigma_f(E)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/SplitPlaceCount.lean#L16-L18)

```lean
lemma eventually_notMem_star_notMem (ℓ : ℕ) [NeZero ℓ] (S : Finset (FinPlace E)) : ∀ᶠ w in cofinite,
  w ∉ S ∧ star w ∉ S ∧
  ↑ℓ ∉ w.1 := by simpa [↓eventually_and, finite_natCast_mem] using! S.finite_toSet.star
```
