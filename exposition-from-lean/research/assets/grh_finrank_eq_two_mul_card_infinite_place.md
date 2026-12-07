---
type: lemma
title: "Degree of a totally complex number field"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "finrank_eq_two_mul_card_infinitePlace"
  module: "Lib.General.Analysis.ZpowSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Analysis/ZpowSum.lean"
  lines: "35-36"
  statement_hash: "24c8e7fbd6e0"
  proof_hash: "32939042345a"
---

## Statement

For every totally complex number field $`K`$, let $`\#\mathrm{Inf}(K)`$ be the [cardinality of its set of infinite places](../definitions/grh_num_inf_places.md). Then
```math
[K:\mathbb{Q}]=2\#\mathrm{Inf}(K).
```
Here an infinite place is an absolute value on $`K`$ induced by an embedding $`K\hookrightarrow\mathbb{C}`$; conjugate embeddings induce the same place.

## Proof

Write $`n=[K:\mathbb{Q}]`$. Since every finite extension of $`\mathbb{Q}`$ is separable, there are exactly $`n`$ embeddings $`K\hookrightarrow\mathbb{C}`$. Complex conjugation acts on these embeddings. An embedding is fixed by conjugation precisely when its image lies in $`\mathbb{R}`$. Since $`K`$ is totally complex, there are no such fixed points, so every conjugation orbit has two elements.

These orbits correspond exactly to infinite places. To verify the only nontrivial direction, suppose embeddings $`\sigma,\tau`$ induce the same absolute value. For every $`x\in K`$, equality of $`|\sigma(x)|`$ and $`|\tau(x)|`$, and of $`|\sigma(x)+1|`$ and $`|\tau(x)+1|`$, implies $`\mathrm{Re}\sigma(x)=\mathrm{Re}\tau(x)`$, by expanding the squared absolute values. Choose a primitive element $`a`$ with $`K=\mathbb{Q}(a)`$. The complex numbers $`\sigma(a)`$ and $`\tau(a)`$ thus have the same real part and modulus, so they are equal or complex conjugates. Since the embeddings are determined by their value at $`a`$, this gives $`\tau=\sigma`$ or $`\tau=\overline{\sigma}`$. Conversely, conjugate embeddings plainly induce the same absolute value.

Consequently each infinite place accounts for exactly two embeddings, giving $`n=2\#\mathrm{Inf}(K)`$. The same count follows from the formula equating the sum of the infinite-place multiplicities to $`[K:\mathbb{Q}]`$, since every place of a totally complex number field has multiplicity two.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Analysis/ZpowSum.lean#L35-L36)

```lean
lemma finrank_eq_two_mul_card_infinitePlace :
  finrank ℚ K = 2 * numInfPlaces K := by simp +arith [← InfinitePlace.sum_mult_eq]
```
