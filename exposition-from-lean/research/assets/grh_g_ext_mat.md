---
type: lemma
title: "An adelic unitary group element is determined by its matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_g, grh_g_mat]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "G.ext_mat"
  module: "Lib.Adelic.Reduction.MinkowskiSecond"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/MinkowskiSecond.lean"
  lines: "101-101"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, let $`s \colon n \to \{\pm 1\}`$ be a signature, and let $`g, g' \in`$ $`G(E, s)`$ [↗](../definitions/grh_g.md). If their [adelic matrices](../definitions/grh_g_mat.md) agree ($`g.\mathrm{mat} = g'.\mathrm{mat}`$), then $`g = g'`$.

## Proof

Write $`g = (g_\infty, g_f)`$ and $`g' = (g'_\infty, g'_f)`$ in $`G(E, s) = \bigl(\prod_{v \mid \infty} U(\mathrm{diag}(s))\bigr) \times G_f(E, n)`$. Projecting the equal adelic matrices $`g.\mathrm{mat} = g'.\mathrm{mat} \in M_n(\mathbb{A}_E)`$ entrywise to each infinite place $`v`$ and to the finite-adele factor $`\mathbb{A}_{E,f}`$ gives equality of the underlying matrices of $`g_\infty(v)`$ and $`g'_\infty(v)`$ for every infinite place $`v`$, as well as equality of the underlying matrices of $`g_f`$ and $`g'_f`$. Because an invertible matrix over a ring has a unique inverse, equality of underlying matrices identifies the elements of $`\mathrm{GL}_n`$, and hence of the unitary subgroup, in every factor. Therefore $`g_\infty = g'_\infty`$ and $`g_f = g'_f`$, so $`g = g'`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MinkowskiSecond.lean#L101-L101)

```lean
lemma G.ext_mat {g g' : G E s} : g.mat = g'.mat → g = g' := (isClosedEmbedding_mat.1.2 ·)
```
