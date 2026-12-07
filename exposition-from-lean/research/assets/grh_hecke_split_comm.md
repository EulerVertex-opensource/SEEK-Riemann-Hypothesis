---
type: lemma
title: "Commutativity of split-place Hecke operators on spherical vectors"
status: draft
source:
  kind: note
depends_on: [lib_spherical_hecke_algebra_commutative]
uses_definitions: [grh_hecke_split]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "heckeSplit_comm"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "93-99"
  statement_hash: "af248522227f"
  proof_hash: "88439597e92d"
---

## Statement

Let $`N`$ be a finite index set, $`A`$ a commutative ring, $`W`$ an $`A`$-module, and $`E`$ a CM number field. Let $`G_f`$ be the group of matrices $`g`$ in $`\mathrm{GL}_N(\mathbb A_{E,f})`$ satisfying $`g^*g=1`$, where $`*`$ is conjugate transpose. Let $`K_0=G_f\cap\mathrm{GL}_N(\widehat{\mathcal O}_E)`$, where $`\widehat{\mathcal O}_E`$ is the ring of finite adeles integral at every finite place. For a finite place $`x`$, write $`\bar x`$ for its conjugate and let $`K_x`$ be the subgroup of $`K_0`$ whose components away from $`\{x,\bar x\}`$ are the identity.

Let $`w,u`$ be finite places of $`E`$, let $`\pi`$ be an $`A`$-linear representation of $`G_f`$ on $`W`$, and let $`v\in W`$. Assume $`\bar w\ne w`$ and $`\bar u\ne u`$. For a split place $`x`$, let $`E_x`$ be the completion, $`\mathcal O_x`$ its ring of integers, and $`U_x=\mathrm{GL}_N(\mathcal O_x)`$. Write $`\iota_x`$ for the split-place embedding from $`\mathrm{GL}_N(E_x)`$ to $`G_f`$ that sends $`g`$ to the unitary element with component $`g`$ at $`x`$ and identity components away from $`\{x,\bar x\}`$. For $`k\in\mathbb N`$, let $`f_{x,k}`$ be the $`A`$-valued indicator of the set of $`g\in\mathrm{GL}_N(E_x)`$ for which both $`g`$ and $`\varpi_x g^{-1}`$ have entries in $`\mathcal O_x`$ and $`\mathrm{ord}_x(\det g)=k`$. Here $`\varpi_x`$ is a uniformizer and $`\mathrm{ord}_x(\varpi_x)=1`$. The operator $`T_{x,k}`$ is the sum of $`f_{x,k}(g)\pi(\iota_x(g))`$ over the chosen representatives $`g`$ of the cosets $`gU_x`$. Only finitely many coefficients are nonzero by bi-invariance and finite coset support of the basic double coset indicator.

For every $`i,j\in\mathbb N`$, if $`v`$ is fixed by every element of $`K_w`$ and by every element of $`K_u`$, then

```math
T_{w,i}(T_{u,j}v)=T_{u,j}(T_{w,i}v).
```

## Proof

By the [commutativity of the spherical Hecke algebra](../library/satake_spherical_functions/assets/lib_spherical_hecke_algebra_commutative.md) of $`\mathrm{GL}_N(E_w)`$ when $`u\in\{w,\bar w\}`$, and trivially otherwise. The cited result is a statement about complex-valued functions on one group $`\mathrm{GL}_N(E_x)`$, while here the operators act on an $`A`$-module through the split-place embeddings and may sit at different places; we reduce to it as follows. If $`N`$ is empty, all groups involved are trivial and there is nothing to prove, so assume $`N`$ nonempty. We distinguish three cases.

If $`u\notin\{w,\bar w\}`$, then also $`\bar u\notin\{w,\bar w\}`$. Each $`\iota_u(g)`$ has identity components at $`w`$ and $`\bar w`$, so it commutes with every element of $`G_f`$ whose components outside $`\{w,\bar w\}`$ are the identity. By bi-invariance and finite coset support of the indicator, $`T_{u,j}`$ is a finite sum of operators $`\pi(\iota_u(g))`$, so it commutes with $`\pi(h)`$ for every such $`h`$. Then compatibility of $`T_{w,i}`$ with maps commuting with the local action, applied to $`L=T_{u,j}`$, gives the claim.

For $`u\in\{w,\bar w\}`$ we use the following standard fact. Let $`G=\mathrm{GL}_N(E_w)`$, $`K=\mathrm{GL}_N(\mathcal O_w)`$ and $`\rho=\pi\circ\iota_w`$, and let $`f,f'\colon G\to A`$ be $`K`$-bi-invariant with finite coset support. Write $`T_f`$ and $`T_{f'}`$ for their coset-sum operators under $`\rho`$. For any $`\rho(K)`$-fixed vector $`y`$, the summands $`f'(h)\rho(h)y`$ are independent of the choice of representative of $`hK`$. Left multiplication by $`k\in K`$ permutes these cosets and preserves $`f'`$, so $`T_{f'}y`$ is again $`\rho(K)`$-fixed. In the double sum for $`T_f(T_{f'}y)`$, for each outer coset $`hK`$ reindex the inner cosets $`aK`$ by $`gK=haK`$. The coefficient of $`\rho(g)y`$ is then
```math
(f*f')(g)=\sum_{hK\in G/K}f(h)f'(h^{-1}g).
```
This is a finite sum by the coset support of $`f`$, and only finitely many product cosets can contribute, since for each chosen $`h`$ only the translate by $`h`$ of the finite coset support of $`f'`$ contributes. Thus $`T_f(T_{f'}y)=T_{f*f'}y`$. For indicators of double cosets $`D,D'`$, the complex-valued convolution is the nonnegative integer count of cosets $`hK`$ with $`h\in D`$ and $`h^{-1}g\in D'`$. Indeed, the integrand is constant on each $`hK`$, which has Haar volume $`1`$ for the normalized left Haar measure. The same count maps under $`\mathbb Z\to A`$ to the $`A`$-valued convolution. The complex indicators satisfy the hypotheses of the cited commutativity theorem because their double cosets are compact and their indicators are $`K`$-bi-invariant. The complex convolutions therefore agree in either order, so their integer counts and their images in $`A`$ agree. It follows that $`T_f(T_{f'}y)=T_{f'}(T_fy)`$ for the $`A`$-valued indicators.

