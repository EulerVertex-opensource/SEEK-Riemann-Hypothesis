---
type: lemma
title: "Self-adjointness of the finite-place averaging operator"
status: draft
source:
  kind: note
depends_on: [grh_fin_heis_op_proj_on, grh_map_proj_on_eq_const, grh_data_inner_rho, grh_conj_model_inner]
uses_definitions: [grh_data_inner, grh_proj_on, grh_weil_data, grh_space_2, grh_fin_heis_op, grh_semichar, grh_space_u3f1, grh_fin_vec_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.dataInner_projOn"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "126-129"
  statement_hash: "7591f39c7ac7"
  proof_hash: "ba987f7be0ef"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{-1,1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at each finite place, where $`J_{\mathbb A}`$ is the adelic image of $`J`$.

Let $`S`$ be any subset of the finite places of $`E`$. Write $`P^S_V`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md), the strong average of the operators $`\varrho_f(e_{S\cup\overline S}y)`$ over the standard lattice $`\widehat{\mathcal O}_E^{\,n}`$ with its normalized Haar measure, where $`\varrho_f`$ is the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md). Here $`\overline S`$ is the set of conjugate places and $`e_{S\cup\overline S}`$ is the finite adelic idempotent with component $`1`$ on $`S\cup\overline S`$ and $`0`$ elsewhere.

On the adelic reproducing model $`\mathcal S(V)`$, write $`\langle\cdot,\cdot\rangle_V`$ for the [bounded sesquilinear form](../definitions/grh_data_inner.md), given by $`\langle u,v\rangle_V=\int_{\mathbb A_E^n}\overline{u(z)}v(z)\,d\mu(z)`$ for the project's vacuum measure $`\mu=\mu_{\mathbb A}`$. Then for every $`f,f'\in\mathcal S(V)`$,

```math
\langle P^S_V f,f'\rangle_V=\langle f,P^S_V f'\rangle_V.
```

## Proof

For any $`x\in\mathbb A_{E,f}^{\,n}`$, by definition of the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) we have $`\varrho_f(x)=\mathrm{sc}(x)\,\varrho_V(\lambda_f(x))`$, where $`\mathrm{sc}(x)`$ is the [semicharacter](../definitions/grh_semichar.md) and $`\varrho_V`$ is the [adelic Heisenberg operator](../definitions/grh_space_u3f1.md) evaluated at the [embedded finite vector](../definitions/grh_fin_vec_2.md) $`\lambda_f(x)\in\mathbb A_E^{\,n}`$. Because $`\mathrm{sc}(x)`$ is a value of the unit-circle additive character $`\psi_f`$, it satisfies $`|\mathrm{sc}(x)|=1`$ and hence $`\overline{\mathrm{sc}(x)}\,\mathrm{sc}(x)=1`$. Since $`\langle\cdot,\cdot\rangle_V`$ is conjugate-linear in its first variable and complex-linear in its second, [preservation of the pairing by Heisenberg operators](grh_data_inner_rho.md) gives

```math
\langle\varrho_f(x)w,\varrho_f(x)w'\rangle_V=\overline{\mathrm{sc}(x)}\,\mathrm{sc}(x)\,\langle\varrho_V(\lambda_f(x))w,\varrho_V(\lambda_f(x))w'\rangle_V=\langle w,w'\rangle_V
```

for all $`w,w'\in\mathcal S(V)`$.

Fix $`u,v\in\mathcal S(V)`$. For every $`y\in\widehat{\mathcal O}_E^{\,n}`$, put $`T_y=\varrho_f(e_{S\cup\overline S}y)`$. By [invariance of the finite Heisenberg average under lattice translations](grh_fin_heis_op_proj_on.md) we have $`T_y(P^S_Vu)=P^S_Vu`$, so the preservation identity above gives

```math
\langle P^S_Vu,T_yv\rangle_V=\langle T_y(P^S_Vu),T_yv\rangle_V=\langle P^S_Vu,v\rangle_V.
```

Because $`L=\langle P^S_Vu,\cdot\rangle_V\colon\mathcal S(V)\to\mathbb C`$ is a continuous complex-linear functional (by definition of the [bounded sesquilinear form](../definitions/grh_data_inner.md)) and $`L(T_yv)=\langle P^S_Vu,v\rangle_V`$ is independent of $`y\in\widehat{\mathcal O}_E^{\,n}`$, [averaging preserves a constant image](grh_map_proj_on_eq_const.md) yields $`\langle P^S_Vu,P^S_Vv\rangle_V=\langle P^S_Vu,v\rangle_V`$.

Applying this identity twice together with [conjugate symmetry of the vacuum model form](grh_conj_model_inner.md) (since $`\langle\cdot,\cdot\rangle_V`$ is the model sesquilinear form on $`\mathcal S(V)`$), we conclude that

```math
\langle P^S_Vf,f'\rangle_V=\langle P^S_Vf,P^S_Vf'\rangle_V=\overline{\langle P^S_Vf',P^S_Vf\rangle_V}=\overline{\langle P^S_Vf',f\rangle_V}=\langle f,P^S_Vf'\rangle_V.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L126-L129)

```lean
lemma dataInner_projOn : V.dataInner (V.projOn S f) f' = V.dataInner f (V.projOn S f') := by
  have k f f' := V.map_projOn_eq_const (S := S) _ fun _ ↦
    (V.finHeisOp_projOn · f ▸ V.dataInner_finHeisOp _ _ f')
  erw [← k, ← conj_modelInner, k, conj_modelInner]; rfl
```
