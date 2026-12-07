---
type: lemma
title: "Factorization through a chosen double coset representative"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_double_cosets]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "exists_eq_map_mul_rep_mul"
  module: "Lib.General.LinearAlgebra.PartialDerivComm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/PartialDerivComm.lean"
  lines: "123-124"
---

## Statement

Let $`\Delta`$ and $`G`$ be groups, let $`e : \Delta \to G`$ be a group homomorphism, let $`K \le G`$ be a subgroup, and let $`r`$ be a section from the [double coset space](../definitions/grh_double_cosets.md) $`e(\Delta) \backslash G / K`$ to $`G`$, choosing a representative $`r(c)`$ in each double coset $`c \in e(\Delta) \backslash G / K`$ (so that $`e(\Delta)\, r(c)\, K = c`$ for all $`c`$). Then for every $`g \in G`$, there exist a double coset $`c`$, an element $`\gamma \in \Delta`$, and an element $`k \in K`$ such that

```math
g = e(\gamma)\, r(c)\, k.
```

## Proof

Let $`c`$ be the double coset $`e(\Delta)\, g\, K`$. By hypothesis, $`r(c)`$ represents $`c`$, so $`e(\Delta)\, r(c)\, K = e(\Delta)\, g\, K`$. By the characterization of equality of double cosets (`DoubleCoset.eq`), there exist $`h \in e(\Delta)`$ (hence $`h = e(\gamma)`$ for some $`\gamma \in \Delta`$) and $`k \in K`$ such that $`g = e(\gamma)\, r(c)\, k`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/PartialDerivComm.lean#L123-L124)

```lean
lemma exists_eq_map_mul_rep_mul (e : Δ →* G) K {r : _ → G} (hr : ∀ c, DoubleCoset.mk e.range K
  (r c) = c) g : ∃ c γ, ∃ k : K, g = e γ * r c * k := ⟨_, by simpa using (eq ..).1 (hr _)⟩
```
