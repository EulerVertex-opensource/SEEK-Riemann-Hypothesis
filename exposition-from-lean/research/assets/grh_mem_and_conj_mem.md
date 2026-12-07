---
type: lemma
title: "Containment and conjugation invariance of the inertia set"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_pro_galois, grh_split_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SplitPlaces.mem_and_conj_mem"
  module: "Lib.ClassField.GreenbergWiles.SelmerBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GreenbergWiles/SelmerBasic.lean"
  lines: "155-157"
  statement_hash: "c7f77c9452d4"
  proof_hash: "50bf9b01fd99"
---

## Statement

Let $`\Omega=\overline{\mathbb Q}`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`K`$ be a number field with a chosen embedding into $`\Omega`$. Let $`G`$ be a group with a topology and an action on $`\Omega`$ by field automorphisms such that $`G`$ is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. Thus $`\Omega/K`$ is Galois, $`G`$ acts as its Galois group, and $`G`$ is a compact, totally disconnected topological group with open stabilizers of elements of $`\Omega`$. Let $`m,N\in\mathbb N`$ with $`m\ne 0`$, let $`I\subseteq G`$, let $`U`$ be an open normal subgroup of $`G`$, and let $`\iota`$ be an arbitrary index type. Given a [splitting datum](../definitions/grh_split_places.md) $`s\in\mathrm{Split}_\iota(m,N,I,U)`$, with places $`v_i\in\Sigma_f(K)`$ for $`i\in\iota`$, for every $`g\in G`$ one has

```math
g\in I\ \Longrightarrow\ \bigl(g\in U\ \text{and}\ \forall t\in G,\ t^{-1}gt\in I\bigr).
```

## Proof

By the definition of a splitting datum, $`g\in I`$ means that $`g\in I_B`$ for some valuation subring $`B`$ lying over a place $`w`$ with $`N\notin w`$ and $`w\notin\{v_i\}`$. The datum requires $`I_B\le U`$ for such $`B`$, so $`g\in U`$. Moreover $`t^{-1}gt`$ lies in the inertia group of $`t^{-1}\cdot B`$, which lies over the same $`w`$, so $`t^{-1}gt\in I`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GreenbergWiles/SelmerBasic.lean#L155-L157)

```lean
lemma SplitPlaces.mem_and_conj_mem g : g ∈ I → g ∈ U ∧ ∀ t, t⁻¹ * g * t ∈ I :=
  ext s.mem_inertia_iff ▸ fun ⟨w, a, b, _, c, d⟩ ↦
  ⟨s.inertiaGroup_le a c d, (⟨w, a, b, _, c.smul _, inv_inv · ▸ d.conj _⟩)⟩
```
