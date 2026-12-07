---
type: definition
title: "The subspace of good forms"
status: draft
depends_on: [grh_principal_rep, grh_data_e0, grh_row_index, grh_space_2, grh_principal_forms, grh_data_g, grh_chosen_place, grh_data_chosen, grh_good_tuple_families]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.goodForms"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "115-115"
  statement_hash: "e2a7b5bdbd1b"
  proof_hash: "1f2c33288e79"
uses_definitions: []
---

## Statement

Let $`P`$ be parameters and $`D`$ admissible data for $`P`$ with CM field $`E`$. Let $`\varepsilon:I_Y\to\mathbb Z^\times`$ be a sign function on the [row index set](grh_row_index.md) $`I_Y`$, and let $`V`$ be a [Hermitian space with an adelic point](grh_space_2.md) over $`E`$ on $`I_Y`$ with signs $`\varepsilon`$. We write $`\mathcal F_D^{\mathrm{good}}(V)`$ for the good forms on $`V`$: the complex linear subspace of the [principal-level forms](grh_principal_forms.md) $`\mathcal F_D(V)`$ obtained as the image of the action of $`e_0`$ under the group-algebra extension of the [residue-group representation](grh_principal_rep.md) $`\rho_{D,V}`$.

Explicitly, write $`M=\mathcal F_D(V)`$ and $`\rho=\rho_{D,V}`$, a complex representation of
```math
\mathsf G=\prod_{(i,w)\in\bigsqcup_i\mathcal P_i}\mathrm{GL}_{I_Y}(k_w),
```
the [product of general linear groups at the chosen places](grh_data_g.md). Here $`\mathcal P_i`$ is the set of [chosen places above](grh_chosen_place.md) $`g_i`$, $`w`$ is the [underlying finite place](grh_data_chosen.md) of $`(i,w)`$, and $`k_w`$ is its residue field. Let $`\widetilde\rho:\mathbb C[\mathsf G]\to\mathrm{End}_{\mathbb C}(M)`$ be the extension of $`\rho`$ to an algebra homomorphism, so that $`\widetilde\rho(\sum_g a_g[g])=\sum_g a_g\rho(g)`$ for finite sums. With
```math
e_0=\sum_{\mathbf c\in\mathcal T^{\mathrm{good}}}e_{\mathbf c},
```
the [sum](grh_data_e0.md) of the tuple idempotents $`e_{\mathbf c}`$, taken over $`I_Y`$, for the [good tuple families](grh_good_tuple_families.md) $`\mathbf c`$, the definition is
```math
\mathcal F_D^{\mathrm{good}}(V)
:=\mathrm{range}\bigl(\widetilde\rho(e_0)\bigr)
=\{f\in M:\exists v\in M,\ \widetilde\rho(e_0)(v)=f\},
```
regarded as a complex linear subspace of $`M`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L115-L115)

```lean
def goodForms := ((D.principalRep V).asAlgebraHom D.e₀).range
```
