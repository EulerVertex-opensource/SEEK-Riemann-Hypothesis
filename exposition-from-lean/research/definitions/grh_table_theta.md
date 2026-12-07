---
type: definition
title: "Table theta: the conjugate class sum of small kernels attached to a column of a table"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_lift_index, grh_small_classes, grh_tables, grh_space_w, grh_signs_w, grh_aux_pair, grh_aux_pair_a, grh_upsilon_u1, grh_untwisted_modulus, grh_mod_kernel, grh_std_space_2, grh_letter_poly, grh_g, grh_parameters_c, grh_weyl_index, grh_parameters_e, grh_parameters_k, grh_gal_of_place, grh_cm_type_2, grh_weil_data, grh_data_e, grh_row_index, grh_incl_matrix]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "Data.tableTheta"
  module: "New.Rows.Separation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/Separation.lean"
  lines: "190-193"
uses_definitions: [grh_incl_matrix, grh_mod_kernel_i, grh_data_e, grh_row_index]
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md), $`D`$ an [admissible datum](grh_data_2.md) over $`P`$ with tower exponent $`s=s_D\in\mathbb N`$, associated [CM field](grh_data_e.md) $`E=E_D=E(P,s)`$ (the [cyclotomic splitting field](grh_parameters_e.md) over the [imaginary quadratic field](grh_parameters_k.md) $`K=K(P)`$), number of lifts $`m`$, and [row index set](grh_row_index.md) $`R`$, and let $`j`$ be in the [lift index set](grh_lift_index.md). Equip $`E`$ with its cyclotomic [CM type](grh_cm_type_2.md): with $`\lambda:E\hookrightarrow\mathbb C`$ the fixed $`K`$-algebra embedding and $`w\mapsto\sigma_w`$ the [isomorphism from infinite places](grh_gal_of_place.md) to $`\mathrm{Gal}(E/K)`$, choose the complex embedding $`\Phi_w=\lambda\circ\sigma_w`$ inducing each infinite place $`w`$ of $`E`$. Fix once for each pair $`(P,s)`$ a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$ for this CM type supplied by [Weil data on the cyclotomic field of the parameters](../assets/grh_gap_inst_weil_data_e.md), including a fixed choice of its splitting character; this same CM type and fixed Weil datum $`\mathcal W_E`$ are used throughout for $`a_j`$, $`\upsilon`$, $`b_j`$, and the modulus theta kernel below. Let $`S=R\sqcup S'`$ be the small index set and $`\mathcal C`$ the set of [small classes](grh_small_classes.md), with representatives $`g_c`$. Let $`W_j`$ be the [signed diagonal space](grh_space_w.md) with [signs](grh_signs_w.md) $`\varepsilon_j`$, and $`G(E,\varepsilon_j)`$ its [adelic unitary group](grh_g.md). Let $`O_{1,j}`$ be the untwisted [auxiliary pair](grh_aux_pair.md), with [character](grh_aux_pair_a.md) $`a_j=a_{O_{1,j}}`$ (formed using $`\mathcal W_E`$), ordering $`\mathrm{ord}_j`$ and minus column counts $`\kappa^-`$, so that the small form values are $`X_j=\mathbb C^{I_{S,\kappa^-}}`$ (see [tables](grh_tables.md)). Let $`\upsilon=\upsilon_{U(1)}`$ be the [restricted splitting character](grh_upsilon_u1.md) attached to $`\mathcal W_E`$ and $`b_j=\upsilon^{\lfloor m/2\rfloor-j}`$ (an integer power). Let $`\mathfrak m_{\mathrm{unt}}(2)`$ be the [untwisted modulus](grh_untwisted_modulus.md) and let $`R_0`$ be the quotient of $`\mathcal O_E`$ by the ideal of this modulus. Let $`\mathbf 1_{\iota}`$ be the function on $`\mathrm{Mat}_{S\times R}(R_0)`$ equal to $`1`$ at the [inclusion matrix](grh_incl_matrix.md) $`\mathrm{Inc}(\iota)`$ of $`\iota=\mathrm{inl}:R\hookrightarrow S`$ and $`0`$ elsewhere.

For a function $`\eta:\mathcal C\to X_j`$ and $`g\in G(E,\varepsilon_j)`$, the table theta is
```math
\theta^\circ_j(\eta)(g)=\sum_{c\in\mathcal C}\overline{\theta^{W_j,I_S}_{a_j,b_j}\bigl[\mathbf 1_\iota,\ \mathrm{poly}^{\varepsilon_j,-1}_{\kappa^-}\bigl(\overline{\eta(c)}\bigr)\bigr]\bigl(g,(1,g_c)\bigr)},
```
where $`\theta^{W_j,I_S}_{a_j,b_j}[\Psi,Q]`$ is the [theta kernel](grh_mod_kernel.md) of the pair $`(W_j,I_S)`$ (with $`I_S`$ the [standard definite space](grh_std_space_2.md)) for the modulus $`\mathfrak m_{\mathrm{unt}}(2)`$ formed with the same CM type and fixed Weil datum $`\mathcal W_E`$, $`\mathrm{poly}^{\varepsilon_j,-1}_{\kappa^-}`$ is the [letter polynomial](grh_letter_poly.md) with sign $`-1`$ (for the signs $`\varepsilon_j`$ and ordering $`\mathrm{ord}_j`$), $`\overline{\eta(c)}`$ is coordinatewise conjugation, and $`(1,g_c)`$ is the point of the group of $`I_S`$ with identity archimedean component and finite component $`g_c`$. For a table $`\zeta\in T_j`$ and $`i\in\mathcal M_j`$ we apply this to $`\eta=\zeta_{i,\bullet}`$.

## Formalization

```lean
noncomputable def Data.tableTheta {P} {D : Data P} (j : D.LiftIndex) (ζ : D.SmallClasses → _) g :=
  ∑ c, conj (modKernelI (D.spaceW j) (untwistedAuxPair j).a (upsilonU1 ^ (D.m / 2 - j : ℤ))
  (D.untwistedModulus 2) (Pi.single (inclMatrix _ .inl) 1) (letterPoly (D.signsW j)
  (untwistedAuxPair j).ord (-1) (untwistedAuxPair j).colsMinus (star (ζ c))) g c.out)
```
