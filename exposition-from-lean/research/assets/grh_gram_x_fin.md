---
type: lemma
title: "The finite adelic Gram matrix is the identity"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_std_form_2, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.gram_xFin"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "141-142"
  statement_hash: "50a2ce84f589"
  proof_hash: "0fb6536c65d0"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\iota`$ be a finite index set, let $`\varepsilon\colon\iota\to\mathbb Z^\times`$, and let $`V=(J,x)`$ be a [pointed Hermitian space](../definitions/grh_space_2.md) over $`E`$ with index set $`\iota`$ and signs $`\varepsilon`$. Let $`x_{V,f}\in\mathrm{GL}_{\iota}(\mathbb A_{E,f})`$ be the finite projection of $`x`$, and let $`J_f`$ be the entrywise image of $`J`$ under the canonical algebra map $`E\to\mathbb A_{E,f}`$. Then, as an equality of $`\iota\times\iota`$ matrices over $`\mathbb A_{E,f}`$,

```math
x_{V,f}^{\mathrm H}J_f x_{V,f}=I_\iota.
```

Here $`{}^{\mathrm H}`$ denotes transpose followed by the finite adelic involution induced by CM conjugation.

## Proof

Apply the projection $`\mathbb A_E\to\mathbb A_{E,f}`$, a ring homomorphism commuting with the involution, entrywise to the Gram condition $`x^{\mathrm H}J_{\mathbb A}x=J_{\varepsilon,\mathbb A}`$ of $`V`$, where $`J_{\mathbb A}`$ is the diagonal adelic image of $`J`$ and $`J_{\varepsilon,\mathbb A}`$ is the [standard form](../definitions/grh_std_form_2.md). It sends $`x`$ to $`x_{V,f}`$, $`J_{\mathbb A}`$ to $`J_f`$, and $`J_{\varepsilon,\mathbb A}`$ to $`I_\iota`$, since the standard form has finite component the identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L141-L142)

```lean
/-- For a hermitian space (J, x), the finite part x_f of x satisfies x_fᴴ J x_f = 1 over the
finite adeles. -/
lemma Space.gram_xFin : V.xFin.1ᴴ * V.J.map (↑) * V.xFin.1 = 1 := by
  simpa [stdForm, -RingHom.coe_snd] using! congr(map $V.gram_point (RingHom.snd ..))
```
