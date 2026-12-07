---
type: definition
title: "The additive subgroup of rational vectors in the adelic frame"
status: draft
depends_on: [grh_vec_at_point, grh_to_adele_2, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ratVectors"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "177-177"
  statement_hash: "6398234bfff6"
  proof_hash: "2e5c3117f4fe"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ and $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for its adele ring. Let $`\iota:E\to\mathbb A_E`$ be the [diagonal embedding](grh_to_adele_2.md), whose infinite components are the $`\Phi_w`$ and whose finite component is the canonical map to $`\mathbb A_{E,f}`$. For a finite index set $`I`$ and a function $`s:I\to\mathbb Z^\times`$, let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md), consisting of a matrix $`J\in\mathrm{Mat}_{I\times I}(E)`$ and a frame $`x\in\mathrm{GL}_I(\mathbb A_E)`$ satisfying $`x^*\iota(J)x=J_{s,\mathbb A}`$. Here $`x^*`$ is the conjugate transpose, $`\iota(J)`$ is obtained entrywise, and the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is diagonal with entry $`s(i)`$ at each infinite place and $`1`$ in the finite adele component. We write $`R_V`$ for the additive subgroup of rational vectors of $`\mathbb A_E^I`$, defined by

```math
R_V=\{x^{-1}(\iota(y_i))_{i\in I}:y=(y_i)_{i\in I}\in E^I\}.
```

The inverse frame acts by matrix multiplication on column vectors. This is the range of the additive homomorphism $`y\mapsto x^{-1}(\iota(y_i))_{i\in I}`$, the [adelic coordinates at the chosen point](grh_vec_at_point.md) of the embedded vector, with zero, addition, and additive inverse inherited from $`\mathbb A_E^I`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/ThetaFunctional.lean#L177-L177)

```lean
/-- The rational points of V: the additive subgroup of 𝔸^n of vectors x⁻¹y, y in E^n, with x the
adelic frame of V. -/
def ratVectors := V.vecAtPoint.toAddMonoidHom.range
```