Write $`D_{x,k}`$ for the set defining $`f_{x,k}`$. Let $`c_w\colon E_w\to E_{\bar w}`$ be CM conjugation on completions, applied entrywise to matrices, and put $`\theta(g)=c_w((g^{-1})^T)`$. The two components of the [split-place embedding](../definitions/grh_hecke_split.md) $`\iota_w(g)`$ at $`w`$ and $`\bar w`$ are $`g`$ and $`\theta(g)`$, respectively. CM conjugation preserves the normalized valuations, so if $`g\in K=U_w`$, then $`g`$, $`\theta(g)`$ and both inverses are integral at their respective places. This gives $`\iota_w(K)\subseteq K_w`$. Conversely, an element $`k`$ of $`K_w`$ has component $`k_w\in K`$ at $`w`$, component $`\theta(k_w)`$ at $`\bar w`$ by $`k^*k=1`$, and identity components elsewhere. Hence it is $`\iota_w(k_w)`$, so $`\iota_w(K)=K_w`$ and $`v`$ is $`\rho(K)`$-fixed.

If $`i>|N|`$ or $`j>|N|`$, the corresponding basic set is empty and the corresponding operator is zero. Otherwise, the basic sets are single double cosets of the respective local integral subgroups. Each such double coset is stable under left and right multiplication by its subgroup and compact as a product of translates of compact sets. It is a union of cosets of the open subgroup and hence has finite image in the discrete coset space. The same reasoning applies to $`D_{w,j}^{-1}`$, which is also a single $`K`$-double coset. If $`u=w`$, apply the convolution argument to $`f=\mathbf 1_{D_{w,i}}`$ and $`f'=\mathbf 1_{D_{w,j}}`$.

If $`u=\bar w`$, the subgroups $`K_w`$ and $`K_u`$ coincide. The map $`\theta`$ is a group isomorphism, since inversion and transpose both reverse products, with inverse $`h\mapsto c_w^{-1}((h^{-1})^T)`$. It carries $`U_w`$ onto $`U_{\bar w}`$ by preservation of integrality of a matrix and its inverse. It carries $`D_{w,j}^{-1}`$ onto $`D_{\bar w,j}`$ because entrywise conjugation and transpose preserve the two integrality conditions and the determinant valuation on $`g^{-1}`$, with $`c_w(\varpi_w)`$ a uniformizer at $`\bar w`$. Thus $`gU_w\mapsto\theta(g)U_{\bar w}`$ bijects the cosets inside these two sets. The components at $`w`$ and $`\bar w`$ give $`\iota_{\bar w}(\theta(g))=\iota_w(g)`$. For any $`K_w`$-fixed vector $`y`$, right multiplication by the respective integral subgroup leaves each summand unchanged, since both integral subgroups map into $`K_w=K_{\bar w}`$. We may therefore use the transported representatives to get $`T_{\bar w,j}y=T_{f'}y`$ with $`f'=\mathbf 1_{D_{w,j}^{-1}}`$. This identity applies to both $`v`$ and $`T_{w,i}v=T_fv`$, where $`f=\mathbf 1_{D_{w,i}}`$, since the latter is $`\rho(K)`$-fixed and $`\iota_w(K)=K_w`$. The convolution argument now gives $`T_{w,i}(T_{\bar w,j}v)=T_f(T_{f'}v)=T_{f'}(T_fv)=T_{\bar w,j}(T_{w,i}v)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L93-L99)

```lean
/-- For split places w and u and a vector v fixed by the maximal compact groups at w, w̄ and at
u, ū, the Hecke operators commute on v: T_{w,i} T_{u,j} v = T_{u,j} T_{w,i} v. -/
lemma heckeSplit_comm (hv' : v ∈ sphericalAt π u) : heckeSplit π hw i (heckeSplit π hu j v) =
  heckeSplit π hu j (heckeSplit π hw i v) := by
  obtain ⟨h, _ | rfl | rfl⟩ := (mem_sphericalAt_iff hw).1 hv, em' (w = u ∨ star w = u)
  exacts [map_heckeSplit _ _ _ (by simp_all), (isBiInvariant_basicDoubleCoset i).heckeFun_comm
    (isBiInvariant_basicDoubleCoset j) h, by simpa [↓heckeSplit_mem_levelSpace, heckeSplit_star, *]
    using! ((isBiInvariant_basicDoubleCoset i).heckeFun_comm ((isBiInvariant_basicDoubleCoset
    j).heckeFun_adjoint (0 : _ →ₗ[A] _ →ₗ[A] A) h (by simp) h).1 h)]
```
