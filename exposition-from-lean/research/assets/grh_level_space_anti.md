---
type: lemma
title: "Fixed-vector submodules reverse subgroup inclusion"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "levelSpace_anti"
  module: "Lib.Adelic.Hecke.HeckeBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Hecke/HeckeBasic.lean"
  lines: "34-34"
---

## Statement

Let $`A`$ be a commutative semiring, $`W`$ an additive commutative monoid with an $`A`$-module structure, and $`\pi`$ an $`A`$-linear representation of a group $`G`$ on $`W`$. Let $`K \le K'`$ be subgroups of $`G`$. For $`H = K`$ or $`K'`$, the level space $`\mathrm{levelSpace}(\pi, H)`$ uses the default character $`1`$ and is the submodule of vectors fixed by every element of $`H`$. Then $`\mathrm{levelSpace}(\pi, K') \le \mathrm{levelSpace}(\pi, K)`$.

## Proof

If a vector $`v \in W`$ is fixed by every $`k \in K'`$, then since $`K \le K'`$, $`v`$ is in particular fixed by every $`k \in K`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Hecke/HeckeBasic.lean#L34-L34)

```lean
lemma levelSpace_anti : K ≤ K' → levelSpace π K' ≤ levelSpace π K := by aesop_cat
```
