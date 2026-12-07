---
type: definition
title: "Dual adelic frame of a hermitian space with a point"
status: draft
depends_on: [grh_a, grh_std_form_2, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.dualFrame"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "193-196"
  statement_hash: "190a4883404d"
  proof_hash: "3467eb046c83"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with chosen CM type, so that the [adele ring](grh_a.md) is $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, the product over the infinite places of $`E`$, with $`E`$ embedded via the chosen embeddings $`\Phi_w`$ and the diagonal map. Let $`n`$ be a finite index set and $`s:n\to\{\pm1\}`$ a sign function. Let $`\varepsilon=J_{s,\mathbb A}`$ be the [standard adelic sign form](grh_std_form_2.md), the diagonal $`n\times n`$ matrix over $`\mathbb A_E`$ whose $`i`$th entry is the adele with component $`s_i`$ at every infinite place and $`1`$ at the finite places. Let $`S`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$, that is, a matrix $`J`$ over $`E`$ together with a frame $`x=x_S\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`x^*Jx=\varepsilon`$, where $`^*`$ is the conjugate transpose on matrices over $`\mathbb A_E`$.

We write $`x_S^\vee`$ for the dual frame of $`S`$: the element of $`\mathrm{GL}_n(\mathbb A_E)`$ with underlying matrix $`(x^{-1})^*\varepsilon`$ and inverse matrix $`\varepsilon x^*`$. Here $`(x^{-1})^*`$ is the conjugate transpose of the underlying matrix of the inverse $`x^{-1}`$. The conjugate transpose uses the entrywise involution on $`\mathbb A_E`$. At each infinite place this is complex conjugation. On $`\mathbb A_{E,f}`$ it is the involution $`c_{\mathbb A_f}`$ induced on finite adeles by the CM complex conjugation $`c\colon z\mapsto\bar z`$ of $`E`$. The two matrices are mutually inverse because $`\varepsilon^2=1`$ (each entry is $`(\pm1)^2=1`$ at infinite places and $`1`$ at finite places), and $`(x^{-1})^*x^*=(xx^{-1})^*=1`$. The definition depends only on $`x`$ and $`s`$; $`J`$ and the Gram condition enter only through the hypothesis that $`S`$ is such a space.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSplitting.lean#L193-L196)

```lean
/-- For a space T with adelic frame x, the invertible adelic matrix (x⁻¹)* ε, with inverse ε x*,
where ε is the standard form of its signs. -/
noncomputable def Space.dualFrame : GL n (𝔸 E) := by
  use S.x⁻¹.1ᴴ * stdForm E s, stdForm E s * S.xᴴ <;> simp [conjTranspose_nonsing_inv]
```
