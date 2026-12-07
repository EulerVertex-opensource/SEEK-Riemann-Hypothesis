---
type: lemma
title: "Applying a continuous linear map to the finite Heisenberg projection"
status: draft
source:
  kind: note
depends_on: [grh_continuous_psi0, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_fin_heis_op, grh_proj_on, grh_lattice_measure, grh_fin_vec_2, grh_semichar, grh_weil_data, grh_space_2, grh_std_lattice_2, grh_heis_rep, grh_std_lattice_psi0]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.map_projOn"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "73-77"
  statement_hash: "48e72459168e"
  proof_hash: "858a3e93f609"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$ be a sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^*Jx`$, with $`J`$ viewed adelically, is $`\mathrm{diag}(s)`$ at each infinite place and the identity at each finite place.

Let $`S`$ be any set of finite places of $`E`$, let $`Y`$ be a complex Banach space, and let $`L:\mathcal S(V)\to Y`$ be continuous and complex-linear, where $`\mathcal S(V)`$ is the Banach space of the adelic Heisenberg model. Write $`A=\mathbb A_{E,f}^n`$, $`\widehat{\mathcal O}_E^{\,n}\subseteq A`$ for the [standard lattice](../definitions/grh_std_lattice_2.md) of integral finite adelic vectors, and $`\mu_f`$ for the [additive Haar measure](../definitions/grh_lattice_measure.md) on $`A`$ normalized by $`\mu_f(\widehat{\mathcal O}_E^{\,n})=1`$. Let $`e_S`$ be the finite adele that is $`1`$ on the conjugation closure $`S\cup\overline S`$ and $`0`$ elsewhere, acting coordinatewise on $`A`$. Write $`\varrho_f(z)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) at $`z\in A`$ and $`P^S_V`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md).

For $`f\in\mathcal S(V)`$ and any function $`F:A\to Y`$, suppose that $`L(\varrho_f(e_Sy)f)=F(y)`$ for every $`y\in \widehat{\mathcal O}_E^{\,n}`$. Then

```math
L(P^S_V f)=\int_{\widehat{\mathcal O}_E^{\,n}} F(y)\,d\mu_f(y).
```

The integral is the Bochner integral with respect to the restriction of $`\mu_f`$ to $`\widehat{\mathcal O}_E^{\,n}`$.

## Proof

Fix any $`g\in\mathcal S(V)`$. By definition of the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md),

```math
\varrho_f(z)g=\mathrm{sc}(z)\,\varrho_V(\lambda_f(z))g\qquad(z\in A),
```

where $`\alpha\in\mathbb A_{E,f}^\times`$ and $`j\in E`$ come from $`\mathcal W_E`$, $`c_0=(1-j^{-1})/2`$ is viewed diagonally in $`\mathbb A_{E,f}`$, $`\lambda_f\colon A\to\mathbb A_E^n`$ is the [scaled finite-adelic embedding](../definitions/grh_fin_vec_2.md) $`\lambda_f(z)_i=(0,\alpha z_i)`$, $`\mathrm{sc}(z)=\psi_0\bigl(\frac{c_0}{2}\sum_{i\in n}\overline{z_i}z_i\bigr)`$ is the [semicharacter](../definitions/grh_semichar.md) formed from the [shifted additive character](../definitions/grh_std_lattice_psi0.md) $`\psi_0`$, and $`\varrho_V`$ is the [adelic Heisenberg representation](../definitions/grh_heis_rep.md). Coordinatewise multiplication $`y\mapsto e_Sy`$ is continuous on $`A`$, and $`\lambda_f`$ is continuous from $`A`$ to $`\mathbb A_E^n`$. Conjugation on $`\mathbb A_{E,f}`$ is continuous, as for each finite place $`w`$ of $`E`$ it acts by a continuous isomorphism between conjugate local completions carrying $`\mathcal O_{\bar w}`$ onto $`\mathcal O_w`$; combining this with continuity of the ring operations, finite sums, and $`\psi_0`$ by [continuity of the shifted additive character](grh_continuous_psi0.md) shows that $`z\mapsto\mathrm{sc}(z)`$ is continuous. Since the [adelic Heisenberg representation](../definitions/grh_heis_rep.md) is jointly continuous, $`y\mapsto\varrho_V(\lambda_f(e_Sy))g`$ is continuous, and hence $`y\mapsto\varrho_f(e_Sy)g`$ is continuous on $`A`$.

