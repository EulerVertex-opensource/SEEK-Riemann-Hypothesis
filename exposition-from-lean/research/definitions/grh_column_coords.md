---
type: definition
title: "Bessel coordinates of a centrally translated column"
status: draft
depends_on: [grh_central_rep, grh_lattice_scale, grh_data_2, grh_filling, grh_column, grh_data_kappa, grh_column_level, grh_filling_classes, grh_bessel_coord, grh_idele_a, grh_free_level_equiv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.columnCoords"
  module: "New.Seesaw.BesselGeneric"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/BesselGeneric.lean"
  lines: "27-28"
  statement_hash: "acd0fe9ffdb0"
  proof_hash: "3e9098a1e949"
uses_definitions: [grh_filling_is_bessel, grh_filling_h]
---

## Statement

For any parameters $`P`$ and [admissible datum](grh_data_2.md) $`D`$ for $`P`$, let $`E`$ be the CM field of $`D`$ and $`S`$ the [filling](grh_filling.md) of $`D`$. The [space of columns](grh_column.md) $`\mathcal C_D`$ consists of the algebraic forms on the standard definite unitary space $`X_0`$ of weight $`(\kappa,0)`$, where $`\kappa`$ is the [column multiplicity function](grh_data_kappa.md) of $`D`$, fixed by the stage-zero [column level](grh_column_level.md) $`K^{\mathrm{col}}_0`$.

Let $`G_f`$ be the finite adelic unitary group of $`X_0`$, let $`\Gamma_f`$ be the image in $`G_f`$ of its rational unitary group, and let $`K_c`$ be the column level of the filling $`S`$. Write $`\mathcal C_S=\Gamma_f\backslash G_f/K_c`$ for the [double coset space of the filling](grh_filling_classes.md) and $`I_S=\prod_{v\mid\infty}I_{S_v}`$ for the set of [Bessel coordinate tuples](grh_bessel_coord.md), where $`I_{S_v}`$ is the index set of the local Bessel system $`S_v`$ at $`v`$. An element of $`I_S`$ chooses one Bessel coordinate at each infinite place of $`E`$.

Set $`a=\alpha_G`$, the [finite idele](grh_idele_a.md) of $`D`$, and $`u=u_0=(a/\bar a)^{\lfloor(m+1)/2\rfloor}`$, the [unitary lattice scale](grh_lattice_scale.md) at index $`0`$, where $`m`$ is the integer of $`D`$ and the bar is the CM involution on the finite ideles. Let $`z=u\,1`$ be the scalar matrix in $`G_f`$; right translation by $`z`$ is the [central action](grh_central_rep.md) $`\rho^{\mathrm{cen}}(u)`$ on columns. For each $`c\in\mathcal C_S`$, take $`r_c`$ to be the representative whose [finite adelic image in the lattice basis](grh_filling_h.md) is $`h_c`$ in the Poincaré seed at stage zero of unfolding. Use this same section $`c\mapsto r_c`$ in the [evaluation isomorphism for level forms with trivial stabilizers](grh_free_level_equiv.md), which applies because the filling has trivial stabilizers at $`K_c`$.

By part 1 of the [stage-zero fitting lemma](../assets/grh_filling_fits.md), each $`S_v`$ satisfies the [local Bessel condition](grh_filling_is_bessel.md) at weight $`\kappa_v`$. For each $`v`$, fix a Weyl-by-Bessel matrix $`M_v`$ and its two-sided inverse $`M'_v`$ witnessing the Schur equivariance in that condition. For a local Weyl coefficient column $`w`$ and the full Bessel value $`W_v(y)`$, the bilinear pairing satisfies $`(M_v^{\mathsf T}w)^{\mathsf T}W_v(y)=w^{\mathsf T}M_vW_v(y)`$, where $`\mathsf T`$ denotes ordinary transpose. Identify each global Weyl index with its tuple of one-place Weyl indices. In these coordinates the Weyl-to-Bessel map is $`A=A_{\mathrm{WB}}=\bigotimes_{v\mid\infty}M_v^{\mathsf T}`$, with inverse $`\bigotimes_{v\mid\infty}(M'_v)^{\mathsf T}`$.

We write $`\mathrm{coord}_D`$ for the complex-linear isomorphism $`\mathcal C_D\to\ell^2(\mathcal C_S\times I_S;\mathbb C)`$ defined by

```math
\bigl(\mathrm{coord}_D(f)\bigr)_{(c,i)}=\bigl[A(f(r_c z))\bigr]_i.
```

It first right-translates $`f`$ by $`z`$, then evaluates at each $`r_c`$, applies $`A`$ to each value, and uses the usual Euclidean coordinates on the product index set. The inverse regroups the coordinates by double coset, applies $`A^{-1}`$ at each class, reconstructs the column by inverse evaluation, and right-translates by $`z^{-1}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/BesselGeneric.lean#L27-L28)

```lean
/-- The isomorphism that translates a column on X₀ by the central element `Data.latticeScale` 0,
then takes its values at the class representatives in the coordinates of
`Filling.Fits.columnCoords`. -/
noncomputable def Data.columnCoords :=
  .ofBijective _ (D.centralRep.apply_bijective (D.latticeScale 0)) ≪≫ₗ D.filling_fits.columnCoords
```
