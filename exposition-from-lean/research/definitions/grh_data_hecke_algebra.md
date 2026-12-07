---
type: definition
title: "Hecke algebra away from the chosen places"
status: draft
depends_on: [grh_space_2, grh_principal_forms, grh_data_chosen, grh_row_index, grh_type_kernel, grh_param_w, grh_std_form_2, grh_level_of_2, grh_trivial_on]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.heckeAlgebra"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "122-127"
  statement_hash: "0a2f9a2c5346"
  proof_hash: "7f8af5f63dbc"
uses_definitions: [grh_form_rep]
---

## Statement

Let $`P`$ be parameters and $`D`$ admissible data for $`P`$. We write $`\mathcal H_D`$ for the Hecke algebra away from the chosen places: the complex subalgebra of families of endomorphisms of the principal-form spaces induced, simultaneously for every signature and space, by a single element of the group algebra of the subgroup trivial at the chosen places.

Let $`E`$ be the CM field of $`D`$, let $`I=I_Y`$ be the [row index set](grh_row_index.md), and put
```math
S=\{w:\ (i,w)\text{ an indexed chosen place}\},\qquad
H=G_f^{S}=\bigcap_{w\in S}\ker\bigl(g\mapsto g_w:\ G_f(E,I)\to\mathrm{GL}_I(E_w)\bigr),
```
where $`w`$ is the [underlying finite place](grh_data_chosen.md) of an indexed chosen place, $`E_w`$ is the completion of $`E`$ at $`w`$, and $`G_f^{S}`$ is the subgroup trivial at all places of $`S`$.
For each $`s:I\to\mathbb Z^\times`$ and each [Hermitian space with a chosen adelic point](grh_space_2.md) $`V`$ for $`(E,I,s)`$, write $`e=e_{l_W,s}`$ for the [product kernel](grh_type_kernel.md) of the [doubled row parameter](grh_param_w.md) $`l_W`$, and
```math
F_{s,V}=\mathcal F_D(V),\qquad
W_{s,V}=\mathcal A(V,e),
```
where $`\mathcal F_D(V)`$ is the space of [forms fixed by the principal level at the chosen places](grh_principal_forms.md) and $`\mathcal A(V,e)`$ is the space of automorphic forms of type $`e`$. Let $`j_{s,V}:F_{s,V}\hookrightarrow W_{s,V}`$ be the submodule inclusion. Here $`V`$ consists of a matrix $`J\in M_I(E)`$ and $`x\in\mathrm{GL}_I(\mathbb A_E)`$ satisfying $`x^{\mathrm H}J_{\mathbb A}x=J_{s,\mathbb A}`$, the [standard adelic sign form](grh_std_form_2.md). The space $`F_{s,V}`$ is the level space $`\mathcal A(V,e)^{K,1}`$ of the right translation $`R_{V,e}`$ for the [congruence level subgroup](grh_level_of_2.md) $`K`$ cut out by the trivial subgroup at the chosen places, with the character that is identically $`1`$ on $`K`$; thus its vectors are fixed by $`K`$.

Let $`\rho_{s,V}`$ be the restriction of $`R_{V,e}`$ to $`H`$, and let $`\widetilde\rho_{s,V}:\mathbb C[H]\to\mathrm{End}_{\mathbb C}(W_{s,V})`$ be its linear extension to the group algebra. Then the exact carrier is
```math
\mathcal H_D
=\left\{p\in\prod_{s:I\to\mathbb Z^\times}\ \prod_{V}\mathrm{End}_{\mathbb C}(F_{s,V})\;\middle|\;
\exists a\in\mathbb C[H],\ \forall s,\ \forall V,\ \forall y\in F_{s,V},\
\widetilde\rho_{s,V}(a)(j_{s,V}(y))=j_{s,V}(p_{s,V}(y))
\right\},
```
where $`V`$ runs over the Hermitian spaces with a chosen adelic point for $`(E,I,s)`$.
The group algebra $`\mathbb C[H]`$ consists of finite formal complex linear combinations of elements of $`H`$. Operations on families are componentwise, endomorphism multiplication is composition, and a scalar $`c\in\mathbb C`$ acts as the family $`c\,\mathrm{id}_{F_{s,V}}`$. For two families in $`\mathcal H_D`$ with witnesses $`a,b\in\mathbb C[H]`$, their product and sum have witnesses $`ab`$ and $`a+b`$, respectively. The scalar family has witness $`c\cdot1`$. In particular, the witness $`a`$ is chosen before, and is independent of, $`s`$, $`V`$, and $`y`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L122-L127)

```lean
def Data.heckeAlgebra : Subalgebra ℂ (∀ {s} (V : Space _ _ s), End ℂ (D.principalForms V)) where
  carrier := {p | ∃ a, ∀ s V y, asAlgebraHom
    ((V.formRep _).comp (trivialOn _ (.range D.chosen)).subtype) a y.1 = @p s V y}
  mul_mem' | ⟨a, _⟩, ⟨b, _⟩ => ⟨a * b, by simp [*]⟩
  add_mem' | ⟨a, _⟩, ⟨b, _⟩ => ⟨a + b, by simp [*]⟩
  algebraMap_mem' := (⟨· • 1, by simp⟩)
```
