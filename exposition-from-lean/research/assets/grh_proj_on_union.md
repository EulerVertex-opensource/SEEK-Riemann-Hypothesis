---
type: lemma
title: "Projection on a union of finite places"
status: draft
source:
  kind: note
depends_on: [grh_is_vacuum_ext, grh_data_inner_proj_on, grh_proj_real_vac_elem, grh_exists_rho_integrated_eq, grh_proj_on_integrated, grh_proj_on_vac_elem, grh_proj_on_fin_heis_op]
uses_definitions: [grh_proj_on, grh_weil_data, grh_space_2, grh_adelic_heis, grh_fin_heis_op, grh_fin_coord, grh_data_inner, grh_vac_elem, grh_space_u3f1, grh_integrated, grh_vac_vector, grh_proj_real]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.projOn_union"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "164-165"
  statement_hash: "5d1f1524b834"
  proof_hash: "2b53a5ee548d"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^*Jx`$, with $`J`$ embedded in the adeles, is $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place. Write $`\mathcal S(V)`$ for the adelic vacuum model of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, whose elements are complex-valued functions on $`\mathbb A_E^n`$.

For a set $`T`$ of finite places, write $`T\cup\overline T=T\cup\{w:\bar w\in T\}`$ for its conjugation closure, where $`\bar w`$ is the conjugate place. Let $`P^T_V`$ be the [finite-place averaging operator](../definitions/grh_proj_on.md), the continuous complex-linear operator on $`\mathcal S(V)`$ defined by the strong average of the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) $`\varrho_f`$ at $`e_{T\cup\overline T}z`$ over $`z\in\widehat{\mathcal O}_E^n`$. Here $`e_{T\cup\overline T}`$ is the finite adele with component $`1`$ on $`T\cup\overline T`$ and $`0`$ elsewhere, $`\widehat{\mathcal O}_E`$ is the ring of everywhere-integral finite adeles, and the Haar measure is normalized so that $`\widehat{\mathcal O}_E^n`$ has mass one. For all subsets $`S,S'`$ of the finite places of $`E`$ and every $`f\in\mathcal S(V)`$,

```math
P^{S\cup S'}_Vf=P^S_V(P^{S'}_Vf).
```

## Proof

We first establish the pointwise formula
```math
(P^T_Vg)(y)=\mathbf 1_{\Lambda_{T\cup\overline T}}(a)\,g(y)
```
for every subset $`T`$ of the finite places of $`E`$, every $`g\in\mathcal S(V)`$, and every $`y\in\mathbb A_E^n`$, where $`a=c_f(y)\in\mathbb A_{E,f}^n`$ are the [finite coordinates](../definitions/grh_fin_coord.md) of $`y`$ (with $`a_i=\alpha^{-1}(y_i)_f`$, $`\alpha`$ being the finite idele of $`\mathcal W_E`$) and $`\Lambda_U\subseteq\mathbb A_{E,f}^n`$ is the set of finite adelic vectors integral at every place of $`U`$.

Let $`\langle\cdot,\cdot\rangle_V`$ be the [bounded sesquilinear form](../definitions/grh_data_inner.md) on $`\mathcal S(V)`$, let $`\varphi^\circ_V\in\mathcal S(V)`$ be the [vacuum element](../definitions/grh_vac_elem.md), and let $`\varrho_V(y)`$ be the [adelic Heisenberg operator](../definitions/grh_space_u3f1.md). Write $`\beta`$ for the bicharacter of $`\mathsf H_{\mathbb A,s}`$, $`\varphi^\circ_{\mathbb A}`$ for the underlying vacuum function of $`\varphi^\circ_V`$, and $`\mu_{\mathbb A}`$ for the vacuum Haar measure of $`\mathcal S(V)`$. Since $`\beta`$ is multiplicative in each variable with $`\beta(u,u)=1`$ and $`|\beta(u,v)|=1`$, expanding $`\beta(y+z,y+z)=1`$ yields $`\beta(y,z)\beta(z,y)=1`$ and hence $`\overline{\beta(y,z)}=\beta(z,y)`$. Because $`\varphi^\circ_{\mathbb A}`$ is real-valued and even, the reproducing identity for any $`h\in\mathcal S(V)`$ gives
```math
\langle\varrho_V(y)\varphi^\circ_V,h\rangle_V
=\int_{\mathbb A_E^n}\overline{\beta(y,z)\,\varphi^\circ_{\mathbb A}(z-y)}\,h(z)\,d\mu_{\mathbb A}(z)
=\int_{\mathbb A_E^n}h(z)\,\beta(z,y)\,\varphi^\circ_{\mathbb A}(y-z)\,d\mu_{\mathbb A}(z)
=h(y).
```
Applying this to $`h=P^T_Vg`$ and using [self-adjointness of the finite-place averaging operator](grh_data_inner_proj_on.md) (for $`(E,\mathcal W_E,n,s,V)`$ and the subset $`T`$) gives
```math
(P^T_Vg)(y)=\langle\varrho_V(y)\varphi^\circ_V,P^T_Vg\rangle_V=\langle P^T_V(\varrho_V(y)\varphi^\circ_V),g\rangle_V.
```

