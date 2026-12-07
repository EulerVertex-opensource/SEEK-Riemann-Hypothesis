---
type: definition
title: "Vacuum factor for an adapted splitting"
status: draft
depends_on: [grh_weil_data, grh_space_2, grh_splitting, grh_splitting_zero_term, grh_vacuum_fn]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "vacuumFactor"
  module: "Lib.Weil.DualPair.FourierCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/FourierCoefficient.lean"
  lines: "28-28"
  statement_hash: "ba78c9df39a9"
  proof_hash: "54153e8e5c30"
uses_definitions: [grh_frame_at, grh_vac_elem, grh_space_omega, grh_heis_rep]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and equip $`E`$ with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n_0,p`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`s_0:n_0\to\mathbb Z^\times`$ be sign functions, and let $`V`$ and $`V_0`$ be [Hermitian spaces with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_0,s_0)`$. Fix a [splitting](grh_splitting.md) $`D\in\mathrm{Spl}_p(V,V_0)`$ and an invertible matrix $`t\in\mathrm{GL}_p(\mathbb A_E)`$, and assume that $`D`$ is adapted at $`(1,t)`$, where $`1`$ is the identity of the adelic unitary group $`G(E,s)`$. This condition says that the block matrix $`(\,\tilde\ell\,(t^{-1})^*\mid \tilde k\,t\mid \tilde\iota\,)`$ has orthonormal columns at every infinite place and integral finite entries. Let $`X`$ and $`X_0`$ be the chosen adelic points of $`V`$ and $`V_0`$, and write $`M_{\mathbb A}`$ for the entrywise diagonal image of a rational matrix $`M`$ over $`E`$. The three blocks of the [adelic frame](grh_frame_at.md) use $`\tilde\ell=X^{-1}\ell_{\mathbb A}`$, $`\tilde k=X^{-1}k_{\mathbb A}`$, and $`\tilde\iota=X^{-1}i_{\mathbb A}X_0`$, where $`\ell,k,i`$ are the matrices of $`D`$ and $`*`$ denotes conjugate transpose.

Write $`\varphi^\circ_V`$ and $`\varphi^\circ_{V_0}`$ for the [vacuum elements](grh_vac_elem.md) of $`\mathcal S(V)`$ and $`\mathcal S(V_0)`$, respectively. Let $`\omega_V`$ and $`\varrho_V`$ denote the [adelic Weil representation](grh_space_omega.md) and the [Heisenberg representation](grh_heis_rep.md) on $`\mathcal S(V)`$. Write $`Z_D(x):\mathcal S(V)\to\mathcal S(V_0)`$ for the mixed-model operator $`Z_D\circ\varrho_V(\tilde\ell x)`$, where $`Z_D`$ is the [zero term along](grh_splitting_zero_term.md) $`D`$. Let $`\varphi^\circ_{\mathbb A}`$ be the [adelic vacuum function](grh_vacuum_fn.md) on $`\mathbb A_E^p`$. For $`y\in\mathbb A_E^p`$, the squared modulus used below is
```math
|\varphi^\circ_{\mathbb A}(y)|^2=
\begin{cases}
\displaystyle\exp\!\left(-2\pi\sum_{a\in p}\sum_{w\mid\infty}\mathrm{Im}(\Phi_w(j))\,|y_{a,w}|^2\right),
&\text{if }\alpha^{-1}y_{a,f}\in\widehat{\mathcal O}_E\text{ for every }a\in p,\\
0,&\text{otherwise}.
\end{cases}
```
Here $`j`$ and $`\alpha`$ are the parameters of the Weil datum, $`y_{a,w}`$ and $`y_{a,f}`$ are the infinite and finite components, and $`\widehat{\mathcal O}_E`$ is the ring of integral finite adeles. On this lattice the finite additive character has modulus one.

Since $`D`$ is adapted at $`(1,t)`$, [there is a constant](../assets/grh_gap_mixed_term_omega_vac_elem.md) $`c\ne0`$ such that, for every $`x\in\mathbb A_E^p`$, the identity in $`\mathcal S(V_0)`$
```math
Z_D(x)\bigl(\omega_V(1)\varphi^\circ_V\bigr)
=\bigl(c\,|\varphi^\circ_{\mathbb A}(t^*x)|^2\bigr)\,\varphi^\circ_{V_0}
```
holds, where the squared modulus is viewed as a complex scalar. We write $`c_D\in\mathbb C^\times`$ for the vacuum factor: a constant $`c`$ with these properties, chosen once and for all, viewed as a unit of $`\mathbb C`$, with inverse $`c_D^{-1}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/FourierCoefficient.lean#L28-L28)

```lean
/-- For an adapted splitting, the non-zero constant c by which the mixed model sends the vacuum
to c times a Gaussian factor times the vacuum of the smaller space. -/
noncomputable def vacuumFactor := Units.mk0 _ h.mixedTerm_omega_vacElem.choose_spec.1
```
