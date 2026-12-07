---
type: lemma
title: "The chosen numbering lists the complex roots of a separable characteristic polynomial"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_numbered_roots]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "roots_eq_map_numberedRoots"
  module: "Lib.LocalGL.TraceFormula.ChangingSigns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/TraceFormula/ChangingSigns.lean"
  lines: "50-53"
---

## Statement

Let $`E`$ be a field, let $`n`$ be a finite index set, let $`y \in \mathrm{GL}_n(E)`$ have separable characteristic polynomial $`P = \mathrm{charpoly}(y)`$, and let $`t : E \to \mathbb{C}`$ be a field embedding. Then the multiset of complex roots of $`t(P)`$ equals the image of $`n`$ under the [chosen root numbering](../definitions/grh_numbered_roots.md) $`\mathrm{numberedRoots}(t, P) : n \hookrightarrow \mathbb{C}`$:

```math
(t(P)).\mathrm{roots} = \mathrm{map}\bigl(\mathrm{numberedRoots}(t, P),\, n\bigr).
```

For $`f\colon n\to\mathbb C`$, $`\mathrm{map}(f,n)`$ is the multiset with one occurrence of $`f(i)`$ for each $`i\in n`$.

## Proof

Because $`P`$ is separable, $`t(P) \in \mathbb{C}[X]`$ is separable, so its multiset of roots has no duplicates and (since $`\mathbb{C}`$ is algebraically closed) has cardinality equal to $`\deg P = |n|`$. Hence there exists an injection $`n \hookrightarrow \mathbb{C}`$ whose image is the finset of roots of $`t(P)`$, and by the choice specification (`Classical.epsilon_spec`) of $`\mathrm{numberedRoots}(t, P)`$, this chosen injection lists the roots of $`t(P)`$ with multiplicity $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/TraceFormula/ChangingSigns.lean#L50-L53)

```lean
lemma roots_eq_map_numberedRoots (h : y.1.charpoly.Separable) t : (y.1.charpoly.map t).roots =
  (@univ n).1.map (numberedRoots
  t y.1.charpoly) := Classical.epsilon_spec ((Function.Embedding.exists_of_card_eq_finset (s :=
  ⟨_, nodup_roots h.map⟩) (by simp [card_roots_eq_natDegree])).imp fun _ ↦ val_inj.2 ∘ .symm)
```
