---
type: definition
title: "Change to rational coordinates for the adelic unitary group"
status: draft
depends_on: [grh_to_unitary, grh_std_form_2, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.toRatCoords"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "278-278"
  statement_hash: "b929271cbf91"
  proof_hash: "ef63b24a2d6c"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Let $`I`$ be a finite index set and $`s:I\to\mathbb Z^\times=\{\pm1\}`$ a sign function. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for the adele ring. The diagonal embedding $`\iota:E\to\mathbb A_E`$ uses $`\Phi_w`$ at each infinite place and the canonical map to the finite adeles. Write $`J_{\mathbb A}`$ for the matrix obtained from $`J`$ by applying $`\iota`$ entrywise. For a matrix $`H`$ over a ring $`R`$ with involution, set $`U(H)(R)=\{a\in\mathrm{GL}_I(R):a^*Ha=H\}`$, where $`*`$ is conjugate transpose. The adelic involution is complex conjugation on the infinite factors and the involution induced by CM conjugation on the finite adeles.

Let $`D=\mathrm{diag}(s)`$ over $`\mathbb C`$, and let $`J_{s,\mathbb A}`$ be the [standard form](grh_std_form_2.md), the adelic matrix with component $`D`$ at every infinite place and identity component at the finite adeles. Let $`V=(J,x)`$ be a [space](grh_space_2.md) with $`J\in M_I(E)`$, $`x=x_V\in\mathrm{GL}_I(\mathbb A_E)`$, and the defining relation $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$. Set

```math
G(E,s)=\left(\prod_{w\mid\infty}U(D)(\mathbb C)\right)\times U(1)(\mathbb A_{E,f}).
```

We write $`g\mapsto x_Vgx_V^{-1}`$ for the change to rational coordinates attached to $`V`$, the multiplicative group isomorphism

```math
G(E,s)\xrightarrow{\sim}U(J_{\mathbb A})(\mathbb A_E),\qquad g\longmapsto x_V\,\widetilde g\,x_V^{-1}.
```

For $`g=((g_w)_{w\mid\infty},g_f)`$, the matrix $`\widetilde g\in U(J_{s,\mathbb A})(\mathbb A_E)`$ is assembled entrywise from the matrices $`g_w`$ and $`g_f`$. This assembly is the [identification](grh_to_unitary.md) $`G\xrightarrow{\sim}U(J_{s,\mathbb A})`$, and the passage from $`U(J_{s,\mathbb A})(\mathbb A_E)`$ to $`U(J_{\mathbb A})(\mathbb A_E)`$ is the conjugation isomorphism by $`x`$, using $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$. The inverse sends $`h\in U(J_{\mathbb A})(\mathbb A_E)`$ to the tuple of infinite and finite components of $`x^{-1}hx`$. The two maps are mutual inverses, and the forward map preserves multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L278-L278)

```lean
/-- For a space (J, x), the isomorphism g ↦ x g x⁻¹ from G to the adelic unitary group U(J)(𝔸). -/
def toRatCoords := G.toUnitary.trans (U.conj _ V.gram_point)
```
