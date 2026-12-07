---
type: definition
title: "Chosen adelically framed space on the indices of Y"
status: draft
depends_on: [grh_data_y, grh_signs_y, grh_grid_signs, grh_space_2, grh_to_adele_2, grh_std_form_2, grh_index_equiv_y, grh_data_x, grh_data_u3f1, grh_chosen_place, grh_data_chosen, grh_graded_gram, grh_graded_lattice_basis, grh_idele_a, grh_pi_idele, grh_lattice_scale, grh_weil_data, grh_chosen_idele, grh_data_pi]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.spaceY"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "95-95"
  statement_hash: "eddca2136e55"
  proof_hash: "db49a7ee0333"
uses_definitions: []
---

## Statement

For parameters $`P`$, admissible data $`D`$ for $`P`$, and $`j\in\mathbb N`$, we write $`Y_j`$ for a fixed chosen space supplied by the [existence of a Hermitian space](../assets/grh_exists_space_y.md) for $`Y_j`$ with a prescribed finite adelic frame, with sign function $`\epsilon_{Y_j}`$ and the following properties.

Let $`E`$ be the CM field of $`D`$, $`m`$ its number of theta lifts and $`N`$ its level. Let $`I`$ be the [block index set](grh_data_y.md) at $`j`$, and let $`\varepsilon=\epsilon_{Y_j}=\epsilon^{0}_{\mathrm{false},0,j}:I\to\mathbb Z^\times`$ be the [signs on the basis indices](grh_signs_y.md) of $`Y_j`$, which are the [signs at the grid node](grh_grid_signs.md) $`(\mathrm{false},0,j)`$ with offset $`0`$. The definition is
```math
Y_j:=\text{a fixed chosen witness }V\text{ of the existence statement at }j.
```
It is a [Hermitian space with an adelic point](grh_space_2.md) over $`E`$ on $`I`$ with signs $`\varepsilon`$. Thus its data are a matrix $`J\in\mathrm{Mat}_{I\times I}(E)`$ and an invertible adelic matrix $`x\in\mathrm{GL}_I(\mathbb A_E)`$, together with the identity
```math
x^{*}\,\iota(J)\,x
=J_{\varepsilon,\mathbb A}.
```
Here $`*`$ denotes conjugate transpose, the [diagonal embedding](grh_to_adele_2.md) $`\iota`$ is applied entrywise, and $`J_{\varepsilon,\mathbb A}`$ is the prescribed [standard adelic sign form](grh_std_form_2.md). Write $`x_{V,f}`$ for the image of $`x`$ under projection to the finite adeles, the finite part of the point of $`V`$.

The chosen witness satisfies
```math
m\le j\quad\Longrightarrow\quad \varepsilon=1\ \text{and}\ x=1.
```
For $`j< m`$, let
```math
\sigma_j:
X_j\sqcup\mathrm{Fin}(2\varrho+1-j)\ \xrightarrow{\sim}\ I
```
be the [index bijection](grh_index_equiv_y.md), where $`X_j`$ is the [basis index set](grh_data_x.md) and $`\varrho`$ the [truncated half-count](grh_data_u3f1.md). Then
```math
J=J_{\sigma_j,N},
```
with $`N`$ viewed in $`E`$, and there exists $`h\in\mathrm{GL}_I(\widehat{\mathcal O}_E)`$, the integral general linear group, such that
```math
\left(\forall t\in\bigsqcup_i\mathcal P_i,\quad
\mathrm{red}_{w(t)}(h)=1\right)
\quad\text{and}\quad
x_{V,f}=\mathbf B_{\sigma_j}\bigl(\alpha_G,\pi,u_j\bigr)\,h.
```
Here $`h`$ also denotes its underlying matrix, $`\mathcal P_i`$ is the set of [chosen places above](grh_chosen_place.md) $`g_i`$, $`w(t)`$ is the [underlying finite place](grh_data_chosen.md) of $`t`$, and the reduction $`\mathrm{red}_w`$, applied entrywise, evaluates an integral finite adele at the finite place $`w`$ and reduces to its residue field. The matrices $`J_{e,N}`$ and $`\mathbf B_e(a,\pi,u)`$ are the [graded Gram matrix](grh_graded_gram.md) and the [graded lattice basis matrix](grh_graded_lattice_basis.md). The auxiliary parameters are the [Weil idele divided by the conjugate level generator](grh_idele_a.md) and the [principal finite idele](grh_pi_idele.md) of $`\pi`$,
```math
\alpha_G=\alpha/\overline{\varpi_{\bar G}},\qquad
\pi=\pi_f\in\mathbb A_{E,f}^\times,
```
and the [unitary lattice scale](grh_lattice_scale.md)
```math
u_j
=\bigl(\alpha_G/\overline{\alpha_G}\bigr)^{\left\lfloor(\max(m-j,0)+1)/2\right\rfloor}.
```
Here $`\alpha`$ is the idele of the [Weil data](grh_weil_data.md) $`\mathcal W_E`$, $`\varpi_{\bar G}`$ is the [chosen finite idele](grh_chosen_idele.md) attached to $`\overline{\pi_G}`$, $`u\mapsto u_f`$ is the diagonal homomorphism into the finite ideles, and $`\alpha_G/\overline{\alpha_G}`$ is the image of $`\alpha_G`$ under $`x\mapsto x/\bar x`$. The principal idele uses the [chosen algebraic integer](grh_data_pi.md) $`\pi`$ as a nonzero element of $`E`$. Natural-number subtraction is truncated at zero; $`\mathrm{Fin}(q)=\{0,\ldots,q-1\}`$. The quantifiers above are: for every $`j< m`$ there is $`h`$ such that the condition holds for all $`t`$; the graded-matrix conditions are vacuous when $`j\ge m`$. This definition selects a witness and asserts no uniqueness.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L95-L95)

```lean
def spaceY := (D.exists_spaceY j).choose
```
