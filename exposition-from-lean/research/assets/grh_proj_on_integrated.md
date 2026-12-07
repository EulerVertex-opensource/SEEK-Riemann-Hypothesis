---
type: lemma
title: "Finite-place projection commutes with the integrated archimedean Heisenberg action"
status: draft
source:
  kind: note
depends_on: [grh_proj_on_u3f1, grh_map_integrated_eq_integral, grh_adelic_sum_real_eq_real_vec, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_proj_on, grh_integrated, grh_weil_data, grh_fin_heis_op, grh_adelic_heis, grh_vacuum_measure, grh_vacuum_fn, grh_real_heis, grh_real_vec_2, grh_rep_left, grh_rep_integrated, grh_adelic_sum, grh_heis_rep, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.projOn_integrated"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "83-84"
  statement_hash: "e282acde7e4b"
  proof_hash: "402b2acf7ded"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_\tau`$ inducing each infinite place $`\tau`$, and equip $`E`$ with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set and $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$. Let $`V`$ consist of a matrix $`J\in M_n(E)`$ and a point $`x\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x^*J_{\mathbb A_E}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Here $`J_{\mathbb A_E}`$ is obtained by applying the diagonal adelic embedding to each entry of $`J`$.

Write $`P^S_V`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md), the continuous complex-linear operator on $`\mathcal S(V)`$ defined by the strong average of $`\varrho_f(e_{S\cup\bar S}a)`$ over the standard lattice $`\widehat{\mathcal O}_E^{\,n}`$ with its normalized Haar measure, where $`\varrho_f`$ is the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md). Here $`\bar S`$ is the set of conjugates of places in $`S`$, and $`e_{S\cup\bar S}`$ is the finite adele equal to $`1`$ on $`S\cup\bar S`$ and $`0`$ elsewhere. The Banach space $`\mathcal S(V)`$ is the $`L^1`$ vacuum model for the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ with signs $`s`$, the [vacuum Haar measure](../definitions/grh_vacuum_measure.md) $`\mu_{\mathbb A}`$, and the [adelic vacuum function](../definitions/grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$.

Put $`T=V_E^\infty\times n`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$, and $`\varepsilon_{(\tau,i)}=s_i`$. Let $`\mathcal F`$ be the $`L^1`$ vacuum model on $`\mathbb C^T`$ for the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_\varepsilon`$ with signs $`\varepsilon`$, Gaussian vacuum $`e(z)=\exp(-\sum_{p\in T}|z_p|^2/2)`$, and measure $`\mu_\infty=\pi^{-|T|}`$ times Lebesgue measure. Thus its elements are integrable complex-valued functions $`v`$ satisfying $`v(z)=\int v(y)\beta_\infty(y,z)e(z-y)\,d\mu_\infty(y)`$ at every $`z`$, where $`\beta_\infty`$ is the bicharacter of $`\mathrm{Heis}_\varepsilon`$. Write $`I_V(v)`$ for the [integrated Archimedean Heisenberg action](../definitions/grh_integrated.md), the operator obtained by integrating the archimedean factor of the Heisenberg representation on $`\mathcal S(V)`$ against $`v`$ with respect to $`\mu_\infty`$.

For every subset $`S`$ of the finite places of $`E`$, every $`v\in\mathcal F`$, and every $`f\in\mathcal S(V)`$,
```math
P^S_V\bigl(I_V(v)f\bigr)
=I_V(v)(P^S_Vf).
```

## Proof

By definition of the [integrated Archimedean Heisenberg action](../definitions/grh_integrated.md), $`I_V(v)`$ is the [integrated form](../definitions/grh_rep_integrated.md) of the [left restriction](../definitions/grh_rep_left.md) $`\varrho_{V,\infty}`$ of the [adelic Heisenberg representation](../definitions/grh_heis_rep.md) $`\varrho_V`$ along the [orthogonal-sum decomposition](../definitions/grh_adelic_sum.md) $`\Sigma_s`$. For every $`y\in\mathbb C^T`$, the [archimedean restriction](grh_adelic_sum_real_eq_real_vec.md) of $`\Sigma_s`$ gives $`\Sigma_s(y,0)=\lambda_\infty(y)`$, where $`\lambda_\infty`$ is the [archimedean scaling map](../definitions/grh_real_vec_2.md), so $`\varrho_{V,\infty}(y)=\varrho_V(\lambda_\infty(y))`$ and
```math
I_V(v)f=\int_{\mathbb C^T} v(y)\,\varrho_V\bigl(\lambda_\infty(y)\bigr)f\,d\mu_\infty(y).
```

Since $`T=V_E^\infty\times n`$ is finite, $`\mathbb C^T`$ is a second-countable topological abelian group with its Borel $`\sigma`$-algebra, and the Gaussian $`e`$ is a vacuum for $`(\mathrm{Heis}_\varepsilon,\mu_\infty)`$ as part of the [orthogonal-sum decomposition](../definitions/grh_adelic_sum.md). Moreover $`\mathcal S(V)`$ is a complex Banach space by [completeness of the vacuum model, part 1](grh_weil_model_complete_schwartz_bruhat.md), and $`P^S_V\colon\mathcal S(V)\to\mathcal S(V)`$ is continuous and complex-linear by definition of the [finite-place averaging operator](../definitions/grh_proj_on.md). Applying [the commutation of continuous linear maps with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) to $`P^S_V`$ and the representation $`\varrho_{V,\infty}`$ therefore yields
```math
P^S_V\bigl(I_V(v)f\bigr)
=\int_{\mathbb C^T} v(y)\,P^S_V\bigl(\varrho_V(\lambda_\infty(y))f\bigr)\,d\mu_\infty(y).
```

For every $`y\in\mathbb C^T`$ and every $`i\in n`$, the $`i`$th coordinate of $`\lambda_\infty(y)`$ has zero finite component by definition of $`\lambda_\infty`$, so its component at every finite place $`w\in S\cup\bar S`$ is zero. Since $`V`$ is a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$, and $`s`$, [commutation of the finite-place projection with Heisenberg operators vanishing](grh_proj_on_u3f1.md) on $`S\cup\bar S`$ applies to $`\lambda_\infty(y)`$ and gives
```math
P^S_V\bigl(\varrho_V(\lambda_\infty(y))f\bigr)
=\varrho_V\bigl(\lambda_\infty(y)\bigr)(P^S_Vf)
=\varrho_{V,\infty}(y)(P^S_Vf).
```
Substituting this into the integral and using the definition of $`I_V(v)(P^S_Vf)`$ gives
```math
P^S_V\bigl(I_V(v)f\bigr)
=\int_{\mathbb C^T} v(y)\,\varrho_{V,\infty}(y)(P^S_Vf)\,d\mu_\infty(y)
=I_V(v)(P^S_Vf).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L83-L84)

```lean
@[simp] lemma projOn_integrated : V.projOn S (V.integrated v f) =
  V.integrated v (V.projOn S f) := by apply map_integrated; bound
```
