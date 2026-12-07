---
type: definition
title: "Chosen bijection for iterated disjoint unions"
status: draft
depends_on: [grh_block_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "BlockIndex.equivSum"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "239-241"
  statement_hash: "4e80dbf39af4"
  proof_hash: "80a7271a2c4d"
---

## Statement

Let $`S`$, $`T`$, and $`\alpha`$ be sets, and let $`\nu\colon S\simeq\alpha`$ be a bijection. Define $`B_0=S`$ and $`B_{j+1}=B_j\sqcup T`$, so that $`B_j`$ is the [iterated disjoint union](grh_block_index.md) $`S\sqcup T^{\sqcup j}`$. For each $`j\in\mathbb N`$, we write $`e_j`$ for the chosen bijection

```math
e_j\colon B_j\simeq \alpha\sqcup(\mathrm{Fin}(j)\times T),
```

where $`\mathrm{Fin}(j)=\{i\in\mathbb N:i< j\}`$ and $`\sqcup`$ denotes disjoint union. Each bijection consists of a forward map, an inverse map, and the two identities asserting that the maps are mutual inverses.

At $`j=0`$, $`e_0`$ is $`\nu`$ followed by the inverse of the canonical bijection $`\alpha\sqcup\emptyset\simeq\alpha`$, which identifies $`\alpha\sqcup(\mathrm{Fin}(0)\times T)`$ with $`\alpha`$ because the second summand is empty. Thus the forward map sends $`s`$ to the left injection of $`\nu(s)`$, and the inverse sends the left injection of $`a\in\alpha`$ to $`\nu^{-1}(a)`$.

At $`j+1`$, $`e_{j+1}`$ is a bijection chosen, by the axiom of choice, from the following cardinal equality, since sets of equal cardinality are in bijection. The first step uses $`B_{j+1}=B_j\sqcup T`$ and the cardinal equality induced by $`e_j`$.

```math
|B_{j+1}|=|B_j|+|T|=|\alpha|+j|T|+|T|=|\alpha|+(j+1)|T|=\bigl|\alpha\sqcup(\mathrm{Fin}(j+1)\times T)\bigr|.
```

The choice supplies the entire bijection, including its inverse and the two inverse identities.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L239-L241)

```lean
/-- Given a bijection ν from S to α, a chosen bijection from `BlockIndex` S T j to the disjoint
union of α and {0, …, j − 1} × T; for j = 0 it is ν. -/
def _root_.BlockIndex.equivSum (ν : S ≃ α) : ∀ j, BlockIndex S T j ≃ α ⊕ Fin j × T
  | 0 => ν.trans (.symm (.sumEmpty ..))
  | j + 1 => (Cardinal.eq.1 (by simp! [(BlockIndex.equivSum ν j).cardinal_eq]; ring)).some
```
