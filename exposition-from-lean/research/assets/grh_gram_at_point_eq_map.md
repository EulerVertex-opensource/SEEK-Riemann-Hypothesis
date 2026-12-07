---
type: lemma
title: "Adelic Gram matrix in standard coordinates"
status: draft
source:
  kind: note
depends_on: [grh_map_j]
uses_definitions: [grh_to_adele_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.gram_at_point_eq_map"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "48-52"
  statement_hash: "907e0dafc0de"
  proof_hash: "acead5a3caa7"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place $`w`$, of a complex embedding inducing $`w`$. Write $`\mathbb A_E`$ for its adele ring and $`M_{\mathbb A}`$ for the entrywise image of a matrix $`M`$ under the [diagonal embedding](../definitions/grh_to_adele_2.md) $`\iota\colon E\to\mathbb A_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$, and let $`V`$ be a Hermitian space with a chosen adelic point for $`(E,n,s)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ indexed by $`n\times n`$, an invertible adelic matrix $`x`$ indexed by $`n\times n`$, and the identity $`x^{\mathrm H}J_{\mathbb A}x=J_{s,\mathbb A}`$, where the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Here $`{}^{\mathrm H}`$ denotes conjugate transpose for the respective involutions on $`E`$ and $`\mathbb A_E`$.

For arbitrary index sets $`a,b`$ and matrices $`A\in E^{n\times a}`$ and $`B\in E^{n\times b}`$, the following equality holds in $`\mathbb A_E^{a\times b}`$:

```math
(x^{-1}A_{\mathbb A})^{\mathrm H}J_{s,\mathbb A}(x^{-1}B_{\mathbb A})=(A^{\mathrm H}JB)_{\mathbb A}.
```

## Proof

The relation $`x^{\mathrm H}J_{\mathbb A}x=J_{s,\mathbb A}`$ gives $`J_{\mathbb A}=(x^{-1})^{\mathrm H}J_{s,\mathbb A}x^{-1}`$. Since $`\iota`$ is a ring homomorphism commuting with conjugation, $`(A^{\mathrm H}JB)_{\mathbb A}=(A_{\mathbb A})^{\mathrm H}J_{\mathbb A}B_{\mathbb A}`$, and substituting gives the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L48-L52)

```lean
lemma Space.gram_at_point_eq_map {a b} (A : Matrix n a E) (B : Matrix n b E) :
  (V.x⁻¹.1 * A.map toAdele)ᴴ *
  stdForm E s * (V.x⁻¹.1 * B.map toAdele) = (Aᴴ * V.J * B).map toAdele := by simp [map_J]
```
