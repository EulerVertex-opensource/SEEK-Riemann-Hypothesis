---
type: definition
title: "Adelic coordinates of a vector at a chosen point"
status: draft
depends_on: [grh_to_adele_2, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.vecAtPoint"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "297-298"
  statement_hash: "1e3553e69bf5"
  proof_hash: "4a09e517fd4f"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Let $`I`$ be a finite index set and let $`s\colon I\to\mathbb Z^\times`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the finite adele ring formed using the ring of integers of $`E`$. Let $`\iota\colon E\to\mathbb A_E`$ be the [diagonal ring embedding](grh_to_adele_2.md) with infinite components $`\Phi_w`$ and finite component the canonical map $`E\to\mathbb A_{E,f}`$.

Let $`V`$ be a [space](grh_space_2.md) with a point, with data $`J\in\mathrm{Mat}_{I\times I}(E)`$ and $`x=x_V\in\mathrm{GL}_I(\mathbb A_E)`$ satisfying $`x^{\mathrm H}\iota(J)x=J_{s,\mathbb A}`$. Here $`\iota(J)`$ applies $`\iota`$ entrywise, $`x^{\mathrm H}`$ is the conjugate transpose, and the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ has diagonal entries $`s(i)`$ at every infinite place and is the identity matrix at the finite places.

We write $`y\mapsto x_V^{-1}y`$ for the map $`E^I\to\mathbb A_E^I`$ that first applies $`\iota`$ to each coordinate and then multiplies the resulting column vector by the underlying matrix of $`x^{-1}`$. Explicitly, for every $`y\in E^I`$ and $`i\in I`$,
```math
(x_V^{-1}y)_i=\sum_{j\in I}(x^{-1})_{ij}\,\iota(y_j).
```
The map sends zero to zero, preserves addition, and satisfies $`x_V^{-1}(ay)=\iota(a)\,x_V^{-1}y`$ for every $`a\in E`$ and $`y\in E^I`$. Thus it is semilinear with respect to $`\iota`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L297-L298)

```lean
/-- For a space (J, x), the adelic vector x⁻¹y attached to a rational vector y in E^n. -/
def vecAtPoint :=
  V.x⁻¹.1.mulVecLin ∘ₛₗ .mk (σ := toAdele) ⟨(toAdele ∘ ·), by simp⟩ (by simp [funext_iff])
```
