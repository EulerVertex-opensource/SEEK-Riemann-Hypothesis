---
type: definition
title: "Good polynomial families at the chosen places"
status: draft
depends_on: [grh_row_index, grh_good_tuples, grh_parameters_m_omega, grh_data_chosen, grh_parameters_2, grh_data_2, grh_chosen_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.goodTupleFamilies"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "308-310"
  statement_hash: "25ecf9ce8f2d"
  proof_hash: "f77dcf5abc62"
uses_definitions: []
---

## Statement

**Description.** We write $`\mathcal T^{\mathrm{good}}`$ for the finite set of families of polynomials $`(c_x)`$, indexed by the chosen places $`x=(i,w)`$, such that for each $`i`$ the tuple $`(c_{(i,w)})_w`$ is a good tuple of degree $`r`$ over the residue fields at the places $`w`$ in the $`i`$-th family.

**Definition.** Let $`P`$ be [admissible parameters](grh_parameters_2.md) and $`D`$ [admissible data](grh_data_2.md) for $`P`$. Put

```math
M := M_\omega = (N_0 d)^{s+6}, \qquad r := |I_Y|.
```

Here $`N_0`$ and $`d`$ are the parameters of $`P`$, $`s`$ is the tower exponent of $`D`$, $`M_\omega`$ is the [residue-character order parameter](grh_parameters_m_omega.md), and $`I_Y`$ is the set of [row indices](grh_row_index.md). Also $`r`$ is the row rank of $`D`$, by the [cardinality of the row index set](../assets/grh_card_row_index.md).

For each index $`i`$ of the family $`\mathcal P_i`$ of [chosen places](grh_chosen_place.md) over $`g_i`$, let $`k_w`$ be the residue field at $`w`$. Let $`\Omega_i := \mathrm{Lab}^{\mathrm{good}}_{r,M}`$ be the set of [good tuples](grh_good_tuples.md), taken over the finite fields $`(k_w)_{w\in \mathcal P_i}`$. It is the finite set of tuples $`c=(c_w)_w`$ satisfying:

- each $`c_w \in k_w[X]`$ is monic of degree $`r`$;
- each $`c_w`$ is a label, meaning it is squarefree with $`c_w(0)\neq 0`$;
- for every $`w`$ and every $`x`$ with $`x^M=1`$, $`c_w(x)\neq 0`$;
- for some $`w`$, $`c_w`$ is a primitive label. That is, $`c_w`$ is irreducible and has a root $`\xi`$ in an algebraic closure of $`k_w`$ that is a primitive $`(|k_w|^r-1)`$-th root of unity.

Then $`\prod_i \Omega_i`$ is the finite set of functions $`i\mapsto c^{(i)}`$ with $`c^{(i)}\in\Omega_i`$.

Define

```math
\mathcal T^{\mathrm{good}} := \Big\{ \big((i,w) \mapsto c^{(i)}_w\big) \;:\; (c^{(i)})_i\in\prod_i\Omega_i \Big\}\ \subseteq\ \prod_{(i,w)\in\bigsqcup_i \mathcal P_i}\ k_w[X].
```

Here the factor at an indexed chosen place $`x=(i,w)`$ is the polynomial ring over the residue field of its [underlying finite place](grh_data_chosen.md) $`w`$. Thus $`\mathcal T^{\mathrm{good}}`$ is the image of $`\prod_i\Omega_i`$ under the uncurrying bijection, which turns a family indexed first by $`i`$ and then by $`w\in\mathcal P_i`$ into a family on the disjoint union $`\bigsqcup_i\mathcal P_i`$, and it is a finite subset of $`\prod_{(i,w)}k_w[X]`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L308-L310)

```lean
def goodTupleFamilies :=
  (Fintype.piFinset fun _ ↦ goodTuples (P.Mω D.s) (Fintype.card D.RowIndex)).map
  (Equiv.piCurry fun i w ↦ Polynomial (ResField (D.chosen ⟨i, w⟩))).symm.toEmbedding
```
