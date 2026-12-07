---
type: definition
title: "Base lattice of a Hermitian space with an adelic point"
status: draft
depends_on: [grh_vec_at_point, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.baseLattice"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "302-303"
  statement_hash: "8aa26c9ec88b"
  proof_hash: "6e5fbe8103eb"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w\colon E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Let $`I`$ be a finite index set, and let $`s\colon I\to\mathbb Z^\times`$. Write $`\mathbb A_{E,f}`$ for the finite adele ring and $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$. Let $`\iota\colon E\to\mathbb A_E`$ be the diagonal embedding with infinite components $`\Phi_w`$ and the canonical finite component.

Take $`V=(J,x)`$ with $`J\in\mathrm{Mat}_{I\times I}(E)`$ and $`x\in\mathrm{GL}_I(\mathbb A_E)`$, satisfying $`x^*\iota(J)x=J_{s,\mathbb A}`$. Here $`\iota(J)`$ is taken entrywise, $`x^*`$ denotes conjugate transpose, and the [standard adelic sign form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ has component $`\mathrm{diag}(s)`$ at each infinite place and the identity matrix in the finite component.

For each finite place $`v`$, let $`E_v`$ be the completion, $`\mathcal O_v`$ its valuation ring, and $`a\mapsto a_v`$ the component map $`\mathbb A_{E,f}\to E_v`$. Put
```math
\widehat{\mathcal O}_E=\{a\in\mathbb A_{E,f}:a_v\in\mathcal O_v\text{ for every finite place }v\}.
```
For $`y\in E^I`$, its [adelic coordinates at the point](grh_vec_at_point.md) $`x`$ are $`x^{-1}y=x^{-1}\iota(y)`$, using entrywise embedding and matrix multiplication on a column vector. We write $`L_V`$ for the base lattice, the additive subgroup of $`E^I`$ with carrier
```math
L_V=\{y\in E^I:\text{for every }i\in I,\ ((x^{-1}\iota(y))_i)_f\in\widehat{\mathcal O}_E\},
```
where the subscript $`f`$ projects an adele to its finite component. Equivalently, under the diagonal embedding into $`\mathbb A_{E,f}^I`$, this is $`E^I\cap x_f\widehat{\mathcal O}_E^{\,I}`$, where $`x_f`$ is the finite component of $`x`$. The subgroup uses the zero vector, pointwise addition, and pointwise negation of $`E^I`$. These operations preserve membership because the map $`y\mapsto (x^{-1}\iota(y))_f`$ is additive and $`\widehat{\mathcal O}_E`$ is a subring.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L302-L303)

```lean
/-- For a space V = (J, x), the lattice E^n ∩ x_f Ô^n of rational vectors y with x⁻¹y integral
at all finite places, as an additive subgroup. -/
def baseLattice :
  AddSubgroup (n → E) := by use! {y | ∀ i, (V.vecAtPoint y i).2 ∈ Ô E} <;> simp_all [add_mem]
```
