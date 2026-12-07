---
type: lemma
title: "Factorization of the adelic vacuum projection"
status: draft
source:
  kind: note
depends_on: [grh_map_proj_on, grh_heis_rep_right_rho, grh_gap_integrated_eq_smul]
uses_definitions: [grh_data_inner, grh_vac_elem, grh_proj_real, grh_proj_on, grh_adelic_sum, grh_weil_data, grh_space_2, grh_adelic_heis, grh_vacuum_measure, grh_vacuum_fn, grh_fin_heis_op, grh_lattice_measure, grh_real_measure, grh_fin_vac, grh_integrated, grh_semichar, grh_fin_vec_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.dataInner_vacElem_smul_vacElem"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "100-104"
  statement_hash: "2200dd912edc"
  proof_hash: "c8e77ec519cd"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an adelic invertible matrix $`g`$ for which $`g^*J_{\mathbb A}g`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$.

Write $`W=\mathbb A_E^n`$, let $`\beta`$ be the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, and let $`\mu=\mu_{\mathbb A}`$ be the [vacuum Haar measure](../definitions/grh_vacuum_measure.md) and $`\varphi^\circ_{\mathbb A}`$ the [adelic vacuum function](../definitions/grh_vacuum_fn.md). The Banach space $`\mathcal S(V)`$ consists of the $`\mu`$-integrable complex-valued functions $`h`$ on $`W`$ satisfying

```math
h(x)=\int_W h(y)\beta(y,x)\varphi^\circ_{\mathbb A}(x-y)\,d\mu(y)\qquad(x\in W),
```

with the $`L^1`$ norm. Write $`\varphi^\circ_V\in\mathcal S(V)`$ for the [vacuum vector](../definitions/grh_vac_elem.md), represented by $`\varphi^\circ_{\mathbb A}`$, and set $`\langle h,k\rangle_V=\int_W\overline{h(x)}k(x)\,d\mu(x)`$, conjugate-linear in the first variable. Let $`P^\infty_V`$ denote the [real vacuum projection](../definitions/grh_proj_real.md), the Gaussian-weighted Heisenberg average in the archimedean Fock coordinates, and let $`P^{\Sigma_f}_V`$ denote the [finite-place averaging operator](../definitions/grh_proj_on.md) for the set $`\Sigma_f`$ of all finite places, the average of the [finite Heisenberg operators](../definitions/grh_fin_heis_op.md) $`\varrho_f`$ over the standard lattice $`\widehat{\mathcal O}_E^n`$ with its normalized Haar measure. Then every $`f\in\mathcal S(V)`$ satisfies the following identity in $`\mathcal S(V)`$:

```math
\langle\varphi^\circ_V,f\rangle_V\,\varphi^\circ_V=P^\infty_V\bigl(P^{\Sigma_f}_Vf\bigr).
```

## Proof

Let $`A=\mathbb C^{V_E^\infty\times n}`$ and $`F=\mathbb A_{E,f}^n`$. Write $`\Sigma_s\colon A\times F\to W`$ for the isomorphism of [orthogonal-sum coordinates](../definitions/grh_adelic_sum.md). Let $`\varrho_V`$ be the adelic Heisenberg representation on $`\mathcal S(V)`$ and put $`R_\infty(u)=\varrho_V(\Sigma_s(u,0))`$ and $`R_{\mathrm{fin}}(y)=\varrho_V(\Sigma_s(0,y))`$. Denote integration against the archimedean and finite representations by $`\mathcal I_\infty`$ and $`\mathcal I_f`$, respectively. Thus $`\mathcal I_f(b)h=\int_F b(y)R_{\mathrm{fin}}(y)h\,d\mu_f(y)`$, where $`\mu_f`$ is the [Haar measure normalized by the standard lattice](../definitions/grh_lattice_measure.md), and the archimedean integral uses the [scaled Lebesgue measure](../definitions/grh_real_measure.md) $`\mu_{V_E^\infty\times n}`$, namely Lebesgue measure on $`A`$ multiplied by $`\pi^{-|V_E^\infty\times n|}`$. Write $`\varphi^\circ_\infty(u)=\exp(-\sum_{w,i}|u_{w,i}|^2/2)`$ and $`\varphi^\circ_f`$ for the [finite vacuum function](../definitions/grh_fin_vac.md), the two factor vacua.

Since $`\langle\cdot,\cdot\rangle_V`$ is the model sesquilinear form, the evaluation identity for the vacuum element gives $`\langle\varphi^\circ_V,f\rangle_V=f(0)`$. [The integrated adelic representation applied to the vacuum acts](grh_gap_integrated_eq_smul.md) by $`\varrho_V^{\mathrm{int}}(\varphi^\circ_V)f=f(0)\,\varphi^\circ_V`$. The orthogonal-sum identity for vacuum vectors identifies $`\varphi^\circ_V`$ with the external product $`\varphi^\circ_\infty\boxtimes\varphi^\circ_f`$ of the two factor vacuum vectors. Applying the factorization of the integrated Heisenberg action on an orthogonal sum therefore gives

```math
\langle\varphi^\circ_V,f\rangle_V\,\varphi^\circ_V
=\mathcal I_\infty(\varphi^\circ_\infty)\bigl(\mathcal I_f(\varphi^\circ_f)f\bigr).
```

In this specialization, the integral factorization follows from the defining identities of the orthogonal-sum decomposition. The vacuum pulls back to $`\varphi^\circ_\infty(u)\varphi^\circ_f(y)`$, and $`\mu`$ is the pushforward of the product of the two factor measures under $`\Sigma_s`$. The formula for the underlying isomorphism is independent of the signs, so it is also the isomorphism used in the definition of $`\mu_{\mathbb A}`$. The bicharacter between $`\Sigma_s(u,0)`$ and $`\Sigma_s(0,y)`$ is $`1`$, by the product formula for $`\beta`$ and multiplicativity in each variable. The representation law then gives $`\varrho_V(\Sigma_s(u,y))=R_\infty(u)R_{\mathrm{fin}}(y)`$. The product integrand is continuous and its norm is bounded by $`|\varphi^\circ_\infty(u)||\varphi^\circ_f(y)|\,\|f\|`$, which is integrable because both vacua are integrable. Fubini's theorem for Bochner integrals and bounded linearity of each $`R_\infty(u)`$ give the displayed order of integration. By the definitions of the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md) $`I_V`$ and of $`P^\infty_V`$, $`\mathcal I_\infty(\varphi^\circ_\infty)=I_V(\varphi^\circ_\infty)=P^\infty_V`$.

Let $`K=\widehat{\mathcal O}_E^n`$ and let $`\mathrm{sc}(y)`$ be the [semicharacter](../definitions/grh_semichar.md). The finite vacuum is $`\varphi^\circ_f=\mathbf 1_K\mathrm{sc}`$. The [finite component of the adelic Heisenberg representation](grh_heis_rep_right_rho.md) gives $`R_{\mathrm{fin}}(y)=\varrho_V(\lambda_f(y))`$, where the [finite-place vector](../definitions/grh_fin_vec_2.md) $`\lambda_f(y)`$ has zero archimedean part and finite part $`\alpha y`$ for the idele $`\alpha`$ in the Weil data. Hence

```math
\mathcal I_f(\varphi^\circ_f)f
=\int_K \mathrm{sc}(y)\varrho_V(\lambda_f(y))f\,d\mu_f(y)
=\int_K \varrho_f(y)f\,d\mu_f(y).
```

The first equality uses the indicator identity for the restricted integral, and the second is the definition of $`\varrho_f`$. The set of all finite places is closed under conjugation and its adelic idempotent is $`1`$. Thus [applying a continuous linear map to the finite Heisenberg projection](grh_map_proj_on.md), with the identity map on $`\mathcal S(V)`$, identifies the last integral with $`P^{\Sigma_f}_Vf`$. Substitution into the factorization proves the result.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L100-L104)

```lean
/-- For f in 𝒮(V), ⟨vac, f⟩vac = P^∞P^all f, where P^∞ = `Space.projReal` is the projection on
real vacua and P^all is `Space.projOn` for the set of all finite places. -/
lemma dataInner_vacElem_smul_vacElem : V.dataInner V.vacElem f • V.vacElem =
  V.projReal (V.projOn univ f) := by
  erw [modelInner_vacElem, ← integrated_eq_smul, vacElem, ← (adelicSum ..).tmul_vacElem,
    integrated_tmul, map_projOn, map_integrated_eq_integral]
  simp [← integral_indicator, indicator_smul_left, ← heisRep_right_rho]; rfl
```
