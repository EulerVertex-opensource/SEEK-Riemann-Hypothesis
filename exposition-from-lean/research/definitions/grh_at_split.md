---
type: definition
title: "Homomorphism into the finite adelic unitary group at a split place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place, grh_gf, grh_loc_field]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "atSplit"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "152-154"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`w`$ be a split [finite place](../definitions/grh_fin_place.md) of $`E`$ ($`\bar{w} \neq w`$). The homomorphism $`\mathrm{atSplit}_w \colon \mathrm{GL}_n(E_w) \to`$ $`G_f(E, n)`$ [↗](../definitions/grh_gf.md) from the general linear group over the [local completion](../definitions/grh_loc_field.md) $`E_w`$ sends $`g \in \mathrm{GL}_n(E_w)`$ to the finite adelic unitary element with component $`g`$ at $`w`$, $`(\overline{g^{-1}})^T`$ at $`\bar{w}`$, and the identity matrix at every other finite place. Here $`\bar{w}`$ is the conjugate place, and the bar on the matrix applies entrywise the field isomorphism $`E_w \to E_{\bar{w}}`$ induced by complex conjugation on $`E`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L152-L154)

```lean
def atSplit : GL n (LocField w) →* Gf E n := by
  refine .mk' (fun g ↦ ⟨locGL w g * star (locGL w g⁻¹), Units.ext_iff.1 (?_ : star (_ : GL n _) *
    1 * _ = 1)⟩) fun _ _ ↦ Subtype.ext ?_ <;> exact GL_ext_evalAt (by by_cases · = w <;> aesop)
```
