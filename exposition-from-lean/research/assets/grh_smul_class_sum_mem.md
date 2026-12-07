---
type: lemma
title: "Clearing denominators in a class sum"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_class_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "smul_classSum_mem"
  module: "Lib.GLn.Dual.ClassSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Dual/ClassSum.lean"
  lines: "108-110"
  statement_hash: "cc1833145df7"
  proof_hash: "d950e98c97b7"
---

## Statement

Let $`G`$ be a group equipped with a topology and let $`\Gamma,K\le G`$. Assume that $`K`$ is open and compact, that the double-coset set $`C=\Gamma\backslash G/K`$ is finite, and that $`\Gamma\cap gKg^{-1}`$ is finite for every $`g\in G`$. Let $`W`$ be a $`\mathbb Q`$-vector space and let $`p`$ be an additive submonoid of $`W`$.

For each $`c\in C`$, let $`g_c`$ be a fixed representative of $`c`$. Define $`d(g)=|\Gamma\cap gKg^{-1}|`$ and let
```math
\Sigma_{\Gamma\backslash G/K}(f)=\sum_{c\in C}\bigl(d(g_c)\bigr)^{-1} f(g_c)
```
be the [stabilizer-weighted sum over double cosets](../definitions/grh_class_sum.md), where the inverses are taken in $`\mathbb Q`$ and act by scalar multiplication on $`W`$. Let $`M\in\mathbb N`$ satisfy $`d(g)\mid M`$ for every $`g\in G`$. Then for every function $`f:G\to W`$ such that $`f(g)\in p`$ for every $`g\in G`$, one has $`M\cdot\Sigma_{\Gamma\backslash G/K}(f)\in p`$, where $`M\cdot w`$ denotes $`M`$-fold addition in $`W`$.

## Proof

Each $`d(g_c)`$ is a positive integer dividing $`M`$, so $`M\cdot d(g_c)^{-1}f(g_c)=(M/d(g_c))\cdot f(g_c)`$ is a natural-number multiple of an element of $`p`$. Hence $`M\cdot\Sigma_{\Gamma\backslash G/K}(f)`$ is a finite sum of elements of $`p`$ and lies in $`p`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Dual/ClassSum.lean#L108-L110)

```lean
lemma smul_classSum_mem {S} [SetLike S W] [AddSubmonoidClass S W] (p : S) {M} (hM : ∀ g, Nat.card
    (classAut Γ K g) ∣ M) {f} (hf : ∀ g, f g ∈ p) : M • classSum Γ K f ∈ p := by simp_all [
  ← smul_assoc, ← division_def, ← Nat.cast_div_charZero, Nat.cast_smul_eq_nsmul, sum_mem, nsmul_mem]
```
