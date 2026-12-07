---
type: lemma
title: "Adelic image of the Gram matrix in terms of the standard form"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_to_adele_2, grh_std_form_2, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.map_J"
  module: "Lib.Adelic.Unitary.SpaceGram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceGram.lean"
  lines: "33-34"
  statement_hash: "7681794e31be"
  proof_hash: "a10ce6375aee"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type (a complex embedding $`\Phi_w`$ inducing each infinite place $`w`$). Let $`n`$ be a finite index set, $`s\colon n\to\mathbb Z^\times`$, and $`V`$ a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ with index set $`n`$ and signs $`s`$, so $`V`$ consists of $`J\in M_n(E)`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$ with $`x^{\mathrm H}\,\iota(J)\,x=J_{s,\mathbb A}`$, where $`\iota`$ is the [diagonal embedding](../definitions/grh_to_adele_2.md) applied entrywise and $`J_{s,\mathbb A}`$ is the [standard form](../definitions/grh_std_form_2.md). Here $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ is a commutative ring with involution: complex conjugation at the infinite places, and at the finite places the map $`c_{\mathbb A_f}`$ on finite adeles induced by complex conjugation $`c`$. Claim: as matrices over $`\mathbb A_E`$,

```math
\iota(J)=(x^{-1})^{\mathrm H}\,J_{s,\mathbb A}\,x^{-1},
```

where $`x^{-1}`$ is the underlying matrix of the inverse in $`\mathrm{GL}_n(\mathbb A_E)`$ and $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places.

## Proof

Multiply the Gram identity $`x^{\mathrm H}\iota(J)x=J_{s,\mathbb A}`$ on the left by $`(x^{-1})^{\mathrm H}=(x^{\mathrm H})^{-1}`$ and on the right by $`x^{-1}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceGram.lean#L33-L34)

```lean
lemma Space.map_J : V.J.map toAdele = V.x⁻¹.1ᴴ * stdForm E s * V.x⁻¹ :=
  (gram_inv_of_gram_eq V.gram_point).symm
```
