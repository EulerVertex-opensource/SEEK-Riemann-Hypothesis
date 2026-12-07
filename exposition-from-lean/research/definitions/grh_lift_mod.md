---
type: definition
title: "Chosen lift of a residue-ring matrix to K₀ supported on the places dividing 𝔪"
status: draft
depends_on: [lib_unitary_group_hermitian_adelic, grh_supported_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "liftMod"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "36-36"
  statement_hash: "48ac9c441fe7"
  proof_hash: "6df424176e4c"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field, $`n`$ a finite index set, and $`\mathfrak m`$ a modulus of $`E`$ (a nonzero ideal of $`\mathcal O_E`$ such that for no finite place $`w`$ does $`\mathfrak m`$ lie in both $`w`$ and $`\bar w`$). Write $`G_f`$ for the finite adelic unitary group, the matrices $`g\in\mathrm{GL}_n(\mathbb A_{E,f})`$ with $`g^*g=1`$, where $`g^*`$ is the conjugate transpose. Write $`K_0`$ for the [subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of $`G_f`$ consisting of elements in $`\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, the stabiliser of $`\widehat{\mathcal O}_E^{\,n}`$. Write $`\rho_{\mathfrak m}\colon K_0\to\mathrm{GL}_n(\mathcal O_E/\mathfrak m)`$ for the group homomorphism obtained by applying the chosen ring homomorphism $`\widehat{\mathcal O}_E\to\mathcal O_E/\mathfrak m`$ entrywise, where $`\mathcal O_E/\mathfrak m`$ is the residue ring of $`\mathfrak m`$. Write $`\mathrm{places}(\mathfrak m)`$ for the set of finite places $`w`$ whose prime ideal contains the ideal of $`\mathfrak m`$, that is, the places dividing $`\mathfrak m`$. Write $`G_{f,S}`$ for the [subgroup](grh_supported_on.md) of $`G_f`$ of elements whose component is $`1`$ at every place $`w`$ with $`w\notin S`$ and $`\bar w\notin S`$. Here $`S`$ is a set of finite places and $`w\mapsto\bar w`$ is the involution on places induced by complex conjugation.

For $`g\in\mathrm{GL}_n(\mathcal O_E/\mathfrak m)`$, [the lifting theorem with prescribed support](../assets/grh_exists_reduction_k0_eq.md) says there is $`k\in K_0`$ such that the underlying element of $`G_f`$ lies in $`G_{f,\mathrm{places}(\mathfrak m)}`$ and $`\rho_{\mathfrak m}(k)=g`$. We write $`\widetilde g`$ for a chosen such element $`k`$:

```math
\widetilde g:=\text{a chosen }k\in K_0\text{ with }k\in G_{f,\mathrm{places}(\mathfrak m)}\text{ and }\rho_{\mathfrak m}(k)=g.
```

This defines a function $`\mathrm{GL}_n(\mathcal O_E/\mathfrak m)\to K_0`$, $`g\mapsto\widetilde g`$, by the axiom of choice. For each $`g`$, $`\widetilde g`$ is an element $`k`$ of $`K_0`$ whose component is $`1`$ at every finite place outside the places dividing $`\mathfrak m`$ and their conjugates, and which reduces to $`g`$ modulo $`\mathfrak m`$.

The definition has no further structure, and $`g\mapsto\widetilde g`$ is not asserted to be a homomorphism. The specification of $`\widetilde g`$ is the existential statement above. Only the two properties (support and reduction) are guaranteed by the choice, and the specific value is not canonical.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LevelModulus.lean#L36-L36)

```lean
/-- A chosen lift of g ∈ GL_n(O_E/𝔪) to K₀, with component 1 outside the places dividing 𝔪 and their
conjugates. -/
noncomputable def liftMod (g : GL n 𝔪.ResRing) := (exists_reductionK₀_eq g).choose
```
