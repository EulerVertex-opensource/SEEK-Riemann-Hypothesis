---
type: definition
title: "Normalized Rallis coset term"
status: draft
depends_on: [grh_space_2, grh_principal_forms, grh_data_y, grh_aux_pair, grh_data_u1d52a, grh_row_index, grh_coset_term, grh_data_2, grh_data_tame_char, grh_type_kernel, grh_param_w, grh_level_of_2, grh_data_chosen, grh_std_form_2, grh_level_modulus, grh_data_level_places, grh_fin_multiplier, grh_coset_rep, grh_component_on, grh_local_level, grh_a, grh_aux_pair_b, grh_data_e, grh_data_t, grh_fin_place, grh_form_rep, grh_kw, grh_modulus_2, grh_modulus_places, grh_parameters_2, grh_space_form, grh_space_petersson, grh_to_adele_2, grh_vacuum_coeff, lib_unitary_group_hermitian_adelic, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.rallisTerm"
  module: "New.Exchange.CharacterLiftNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CharacterLiftNorm.lean"
  lines: "84-86"
  statement_hash: "8f7335cc8015"
  proof_hash: "ac80e43f2922"
uses_definitions: [grh_lift_char, grh_formalization_conventions]
---

## Statement

The Rallis term is a prescribed coset coefficient times the pairing of a principal-level form with the translate of another, normalized by a finite function-space cardinality.

Fix parameters $`P`$, [admissible data](grh_data_2.md) $`D`$ for $`P`$, and a [weight-zero tame character](grh_data_tame_char.md) $`\vartheta`$ of $`D`$. Let $`a\in\mathbb N`$ be the tower exponent of $`D`$, so its [CM field](grh_data_e.md) is $`E=E(P,a)`$. Use the CM type consisting of the [embeddings extending the fixed inclusion of the quadratic base field](../assets/grh_phi_algebra_map.md) into $`\mathbb C`$. For each pair $`(P,a)`$, fix once and for all the [Weil datum](grh_weil_data.md) $`\mathcal W(P,a)`$ chosen by the [construction on the cyclotomic field](../assets/grh_gap_inst_weil_data_e.md), and write $`\upsilon`$ for its splitting character. The construction applies because $`P`$ is admissible and $`a`$ is a natural number. Use $`\mathcal W(P,a)`$ for every twist $`\vartheta`$ and index $`j`$ in the auxiliary pair, its lift character and rank twist, and the finite multiplier. This choice is common to the sum for the inner product of adjoint lifts and to the sums on both spaces in the common Hecke operator statement. Write $`I=I_Y`$ for the [row index set](grh_row_index.md) of $`D`$. For $`j\in\mathbb N`$, a signature $`s:I\to\mathbb Z^\times`$, and a [space](grh_space_2.md) $`V`$ over $`E`$ with index set $`I`$ and signs $`s`$, let $`e_{l_W,s}`$ be the [product kernel over the infinite places](grh_type_kernel.md) for the [doubled row parameter](grh_param_w.md) $`l_W`$, let $`R_{V,e}`$ be the [finite-adelic right translation on forms](./grh_form_rep.md), and let $`K(w,\{1\})`$ be the [congruence level subgroup](grh_level_of_2.md) attached to the family $`w`$ of [chosen places](grh_data_chosen.md) of $`D`$ and the trivial subgroup. Set
```math
e=e_{l_W,s},\qquad
\pi=R_{V,e},\qquad
K=K(w,\{1\}).
```
Here $`V`$ consists of $`J\in\mathrm{Mat}_{I\times I}(E)`$ and $`x\in\mathrm{GL}_I(\mathbb A_E)`$ satisfying
```math
x^*J_{\mathbb A_E}x=J_{s,\mathbb A},
```
where $`J_{s,\mathbb A}`$ is the [standard adelic sign form](grh_std_form_2.md). The [principal-form space](grh_principal_forms.md) is the fixed subspace
```math
\mathcal F_D(V)
=\{u\in\mathcal A(V,e):\ \forall k\in K,\ \pi(k)u=u\}
```
of the space $`\mathcal A(V,e)`$ of automorphic forms of type $`e`$. Write $`\mathfrak m_{\mathsf P_\vartheta}(1)`$ for the [level modulus](grh_level_modulus.md) with exponent $`1`$, twist factor included, of the [level places](grh_data_level_places.md) $`\mathsf P_\vartheta`$ attached to $`D`$ and $`\vartheta`$. For a modulus $`\mathfrak m`$, let $`\mathrm{places}(\mathfrak m)`$ be its set of finite places and $`\mathrm{places}(\mathfrak m)\cup\overline{\mathrm{places}(\mathfrak m)}`$ its conjugation closure, and let $`\Sigma_f`$ be the set of finite places of $`E`$. Let $`Y_1`$ be the [block index set](grh_data_y.md) at stage $`1`$, let $`t=5r`$ be the auxiliary rank parameter of $`D`$, and let $`O`$ be the [auxiliary pair](grh_aux_pair.md) attached to $`\vartheta`$ and $`j`$. Its [lift character](grh_lift_char.md) $`\mu_j`$ uses the restriction $`\upsilon_{U(1)}`$ of $`\upsilon`$ to the norm-one ideles. Its [rank-twisted target character](grh_aux_pair_b.md) is $`b_O=\mu_j\,\upsilon_{U(1)}^{\lfloor |Y_1|/2\rfloor}`$. Define
```math
\mathfrak m=\mathfrak m_{\mathsf P_\vartheta}(1),\qquad
A=\Sigma_f\setminus\bigl(\mathrm{places}(\mathfrak m)\cup\overline{\mathrm{places}(\mathfrak m)}\bigr),
```
```math
Y=Y_1=I\sqcup\{0,\ldots,t-1\},\qquad
M=|Y|,\qquad
b=b_O,\qquad
N=\left|(\mathcal O_E/\mathfrak m)^{Y\times I}\right|.
```
For $`y',y\in\mathcal F_D(V)`$ and $`\gamma\in G_f(E,I)/K_A`$, we write $`R_{\vartheta,j}(y',y,\gamma)`$ for the normalized Rallis coset term, defined by
```math
R_{\vartheta,j}(y',y,\gamma)
=\frac{\langle y',y\rangle_\gamma}{N}
=\frac{\bigl(b(\det_f(r_\gamma))\,\Delta_f(r_\gamma)^M\bigr)^{-1}
\langle y',\pi(r_\gamma)y\rangle_{\mathbb C}}{N}\in\mathbb C.
```
Here $`\langle y',y\rangle_\gamma`$ is the [vacuum-weighted Petersson term](grh_coset_term.md) of the coset $`\gamma`$ for $`M`$, $`b`$, and $`A`$; $`\det_f(g)=\det(1,g)`$ is the norm-one adele with archimedean component $`1`$ and finite component $`\det(g)`$ and $`\Delta_f`$ is the [finite multiplier](grh_fin_multiplier.md) computed with the same splitting character $`\upsilon`$ as $`b_O`$. The element $`r_\gamma`$ is the specified [coset representative](grh_coset_rep.md), obtained by applying the [component cutoff](grh_component_on.md) $`g\mapsto g_A`$ to a fixed representative of $`\gamma`$; the formula uses this specified choice. Both principal forms are viewed in $`\mathcal A(V,e)`$. The group $`G_f(E,I)`$ is the unitary group of the identity matrix over the finite adeles, and the [local level subgroup](grh_local_level.md) $`K_A`$ consists of those elements whose component at each $`w\in A`$ belongs to the local integral group $`K_w`$. The cardinality $`N`$ counts all functions on $`Y\times I`$ with values in $`\mathcal O_E/\mathfrak m`$ and is viewed in $`\mathbb C`$ in the quotient. Inversion and division use items 1 and 2 of the [total-function conventions](grh_formalization_conventions.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CharacterLiftNorm.lean#L84-L86)

```lean
noncomputable abbrev Data.rallisTerm j (V : Space _ _ s) (y' y : D.principalForms V) γ :=
  cosetTerm (card (D.Y 1)) (D.auxPair ϑ j).b (D.𝔪 ϑ 1).places.conjClosureᶜ y'.1 y γ / card
  (D.Y 1 × D.RowIndex → (D.𝔪 ϑ 1).ResRing)
```
