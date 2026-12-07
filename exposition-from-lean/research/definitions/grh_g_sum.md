---
type: definition
title: "Block diagonal homomorphism of adelic unitary groups"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_g, grh_u_sum]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "G.sum"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "151-153"
---

## Statement

Let $`E`$ be a CM number field and let $`s \colon n \to \{\pm 1\}`$ and $`t \colon m \to \{\pm 1\}`$ be signatures on finite index sets $`n`$ and $`m`$. The block-diagonal homomorphism from $`G(E, s)`$ [↗](../definitions/grh_g.md) $`\times G(E, t)`$ to $`G(E, s \oplus t)`$ applies the [block-diagonal unitary homomorphism](../definitions/grh_u_sum.md) at each infinite place $`w`$ and on the finite adelic unitary factor. Here $`s \oplus t`$ is the sign function on $`n\sqcup m`$ that restricts to $`s`$ on the first summand and to $`t`$ on the second. Here $`s \oplus t`$ is the sign function on $`n\sqcup m`$ that restricts to $`s`$ on the first summand and to $`t`$ on the second.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L151-L153)

```lean
def G.sum : G E s × G E t →* G E (s ⊕ᵥ t) :=
  .prod (.mk' (fun g w ↦ U.sum (signMatrix_sum ..) (g.1.1 w, g.2.1 w))
  (by simp [← map_mul, -signMatrix])) ((U.sum (by simp)).comp (.prodMap (.snd ..) (.snd ..)))
```
