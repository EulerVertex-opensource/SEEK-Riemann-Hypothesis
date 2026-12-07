---
type: lemma
title: "Membership in the finite set of places dividing π"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_pi_places, grh_data_pi]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.mem_piPlaces"
  module: "New.Columns.ColumnDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ColumnDefs.lean"
  lines: "28-28"
  statement_hash: "e23776b221fe"
  proof_hash: "e0ffdefc3e4b"
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data for $`P`$, and let $`w`$ be a finite place of the CM field $`E`$ of $`D`$. Write $`\mathfrak p_w`$ for the nonzero prime ideal of $`\mathcal O_E`$ corresponding to $`w`$, and write $`\pi\in\mathcal O_E`$ for the [chosen element](../definitions/grh_data_pi.md). Then, for the set $`\mathcal P_\pi`$ of [finite places dividing](../definitions/grh_pi_places.md) $`\pi`$,

```math
w\in \mathcal P_\pi\quad\Longleftrightarrow\quad \pi\in\mathfrak p_w.
```

## Proof

The element $`\pi`$ is nonzero. Thus the principal ideal $`(\pi)`$ is nonzero, and since a nonzero ideal of a Dedekind domain has only finitely many prime factors, the set of height-one primes whose ideals contain $`(\pi)`$ is finite. By definition, $`\mathcal P_\pi`$ is the finite set with the same elements as this set. Consequently, $`w\in \mathcal P_\pi`$ if and only if $`(\pi)\subseteq\mathfrak p_w`$.

If $`(\pi)\subseteq\mathfrak p_w`$, then $`\pi\in\mathfrak p_w`$ because $`\pi=1\cdot\pi`$ belongs to $`(\pi)`$. Conversely, if $`\pi\in\mathfrak p_w`$, then every multiple of $`\pi`$ by an element of $`\mathcal O_E`$ lies in $`\mathfrak p_w`$ by the ideal property, so $`(\pi)\subseteq\mathfrak p_w`$. This proves the equivalence.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ColumnDefs.lean#L28-L28)

```lean
lemma mem_piPlaces : w ∈ D.piPlaces ↔ D.π ∈ w.1 := by simp [piPlaces]
```
