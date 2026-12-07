---
type: lemma
title: "The principal representation preserves each simultaneous Hecke eigenspace"
status: draft
source:
  kind: note
depends_on: [grh_commute_hecke_algebra_principal_rep]
uses_definitions: [grh_principal_rep, grh_data_2, grh_row_index, grh_space_2, grh_principal_forms, grh_data_g, grh_hecke_operator, grh_data_hecke_algebra, grh_eigen_part]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.principalRep_mem_eigenPart"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "181-183"
  statement_hash: "5dd012ac89e1"
  proof_hash: "1e9232a3f4c1"
---

## Statement

Let $`P`$ be a parameter datum, let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$ with CM field $`E`$ and [row index set](../definitions/grh_row_index.md) $`I_Y`$, let $`s:I_Y\to\mathbb Z^\times`$ be any sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,I_Y,s)`$. Write $`M=\mathcal F_D(V)`$ for the space of [principal forms](../definitions/grh_principal_forms.md) and $`\rho=\rho_{D,V}`$ for the [residue-group representation](../definitions/grh_principal_rep.md) of the [product of general linear groups at the chosen places](../definitions/grh_data_g.md) $`\mathsf G`$ on $`M`$. For each $`t=(w,j)\in\Sigma_f(E)\times\mathbb N`$, where $`\Sigma_f(E)`$ is the set of finite places of $`E`$, let
```math
T_t=T_{w,j}(V)\in\mathrm{End}_{\mathbb C}(M)
```
be the component at $`V`$ of the [Hecke operator](../definitions/grh_hecke_operator.md) $`T_{w,j}`$. These are the specified Hecke operators, defined to be zero when the place is not split off the chosen level. For any function $`p:\Sigma_f(E)\times\mathbb N\to\mathbb C`$, let $`M_p`$ be the simultaneous Hecke eigenspace
```math
M_p=\mathcal F_D^{\mathrm{eig}}(V,p)=\bigcap_{t\in\Sigma_f(E)\times\mathbb N}\ker(T_t-p(t)\mathrm{id}_M).
```
For every $`y\in M`$ satisfying $`y\in M_p`$, and every $`x\in\mathbb C[\mathsf G]`$, one has
```math
\rho^{\mathrm{alg}}(x)y\in M_p,
```
where $`\rho^{\mathrm{alg}}:\mathbb C[\mathsf G]\to\mathrm{End}_{\mathbb C}(M)`$ is the algebra homomorphism extending $`\rho`$. No nonzero condition on $`y`$ or restriction on $`p`$ is imposed.

## Proof

Fix $`y\in M_p`$ and $`x\in\mathbb C[\mathsf G]`$, and put $`A=\rho^{\mathrm{alg}}(x)`$. For every $`t\in\Sigma_f(E)\times\mathbb N`$, the definition of $`M_p`$ gives $`T_t y=p(t)y`$. For $`t=(w,j)`$, the Hecke operator family $`T_{w,j}`$ belongs to the [Hecke algebra away from the chosen places](../definitions/grh_data_hecke_algebra.md) $`\mathcal H_D`$. Applying [the commutation of Hecke operators away from the chosen places with the principal-level representation](grh_commute_hecke_algebra_principal_rep.md) to $`T_{w,j}`$ and $`x`$ gives the equality $`T_tA=AT_t`$ at $`V`$, where $`T_t=T_{w,j}(V)`$. Evaluating this equality at $`y`$, with endomorphism multiplication interpreted as composition, and using complex linearity of $`A`$ gives
```math
T_t(Ay)=(T_tA)y=(AT_t)y=A(T_ty)=A(p(t)y)=p(t)Ay.
```
Thus $`Ay\in\ker(T_t-p(t)\mathrm{id}_M)`$ for every $`t`$. Taking the intersection over all $`t`$ proves $`Ay\in M_p`$, which is the asserted membership in $`\mathcal F_D^{\mathrm{eig}}(V,p)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L181-L183)

```lean
lemma Data.principalRep_mem_eigenPart (hy : y ∈ D.eigenPart V p) x :
  (D.principalRep V).asAlgebraHom x y ∈ D.eigenPart V p := by
  simp_all [eigenPart, ← End.mul_apply, (commute_heckeAlgebra_principalRep ..).eq]; aesop
```