Let $`I_V`$ be the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md), let $`\varphi^\circ_\varepsilon`$ be the [Gaussian vacuum vector](../definitions/grh_vac_vector.md) in the archimedean Fock space $`\mathcal F`$, and let $`P^\infty_V=I_V(\varphi^\circ_\varepsilon)`$ be the [real vacuum projection](../definitions/grh_proj_real.md). By [the real vacuum projection fixes the adelic vacuum](grh_proj_real_vac_elem.md), $`I_V(\varphi^\circ_\varepsilon)\varphi^\circ_V=P^\infty_V\varphi^\circ_V=\varphi^\circ_V`$. By [factorization of adelic Heisenberg translation on integrated vectors](grh_exists_rho_integrated_eq.md), applied to $`y\in\mathbb A_E^n`$ and $`\varphi^\circ_\varepsilon\in\mathcal F`$, there exists $`w\in\mathcal F`$ such that $`\varrho_V(y)I_V(\varphi^\circ_\varepsilon)u=I_V(w)(\varrho_f(a)u)`$ for all $`u\in\mathcal S(V)`$; taking $`u=\varphi^\circ_V`$ yields $`\varrho_V(y)\varphi^\circ_V=I_V(w)(\varrho_f(a)\varphi^\circ_V)`$. By [finite-place projection commutes with the integrated archimedean Heisenberg action](grh_proj_on_integrated.md),
```math
P^T_V(\varrho_V(y)\varphi^\circ_V)=I_V(w)\bigl(P^T_V(\varrho_f(a)\varphi^\circ_V)\bigr).
```
Since $`P^T_V\varphi^\circ_V=\varphi^\circ_V`$ by [the projection](grh_proj_on_vac_elem.md) $`P^S`$ fixes the vacuum vector (applied to $`T`$), the fixed-vector hypothesis of [projection of a finite Heisenberg translate of a fixed vector](grh_proj_on_fin_heis_op.md) holds for $`\varphi^\circ_V`$, yielding $`P^T_V(\varrho_f(a)\varphi^\circ_V)=\mathbf 1_{\Lambda_{T\cup\overline T}}(a)\,\varrho_f(a)\varphi^\circ_V`$. By complex-linearity of $`I_V(w)`$,
```math
P^T_V(\varrho_V(y)\varphi^\circ_V)
=\mathbf 1_{\Lambda_{T\cup\overline T}}(a)\,I_V(w)(\varrho_f(a)\varphi^\circ_V)
=\mathbf 1_{\Lambda_{T\cup\overline T}}(a)\,\varrho_V(y)\varphi^\circ_V.
```
Substituting this into $`\langle P^T_V(\varrho_V(y)\varphi^\circ_V),g\rangle_V`$, using conjugate-linearity of $`\langle\cdot,\cdot\rangle_V`$ in its first argument together with $`\overline{\mathbf 1_{\Lambda_{T\cup\overline T}}(a)}=\mathbf 1_{\Lambda_{T\cup\overline T}}(a)\in\{0,1\}`$, and applying $`\langle\varrho_V(y)\varphi^\circ_V,g\rangle_V=g(y)`$ again yields $`(P^T_Vg)(y)=\mathbf 1_{\Lambda_{T\cup\overline T}}(a)\,g(y)`$.

Now let $`S,S'`$ be subsets of the finite places of $`E`$, let $`f\in\mathcal S(V)`$, and fix $`y\in\mathbb A_E^n`$ with finite coordinates $`a=c_f(y)`$. Write $`U=S\cup\overline S`$ and $`U'=S'\cup\overline{S'}`$. The conjugation closure of $`S\cup S'`$ is $`(S\cup S')\cup\{w:\bar w\in S\cup S'\}=U\cup U'`$, and a vector in $`\mathbb A_{E,f}^n`$ is integral at every place of $`U\cup U'`$ if and only if it is integral at every place of $`U`$ and every place of $`U'`$, so $`\Lambda_{U\cup U'}=\Lambda_U\cap\Lambda_{U'}`$ and hence $`\mathbf 1_{\Lambda_{U\cup U'}}(a)=\mathbf 1_{\Lambda_U}(a)\,\mathbf 1_{\Lambda_{U'}}(a)`$. Applying the pointwise formula once to $`S\cup S'`$ and twice to $`S`$ and $`S'`$ gives
```math
(P^{S\cup S'}_Vf)(y)
=\mathbf 1_{\Lambda_{U\cup U'}}(a)\,f(y)
=\mathbf 1_{\Lambda_U}(a)\,\mathbf 1_{\Lambda_{U'}}(a)\,f(y)
=\mathbf 1_{\Lambda_U}(a)\,(P^{S'}_Vf)(y)
=\bigl(P^S_V(P^{S'}_Vf)\bigr)(y).
```
Since $`y\in\mathbb A_E^n`$ was arbitrary, $`P^{S\cup S'}_Vf`$ and $`P^S_V(P^{S'}_Vf)`$ agree pointwise, so $`P^{S\cup S'}_Vf=P^S_V(P^{S'}_Vf)`$ in $`\mathcal S(V)`$ by [pointwise extensionality of the vacuum model](grh_is_vacuum_ext.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L164-L165)

```lean
lemma projOn_union {S'} f : V.projOn (S ∪ S') f = V.projOn S (V.projOn S' f) :=
  IsVacuum.ext (by simp [projOn_val]; grind)
```
