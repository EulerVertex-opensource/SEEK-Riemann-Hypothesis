---
type: lemma
title: "The Gram matrix of an adelically pointed space is Hermitian"
status: draft
source:
  kind: note
depends_on: [grh_is_hermitian_j]
uses_definitions: [grh_space_2, grh_to_adele_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.conjTranspose_J"
  module: "Lib.Adelic.Unitary.SpaceGram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceGram.lean"
  lines: "49-49"
  statement_hash: "bd26fc8a4fe3"
  proof_hash: "998cbb82e2db"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ with index set $`n`$ and signs $`s`$. Thus $`V`$ consists of a matrix $`J_V\in M_n(E)`$ and an invertible adelic matrix $`x`$ satisfying $`x^{\mathrm H}\iota(J_V)x=J_{s,\mathbb A}`$, where $`\iota`$ applies the [diagonal embedding](../definitions/grh_to_adele_2.md) into the adeles entrywise. The [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place. Then

```math
J_V^{\mathrm H}=J_V,
```

where $`\mathrm H`$ denotes conjugate transpose.

## Proof

The standard form $`J_{s,\mathbb A}`$ has entries $`0`$ and $`\pm1`$, so it is Hermitian. Applying $`\mathrm H`$ to $`x^{\mathrm H}\iota(J_V)x=J_{s,\mathbb A}`$ gives $`x^{\mathrm H}\iota(J_V)^{\mathrm H}x=x^{\mathrm H}\iota(J_V)x`$, hence $`\iota(J_V)^{\mathrm H}=\iota(J_V)`$ because $`x`$ is invertible. Since $`\iota`$ commutes with conjugation (CM conjugation corresponds to complex conjugation under every complex embedding) and is injective, $`J_V^{\mathrm H}=J_V`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceGram.lean#L49-L49)

```lean
lemma Space.conjTranspose_J : V.Jᴴ = V.J := V.isHermitian_J
```
