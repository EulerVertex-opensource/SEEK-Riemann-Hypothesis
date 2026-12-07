---
type: definition
title: "Choice of a complex embedding for each infinite place"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PlaceEmbedding"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "16-20"
  statement_hash: "c81feffac1dd"
  proof_hash: "4246e2a731ff"
---

## Statement

Let $`E`$ be a field, and write $`V_E^\infty`$ for its set of infinite places. A choice of a complex embedding for each infinite place of $`E`$ consists of a function $`\Phi`$ assigning to each $`w\in V_E^\infty`$ a unital ring homomorphism $`\Phi(w)\colon E\to\mathbb C`$, and it is required that

```math
\forall w\in V_E^\infty,\qquad w_{\Phi(w)}=w.
```

Here $`w_\sigma`$ denotes the infinite place induced by a ring homomorphism $`\sigma\colon E\to\mathbb C`$. Each $`\Phi(w)`$ is an embedding because a unital ring homomorphism from a field to $`\mathbb C`$ is injective.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L16-L20)

```lean
/-- A choice, for each infinite place w of E, of a complex embedding Φ w of E that induces w. -/
class PlaceEmbedding (E : Type*) [Field E] where
  Φ : _ → E →+* ℂ
  mk_Φ w : InfinitePlace.mk (Φ w) = w
```
