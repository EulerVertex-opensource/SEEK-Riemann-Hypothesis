---
type: definition
title: "Rational unitary homomorphism in adelic coordinates"
status: draft
depends_on: [grh_to_rat_coords, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ratEmbed"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "282-282"
  statement_hash: "09e84f59ed3d"
  proof_hash: "873c2a01f3f9"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w\colon E\to\mathbb C`$ inducing each infinite place $`w`$. Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$ be a sign function. Write $`\mathbb A_{E,f}`$ for the finite adele ring and $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$. Let $`\iota\colon E\to\mathbb A_E`$ have infinite components $`\Phi_w`$ and finite component the diagonal map into $`\mathbb A_{E,f}`$. Write $`\iota_n`$ for its entrywise action on matrices. The superscript $`\ast`$ denotes conjugate transpose, using CM conjugation on $`E`$, complex conjugation at the infinite places, and the involution induced by CM conjugation on the finite adeles.

For a matrix $`B`$ over a ring $`R`$ with the specified involution, put $`U(B)(R)=\{g\in\mathrm{GL}_n(R)\mid g^\ast Bg=B\}`$. The target group is

```math
G(E,s)=\left(\prod_{w\mid\infty}U(\mathrm{diag}(s))(\mathbb C)\right)\times U(I_n)(\mathbb A_{E,f}).
```

Let $`V=(J,x)`$ be a [space](grh_space_2.md), and write $`x_V=x`$. Its data are a matrix $`J\in\mathrm{Mat}_n(E)`$, an invertible matrix $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and the equality $`x^\ast\iota_n(J)x=J_{s,\mathbb A}`$, where $`J_{s,\mathbb A}`$ is the [standard form](grh_std_form_2.md). This standard form has component $`\mathrm{diag}(s)`$ at every infinite place and component $`I_n`$ over the finite adeles.

We write $`\gamma\mapsto x_V^{-1}\gamma x_V`$ for the monoid homomorphism $`U(J)(E)\to G(E,s)`$ defined as follows. For each $`\gamma\in U(J)(E)`$, its value is

```math
x_V^{-1}\gamma x_V=\left(\bigl(\pi_w(x^{-1}\iota_n(\gamma)x)\bigr)_{w\mid\infty},\ \pi_f(x^{-1}\iota_n(\gamma)x)\right),
```

where $`\pi_w`$ and $`\pi_f`$ apply the corresponding adele projections entrywise. That is, it is the entrywise application of $`\iota`$, from $`U(J)(E)`$ to $`U(\iota_n(J))(\mathbb A_E)`$, followed by the inverse of the [change to rational coordinates](grh_to_rat_coords.md) $`g\mapsto x_Vgx_V^{-1}`$, which conjugates by $`x^{-1}`$ and takes these components. The map preserves the identity and multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L282-L282)

```lean
/-- For a space (J, x), the homomorphism γ ↦ x⁻¹ γ x from the rational unitary group U(J)(E) to
G. -/
def ratEmbed := V.toRatCoords.symm.toMonoidHom.comp (U.map _ (by simp) rfl)
```
