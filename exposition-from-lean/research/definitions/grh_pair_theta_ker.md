---
type: definition
title: "Theta kernel for a pair of adelic unitary groups"
status: draft
depends_on: [grh_theta_kernel, grh_u1d4ae, grh_space_hom, grh_pair_weil, grh_weil_data, grh_space_2, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_raw_theta, grh_space_rat_vectors, grh_signed_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairThetaKer"
  module: "Lib.Weil.DualPair.PairReal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairReal.lean"
  lines: "88-89"
  statement_hash: "529ed693448e"
  proof_hash: "69a60baad19f"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with fixed [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets, with sign functions $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$. Take [Hermitian spaces with a chosen adelic point](grh_space_2.md) $`S`$ for $`(E,n,s)`$ and $`T`$ for $`(E,n',s')`$. Each space consists of a matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ such that $`x^*J_{\mathbb A}x`$ is the diagonal matrix of its signs at every infinite place and the identity at the finite places. Here $`J_{\mathbb A}`$ is the image of $`J`$ under the diagonal adelic embedding. Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles of $`E`$, trivial on the diagonally embedded rational points.

Set $`V=\mathrm{Hom}(S,T)`$, the [Hom space](grh_space_hom.md), indexed by $`n'\times n`$, with signs $`r(i,j)=s'(i)s(j)`$, Gram matrix $`J_T\otimes(J_S^{-1})^{\mathsf T}`$, and adelic frame $`x_T\otimes(x_S^{-1})^{\mathsf T}`$. Put $`X=\mathcal S(V)`$, the [complex Banach model](grh_u1d4ae.md) of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,r}`$ with its $`L^1`$ norm. Its model functions are integrable complex-valued functions $`c`$ on $`W=\mathbb A_E^{n'\times n}`$ satisfying, for every $`z\in W`$,

```math
c(z)=\int_W c(y)\,\beta(y,z)\,\varphi^\circ_{\mathbb A}(z-y)\,d\mu_{\mathbb A}(y),
```

where $`\beta`$ is the bicharacter of $`\mathsf H_{\mathbb A,r}`$, $`\varphi^\circ_{\mathbb A}`$ is the [vacuum function](grh_vacuum_fn.md), and $`\mu_{\mathbb A}`$ is the [vacuum Haar measure](grh_vacuum_measure.md). Write $`G_s=G(E,s)`$ and $`G_{s'}=G(E,s')`$ for the standard adelic unitary groups, with diagonal sign form at the infinite places and identity form at the finite places. For $`U=S,T`$, write $`\Gamma_U=x_U^{-1}\mathrm U(J_U)(E)x_U`$ for the image of its rational unitary group in the corresponding standard group.

We write $`\mathcal K^{S,T}_{a,b}`$ for the element of the set $`\mathcal K^{S,T}(X)`$ of [theta kernels](grh_theta_kernel.md) with the following data and properties.

1. The representation is the monoid homomorphism $`\omega_{a,b}:G_s\times G_{s'}\to\mathcal L_{\mathbb C}(X,X)`$, the [determinant-twisted Weil representation](grh_pair_weil.md), with operator composition as multiplication, given by

   $`\displaystyle \omega_{a,b}(g,h)=a(\det h)\,b(\det g)^{-1}\,\omega_V(\rho_{\mathrm{Hom}}(g,h)).`$

   Here $`\omega_V`$ is the Weil representation of $`V`$, and the pair action $`\rho_{\mathrm{Hom}}(g,h)`$ acts on adelic $`n'\times n`$ matrices by $`Z\mapsto hZg^{-1}`$. The character values act as complex scalars.

2. The functional is the bounded complex-linear map $`\theta_V:X\to\mathbb C`$ given by

   $`\displaystyle \theta_V=\theta^{\mathrm{raw}}_V\circ\varrho_V(0),`$

   where $`\varrho_V(0)`$ is the identity Heisenberg operator and $`\theta^{\mathrm{raw}}_V`$ is the [raw theta functional](grh_raw_theta.md). If some $`u\in G(E,r)`$ carries every vector in the set $`R_V`$ of [rational vectors](grh_space_rat_vectors.md) of $`V`$ into the rational vectors $`R_{I_r}`$ of the [signed diagonal space](grh_signed_space.md) $`I_r`$, then $`\theta^{\mathrm{raw}}_V`$ is the chosen theta functional of that standard signed space composed with $`\omega_V(u)`$ for a chosen such $`u`$. Otherwise it is a chosen theta functional for $`V`$.

3. Joint continuity holds: $`((g,h),\phi)\mapsto\omega_{a,b}(g,h)\phi`$ is jointly continuous from $`(G_s\times G_{s'})\times X`$ to $`X`$. This follows directly from [joint continuity of the determinant-twisted Weil representation of a unitary pair](../assets/grh_continuous_pair_weil.md), whose hypotheses (a CM field $`E`$ with CM type and Weil data $`\mathcal W_E`$, pointed Hermitian spaces $`S,T`$, and automorphic characters $`a,b`$) hold by setup.

4. Rational invariance holds: for every $`\gamma\in\Gamma_S`$ and $`\gamma'\in\Gamma_T`$, and then for every $`g\in G_s`$, $`k\in G_{s'}`$, and $`\phi\in X`$,

   $`\displaystyle \theta_V\bigl(\omega_{a,b}(\gamma g,\gamma' k)\phi\bigr) =\theta_V\bigl(\omega_{a,b}(g,k)\phi\bigr).`$

   Indeed, in $`G_s\times G_{s'}`$ we have $`(\gamma g,\gamma' k)=(\gamma,\gamma')(g,k)`$, so by the monoid homomorphism property of $`\omega_{a,b}`$ (item 1), $`\omega_{a,b}(\gamma g,\gamma' k)\phi=\omega_{a,b}(\gamma,\gamma')f`$ where $`f=\omega_{a,b}(g,k)\phi\in X`$. For any $`F\in X`$, write $`\widetilde F(z)=\theta^{\mathrm{raw}}_V(\varrho_V(z)F)`$ ($`z\in W`$) for its attached evaluation function; since $`\varrho_V(0)`$ is the identity, $`\widetilde F(z)=\theta_V(\varrho_V(z)F)`$, and [the theta evaluation at zero](../assets/grh_space_theta_apply.md) gives $`\theta_V(F)=\widetilde F(0)`$. Applying the [pullback formula for the Weil representation at rational unitary points](../assets/grh_pair_weil_of_mem_gamma.md) (whose hypotheses hold for $`E`$, $`\mathcal W_E`$, $`S`$, $`T`$, $`a`$, $`b`$, $`\gamma\in\Gamma_S`$, and $`\gamma'\in\Gamma_T`$, and which in turn uses [invariance of the theta functional under rational unitary points](../assets/grh_theta_omega_rat_embed.md)) to $`f`$ at $`z=0\in W`$, and identifying $`\gamma,\gamma'`$ with their adelic matrices, gives

   $`\displaystyle \theta_V\bigl(\omega_{a,b}(\gamma g,\gamma' k)\phi\bigr) =\theta_V\bigl(\omega_{a,b}(\gamma,\gamma')f\bigr) =\widetilde{\omega_{a,b}(\gamma,\gamma')f}(0) =\widetilde f\bigl(((\gamma')^{-1}\otimes \gamma^{\mathsf T})0\bigr) =\widetilde f(0) =\theta_V(f) =\theta_V\bigl(\omega_{a,b}(g,k)\phi\bigr),`$

   because matrix–vector multiplication fixes $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairReal.lean#L88-L89)

```lean
/-- The theta kernel of the pair S, T with characters a, b: the representation ω_{a,b} on
𝒮(Hom(S,T)) and the theta functional of Hom(S,T), as a `ThetaKernel`. -/
@[simps] abbrev pairThetaKer : ThetaKernel (𝒮 (S.hom T)) S T :=
  ⟨pairWeil S T a b, θ _, by fun_prop, by simp_all [← Prod.mk_mul_mk, pairWeil_of_mem_Gamma]⟩
```