The [standard lattice](../definitions/grh_std_lattice_2.md) $`\widehat{\mathcal O}_E^{\,n}`$ is compact and open in $`A`$ (being the finite product of the compact open subring $`\widehat{\mathcal O}_E`$), hence Borel measurable, and the [additive Haar measure](../definitions/grh_lattice_measure.md) $`\mu_f`$ satisfies $`\mu_f(\widehat{\mathcal O}_E^{\,n})=1`$. Since $`\mathcal S(V)`$ is a Banach space by [completeness of the vacuum model, part 1](grh_weil_model_complete_schwartz_bruhat.md), every continuous map $`A\to\mathcal S(V)`$ is Bochner integrable over the compact set $`\widehat{\mathcal O}_E^{\,n}`$ of finite measure. Thus the map $`T\colon\mathcal S(V)\to\mathcal S(V)`$ defined by

```math
Tg=\int_{\widehat{\mathcal O}_E^{\,n}}\varrho_f(e_Sy)g\,d\mu_f(y)
```

has a Bochner-integrable integrand for every $`g\in\mathcal S(V)`$. Because each operator $`\varrho_f(e_Sy)`$ is complex-linear, linearity of the Bochner integral implies that $`T`$ is complex-linear. Moreover, for every $`y\in A`$ and $`g\in\mathcal S(V)`$, the character value $`\mathrm{sc}(e_Sy)`$ lies on the unit circle, so $`|\mathrm{sc}(e_Sy)|=1`$, and $`\varrho_V(\lambda_f(e_Sy))`$ preserves the $`L^1`$ norm on $`\mathcal S(V)`$; hence $`\|\varrho_f(e_Sy)g\|=\|g\|`$. By the norm inequality for the Bochner integral and the normalization $`\mu_f(\widehat{\mathcal O}_E^{\,n})=1`$,

```math
\|Tg\|\le\int_{\widehat{\mathcal O}_E^{\,n}}\|\varrho_f(e_Sy)g\|\,d\mu_f(y)=\mu_f(\widehat{\mathcal O}_E^{\,n})\|g\|=\|g\|,
```

so $`T`$ is a continuous complex-linear endomorphism of $`\mathcal S(V)`$. By the chosen-section definition of the [finite-place averaging operator](../definitions/grh_proj_on.md), $`P^S_V`$ therefore equals $`T`$, and in particular

```math
P^S_Vf=\int_{\widehat{\mathcal O}_E^{\,n}}\varrho_f(e_Sy)f\,d\mu_f(y).
```

Finally, since $`L\colon\mathcal S(V)\to Y`$ is a continuous complex-linear map between complex Banach spaces and $`y\mapsto\varrho_f(e_Sy)f`$ is Bochner integrable over $`\widehat{\mathcal O}_E^{\,n}`$, $`L`$ commutes with the Bochner integral:

```math
L(P^S_Vf)=\int_{\widehat{\mathcal O}_E^{\,n}}L(\varrho_f(e_Sy)f)\,d\mu_f(y).
```

Because $`\widehat{\mathcal O}_E^{\,n}`$ is Borel measurable and $`L(\varrho_f(e_Sy)f)=F(y)`$ for every $`y\in\widehat{\mathcal O}_E^{\,n}`$, the two integrands agree everywhere on the domain of integration, and hence their Bochner integrals with respect to the restriction of $`\mu_f`$ to $`\widehat{\mathcal O}_E^{\,n}`$ coincide, giving

```math
L(P^S_Vf)=\int_{\widehat{\mathcal O}_E^{\,n}}F(y)\,d\mu_f(y).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L73-L77)

```lean
lemma map_projOn {f} {F : _ → _} (h : ∀ y ∈ stdLattice E n, L (V.finHeisOp (idem S.conjClosure • y)
  f) = F y := by tauto) : L (V.projOn S f) = ∫ y in stdLattice E n, F y ∂latticeMeasure E n := by
  erw [← setIntegral_congr_fun (by simp) h, strongIntegral_apply _ _ fun _ ↦ ?_,
    L.integral_comp_comm] <;>
    exact isCompact_stdLattice.integrableOn _ (by simp; fun_prop [finVec, semichar])
```
