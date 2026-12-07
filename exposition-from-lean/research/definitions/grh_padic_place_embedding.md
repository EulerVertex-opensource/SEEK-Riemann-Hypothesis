---
type: definition
title: "$\\ell$-adic embedding inducing a place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_over_gp, grh_induces_place, grh_decomp_group]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "PadicPlaceEmbedding"
  module: "Lib.GaloisRep.Main.LocalEmbedding"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/LocalEmbedding.lean"
  lines: "19-20"
---

## Statement

Let $`E`$ be a field with an algebra structure on the algebraic closure $`\Omega`$ of $`\mathbb{Q}`$, let $`A`$ be a valuation subring of $`\Omega`$, and let $`\ell`$ be a prime. An *$`\ell`$-adic place embedding* for $`(E,A,\ell)`$ extends the structure of a [group over the absolute Galois group](../definitions/grh_over_gp.md) of $`\mathbb{Q}_\ell`$ (giving a homomorphism $`\mathrm{toGp} : D_A \to \mathrm{Gal}(\overline{\mathbb{Q}}_\ell/\mathbb{Q}_\ell)`$ from the [decomposition group](../definitions/grh_decomp_group.md) $`D_A`$ of $`A`$ in $`\mathrm{Gal}(\Omega/E)`$) with a ring homomorphism $`e : \Omega \to \overline{\mathbb{Q}}_\ell`$ such that $`(e, \mathrm{toGp})`$ [induces the place](../definitions/grh_induces_place.md) $`A`$ over $`E`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/LocalEmbedding.lean#L19-L20)

```lean
class PadicPlaceEmbedding (A : ClosurePlace) (ℓ : outParam ℕ) [ThePrime ℓ] extends OverGp
  (decompGroup Gal(Ω/E) A) ℓ where (e) inducesPlace : InducesPlace E A e toGp
```
