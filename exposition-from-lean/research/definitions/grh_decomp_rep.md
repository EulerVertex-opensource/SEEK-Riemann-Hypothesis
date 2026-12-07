---
type: definition
title: "Column-vector representation of the decomposition group"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_closure_place, grh_the_prime]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "decompRep"
  module: "Lib.GaloisRep.Main.LocalEmbedding"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/LocalEmbedding.lean"
  lines: "26-26"
---

## Statement

Let $`\ell`$ be a [prime](../definitions/grh_the_prime.md), $`E`$ a field equipped with an embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb{Q}`$, $`m`$ a finite index type, and $`A`$ a [valuation subring](../definitions/grh_closure_place.md) of $`\Omega`$. Let $`r \colon \mathrm{Gal}(\Omega/E) \to \mathrm{GL}_m(\overline{\mathbb{Q}}_\ell)`$ be a group homomorphism, with no continuity hypothesis.

The decomposition group of $`A`$ is
```math
D_A = \{g \in \mathrm{Gal}(\Omega/E) \mid g(A) = A\}.
```

The *decomposition-group representation* $`\mathrm{decompRep}(r,A)`$ is the linear representation of $`D_A`$ on the column-vector space $`(\overline{\mathbb{Q}}_\ell)^m`$ induced by restricting $`r`$ to $`D_A`$. Thus each $`g \in D_A`$ acts by left multiplication, sending $`v`$ to $`r(g)v`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/LocalEmbedding.lean#L26-L26)

```lean
noncomputable abbrev decompRep := matrixRep (r.comp (decompGroup _ A).subtype)
```
