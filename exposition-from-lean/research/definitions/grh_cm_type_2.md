---
type: definition
title: "CM number field equipped with a choice of complex embedding for each infinite place"
status: draft
depends_on: [grh_place_embedding]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "CMType"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "29-29"
  statement_hash: "055e91f82e59"
  proof_hash: "055e91f82e59"
---

## Statement

A CM type structure on a field $`E`$ makes $`E`$ a number field that is a CM field and equips it with a section of the map from complex embeddings to infinite places.

**Definition.** Let $`E`$ be a field. A CM type structure on $`E`$ consists of the following data and conditions:

1. $`E`$ is a number field: $`\mathrm{char} E = 0`$ and $`[E:\mathbb{Q}]<\infty`$.
2. $`E`$ is a totally imaginary quadratic extension of its maximal totally real subfield $`E^{+}`$. This subfield consists of exactly those $`x\in E`$ for which $`\sigma(x)\in\mathbb{R}`$ for every embedding $`\sigma\colon E\to\mathbb{C}`$.
3. A [choice of a complex embedding for each infinite place](grh_place_embedding.md): a function

```math
\Phi : V_E^\infty \to \mathrm{Hom}_{\text{ring}}(E,\mathbb{C})
```

on the set $`V_E^\infty`$ of infinite places of $`E`$, such that for every infinite place $`w`$ of $`E`$,

```math
w_{\Phi(w)} = w,
```

where $`w_\sigma`$ denotes the infinite place induced by a ring homomorphism $`\sigma\colon E\to\mathbb C`$; i.e. $`\Phi(w)`$ is a complex embedding of $`E`$ inducing the place $`w`$.

**Scope and conventions.** $`\Phi`$ is part of the data, not a property. Since $`E`$ is totally complex, each infinite place has exactly two conjugate embeddings, and $`\Phi`$ picks one per place. This is a choice of a CM type in the usual sense. The definition does not assert that the chosen set is a CM type beyond that, and no further condition is imposed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L29-L29)

```lean
class CMType (E : Type*) [Field E] extends NumberField E, IsCMField E, PlaceEmbedding E
```
