---
type: definition
title: "Diagonal embedding of a number field E into 𝔸_E, using chosen complex embeddings at infinite places"
status: draft
depends_on: [grh_place_embedding, grh_a]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "toAdele"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "46-47"
  statement_hash: "147f0e0cdc1f"
  proof_hash: "7e78f1685c0c"
uses_definitions: []
---

## Statement

Let $`E`$ be a number field equipped with [a choice of complex embedding for each infinite place](grh_place_embedding.md): for each infinite place $`w`$ of $`E`$, a ring homomorphism $`\Phi_w\colon E\to\mathbb C`$ that induces $`w`$. Let $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ be [the adelic ring](grh_a.md) of $`E`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$ and $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$ relative to $`\mathcal O_E`$. We write $`\iota\colon E\to\mathbb A_E`$ for the ring homomorphism defined by $`\iota(x)=\bigl((\Phi_w(x))_{w\in V_E^\infty},\,x\bigr)`$. That is, the first component is the tuple of images of $`x`$ under the chosen embeddings $`\Phi_w`$, one for each infinite place $`w`$, and the second component is the image of $`x`$ under the canonical diagonal embedding of $`E`$ into the finite adeles. It is the product of the ring homomorphism $`E\to\mathbb C^{V_E^\infty}`$, $`x\mapsto(\Phi_w(x))_w`$, with the structure map $`E\to\mathbb A_{E,f}`$, so it is a ring homomorphism. Its two components are therefore given by $`x\mapsto(\Phi_w(x))_w`$ and by the structure map $`E\to\mathbb A_{E,f}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L46-L47)

```lean
/-- The diagonal embedding of E in its adeles, given at the infinite places by the chosen embeddings
Φ w. -/
@[simps! apply_fst apply_snd] def toAdele [PlaceEmbedding E] : E →+* 𝔸 E :=
  .prod (.pi Φ) (algebraMap ..)
```
