---
type: definition
title: "Adelic Heisenberg bicharacter on the space of homomorphisms"
status: draft
depends_on: [grh_adelic_heis, grh_hom_signs, grh_hom_at_point, lib_standard_additive_character_adeles, grh_weil_data, grh_space_2, grh_std_add_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.homBicharacter"
  module: "Lib.Weil.Periods.BesselIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/BesselIntegral.lean"
  lines: "26-27"
  statement_hash: "a899ff4b5a7f"
  proof_hash: "21b3071bbf1e"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and fix a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ with distinguished element $`j\in E`$. Write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ for its adele ring, where $`V_E^\infty`$ is the set of infinite places of $`E`$, and $`\iota_E\colon E\to\mathbb A_E`$ for the diagonal embedding using the chosen complex embeddings. Let $`I,I'`$ be finite index sets with sign functions $`\varepsilon\colon I\to\mathbb Z^\times`$ and $`\varepsilon'\colon I'\to\mathbb Z^\times`$. Take [Hermitian spaces with chosen adelic points](grh_space_2.md) $`V=(J,P)`$ for $`(E,I,\varepsilon)`$ and $`V'=(J',P')`$ for $`(E,I',\varepsilon')`$. Here $`J,J'`$ are square matrices over $`E`$ indexed by $`I,I'`$, respectively, and $`P,P'`$ are invertible adelic matrices on those index sets. The defining Gram conditions are $`P^*\iota_E(J)P=D_\varepsilon`$ and $`(P')^*\iota_E(J')P'=D_{\varepsilon'}`$, with $`\iota_E`$ applied entrywise and $`*`$ denoting conjugate transpose. For a sign function $`s`$, the matrix $`D_s`$ is diagonal with entries $`s`$ at each infinite place and is the identity at the finite places.

For any $`x,y\in\mathrm{Mat}_{I'\times I}(\mathbb A_E)`$ in rational coordinates, set $`X=(P')^{-1}xP`$ and $`Y=(P')^{-1}yP`$. Read these matrices as vectors on $`I'\times I`$, indexed by row and then column; that is, take their [frame coordinates](grh_hom_at_point.md) $`\mathrm{vec}_{V,V'}(x)`$ and $`\mathrm{vec}_{V,V'}(y)`$. For $`(r,c)\in I'\times I`$, let $`d_{rc}`$ be the adele whose component at every infinite place is the [product sign](grh_hom_signs.md) $`(\varepsilon'\otimes\varepsilon)(r,c)=\varepsilon'(r)\varepsilon(c)`$ and whose finite component is $`1`$. We write $`\beta_{V,V'}`$ for the complex-valued function defined by

```math
\beta_{V,V'}(x,y)=\psi_E\!\left(\iota_E(j/2)\sum_{(r,c)\in I'\times I}\overline{Y_{rc}}\,d_{rc}\,X_{rc}\right).
```

The bar denotes the CM involution on adeles. The character $`\psi_E`$ is the [standard additive character](grh_std_add_char.md) of $`\mathbb A_E`$, with its circle-valued output viewed in $`\mathbb C`$. For $`z=((z_w)_w,z_f)\in\mathbb A_E`$ it is given by

```math
\psi_E(z)=\exp\!\left(-2\pi i\sum_{w\in V_E^\infty}2\mathrm{Re}(z_w)\right)\psi_{f,E}(z_f),
```

where $`\psi_{f,E}`$ is the [standard additive character of the finite adeles](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/BesselIntegral.lean#L26-L27)

```lean
/-- The Heisenberg bicharacter β of Hom(V, V') evaluated at two adelic matrices x, y given in
rational coordinates. -/
noncomputable abbrev Space.homBicharacter :=
  (adelicHeis E (homSigns ε ε')).β (V.homAtPoint V' x) (V.homAtPoint V' y)
```
