---
type: lemma
title: "Open-subgroup invariance of finite-part vectors in the dual-pair Weil representation"
status: draft
source:
  kind: note
depends_on: [grh_on_hom_fin, grh_pair_weil_apply, grh_fin_heis_op_vac_elem, grh_omega_of_mem_kf, grh_is_locally_constant_rho_fin_vec, grh_map_proj_on]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_space_hom, grh_pair_weil, grh_pair_char, grh_kf, grh_space_finite_part, grh_proj_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_level_pairWeil"
  module: "Lib.Weil.DualPair.DatumLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/DatumLevel.lean"
  lines: "12-19"
  statement_hash: "15bc7302f733"
  proof_hash: "f12778ed79d1"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets with sign functions $`s\colon n\to\{\pm1\}`$ and $`s'\colon n'\to\{\pm1\}`$. Let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',s')`$, that is, Hermitian spaces with adelic frames in which the forms are $`\mathrm{diag}(s)`$ and $`\mathrm{diag}(s')`$ at each infinite place and the identity at the finite adeles. Let $`a,b`$ be continuous circle-valued characters of the norm-one adelic group of $`E`$, trivial on its rational points.

Put $`V=\mathrm{Hom}(S,T)`$, the [Hom space](../definitions/grh_space_hom.md), and let $`f\in\mathcal S(V)`$ belong to the finite part, the complex linear span of the translates of the vacuum under the finite Heisenberg operators. For an index set $`m`$, write $`G_f(E,m)=\{g\in\mathrm{GL}_m(\mathbb A_{E,f})\mid g^*g=1\}`$. There exist open subgroups $`K\le G_f(E,n)`$ and $`K'\le G_f(E,n')`$ such that for every $`k\in K`$ and every $`k'\in K'`$, the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{a,b}`$ on $`V`$ satisfies
```math
\omega_{a,b}\bigl((1,k),(1,k')\bigr)f=f.
```
Here $`(1,k)`$ and $`(1,k')`$ have identity archimedean components.

## Proof

For any finite index set $`m`$, the group $`G_f(E,m)`$ has a neighbourhood basis at $`1`$ consisting of open subgroups, namely the principal congruence subgroups of matrices in the [integral subgroup](../definitions/grh_kf.md) $`K_0(E,m)=G_f(E,m)\cap\mathrm{GL}_m(\widehat{\mathcal O}_E)`$ congruent to the identity modulo $`M\widehat{\mathcal O}_E`$ for positive integers $`M`$. Consequently, $`G_f(E,n)\times G_f(E,n')`$ has a neighbourhood basis at $`(1,1)`$ consisting of products $`K\times K'`$ of open subgroups.

Consider the circle-valued homomorphism
```math
\chi\colon G_f(E,n)\times G_f(E,n')\longrightarrow S^1,\qquad \chi(k,k')=a(\det(1,k'))\,b(\det(1,k))^{-1}.
```
This map is continuous, because the inclusion $`(k,k')\mapsto((1,k),(1,k'))`$, the matrix determinant (polynomial in the entries), the characters $`a`$ and $`b`$, and the group operations on $`S^1`$ are all continuous. Let $`A=\{z\in S^1:\mathrm{Re} z>0\}=\{e^{i\theta}:|\theta|<\pi/2\}`$, an open neighbourhood of $`1`$ in $`S^1`$. Since $`\chi(1,1)=1`$, the preimage $`\chi^{-1}(A)`$ is an open neighbourhood of $`(1,1)`$, so by the open-subgroup basis it contains a product of open subgroups $`K_1\times K_1'`$. For any $`x\in K_1\times K_1'`$, every integer power $`x^m`$ lies in $`K_1\times K_1'`$, whence $`\chi(x)^m=\chi(x^m)\in A`$ for all $`m\in\mathbb Z`$. No element $`e^{i\theta}\in A\setminus\{1\}`$ has all its positive powers in $`A`$ (taking $`m=\lceil(\pi/2)/|\theta|\rceil`$ gives $`\pi/2\le m|\theta|<\pi`$ and hence $`\mathrm{Re}(e^{im\theta})\le 0`$), so $`\chi(x)=1`$ for every $`x\in K_1\times K_1'`$.

Next, put $`N=n'\times n`$, the index set of $`V=\mathrm{Hom}(S,T)`$, and show that there is a neighbourhood $`U`$ of $`1`$ in $`G_f(E,N)`$ such that $`\omega_V(1,u)f=f`$ for all $`u\in U`$. By linearity of each $`\omega_V(1,u)`$ and closure of neighbourhoods under finite intersections, the vectors $`v\in\mathcal S(V)`$ with this property form a complex linear subspace of $`\mathcal S(V)`$. Since $`f`$ belongs to the [finite part](../definitions/grh_space_finite_part.md) $`\mathcal W_f(V)`$, the complex linear span of the translates $`\varrho_f(z)\varphi^\circ_V=\mathrm{sc}(z)\,\varrho_V(\lambda_f(z))\varphi^\circ_V`$ for $`z\in\mathbb A_{E,f}^N`$, it suffices to prove the claim for each generator $`\varrho_f(z)\varphi^\circ_V`$.

First, let $`S_{\mathrm{all}}`$ be the set of all finite places of $`E`$. For every $`y\in\widehat{\mathcal O}_E^{\,N}`$, [the standard finite adelic lattice fixes the vacuum under the finite Heisenberg operators](grh_fin_heis_op_vac_elem.md), so $`\varrho_f(y)\varphi^\circ_V=\varphi^\circ_V`$. Since $`S_{\mathrm{all}}`$ contains all finite places, the support idempotent $`e_{S_{\mathrm{all}}}`$ is $`1`$, so $`\varrho_f(e_{S_{\mathrm{all}}}y)\varphi^\circ_V=\varrho_f(y)\varphi^\circ_V=\varphi^\circ_V`$ for every $`y\in\widehat{\mathcal O}_E^{\,N}`$. Applying [applying a continuous linear map to the finite Heisenberg projection](grh_map_proj_on.md) with $`S=S_{\mathrm{all}}`$, $`Y=\mathcal S(V)`$, $`L=\mathrm{id}_{\mathcal S(V)}`$, $`f=\varphi^\circ_V`$, and the constant function $`F(y)=\varphi^\circ_V`$ shows that the [finite-place averaging operator](../definitions/grh_proj_on.md) satisfies $`P^{S_{\mathrm{all}}}_V\varphi^\circ_V=\int_{\widehat{\mathcal O}_E^{\,N}}\varphi^\circ_V\,d\mu_f(y)=\mu_f(\widehat{\mathcal O}_E^{\,N})\,\varphi^\circ_V=\varphi^\circ_V`$, since the additive Haar measure $`\mu_f`$ is normalized by $`\mu_f(\widehat{\mathcal O}_E^{\,N})=1`$. Since every $`u\in K_0(E,N)`$ vacuously satisfies $`u_w=1`$ at all finite places outside $`S_{\mathrm{all}}\cup\overline{S_{\mathrm{all}}}`$, [Weil invariance of projection-fixed vectors under supported lattice stabilizers](grh_omega_of_mem_kf.md) yields $`\omega_V(1,u)\varphi^\circ_V=\varphi^\circ_V`$ for all $`u\in K_0(E,N)`$. Moreover, $`K_0(E,N)`$ is an open neighbourhood of $`1`$ in $`G_f(E,N)`$, as $`\widehat{\mathcal O}_E`$ is open in $`\mathbb A_{E,f}`$ and matrix inversion is continuous.

Second, $`\varphi^\circ_V=\varrho_f(0)\varphi^\circ_V`$ lies in $`\mathcal W_f(V)`$, so by [local constancy of finite adelic Heisenberg orbits on the finite part](grh_is_locally_constant_rho_fin_vec.md), the map $`x\mapsto\varrho_V(\lambda_f(x))\varphi^\circ_V`$ on $`\mathbb A_{E,f}^N`$ is locally constant. Since matrix-vector multiplication $`u\mapsto uz`$ from $`G_f(E,N)`$ to $`\mathbb A_{E,f}^N`$ is continuous and sends $`1`$ to $`z`$, there is a neighbourhood $`U_z`$ of $`1`$ in $`G_f(E,N)`$ such that $`\varrho_V(\lambda_f(uz))\varphi^\circ_V=\varrho_V(\lambda_f(z))\varphi^\circ_V`$ for all $`u\in U_z`$. By the integral definition of $`\omega_V`$ and the invariance of the measure and bicharacter under $`(1,u)`$, the Weil representation intertwines the Heisenberg operators: $`\omega_V(1,u)\varrho_V(\lambda_f(z))=\varrho_V((1,u)\cdot\lambda_f(z))\omega_V(1,u)=\varrho_V(\lambda_f(uz))\omega_V(1,u)`$, where the last equality uses that $`\lambda_f(z)=(0,\alpha z)`$ has zero archimedean component and $`\alpha`$ is a scalar. Hence for every $`u\in U_z\cap K_0(E,N)`$,
```math
\omega_V(1,u)\bigl(\varrho_f(z)\varphi^\circ_V\bigr)
=\mathrm{sc}(z)\,\varrho_V\bigl(\lambda_f(uz)\bigr)\,\omega_V(1,u)\varphi^\circ_V
=\mathrm{sc}(z)\,\varrho_V\bigl(\lambda_f(z)\bigr)\varphi^\circ_V
=\varrho_f(z)\varphi^\circ_V.
```
As $`U_z\cap K_0(E,N)`$ is a neighbourhood of $`1`$ in $`G_f(E,N)`$, the span argument provides a neighbourhood $`U`$ of $`1`$ in $`G_f(E,N)`$ fixing $`f`$.

Finally, the homomorphism $`\rho_{\mathrm{Hom}}\colon G(E,s)\times G(E,s')\to G(E,s'\otimes s)`$ acts by $`(g,h)\mapsto h\otimes g^{-T}`$ and is therefore continuous; thus the map $`\phi\colon G_f(E,n)\times G_f(E,n')\to G_f(E,N)`$ taking $`(k,k')`$ to the finite component of $`\rho_{\mathrm{Hom}}((1,k),(1,k'))`$ is continuous with $`\phi(1,1)=1`$. Hence $`(K_1\times K_1')\cap\phi^{-1}(U)`$ is a neighbourhood of $`(1,1)`$ in $`G_f(E,n)\times G_f(E,n')`$, and by the open-subgroup basis it contains $`K\times K'`$ for some open subgroups $`K\le G_f(E,n)`$ and $`K'\le G_f(E,n')`$. For any $`k\in K`$ and $`k'\in K'`$, [the finite-input property of the Hom action](grh_on_hom_fin.md) gives $`\rho_{\mathrm{Hom}}((1,k),(1,k'))=(1,\phi(k,k'))`$, and [evaluation of the twisted Weil representation](grh_pair_weil_apply.md) yields
```math
\omega_{a,b}\bigl((1,k),(1,k')\bigr)f
=\chi(k,k')\,\omega_V\bigl(1,\phi(k,k')\bigr)f
=1\cdot f=f.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/DatumLevel.lean#L12-L19)

```lean
/-- Every f in the finite part of the data space of Hom(S,T) is fixed, under the representation
`pairWeil` with characters a, b, by K × K' for some open subgroups K, K' of the two finite
adelic unitary groups. -/
lemma exists_level_pairWeil {E n n' s s'} [Field E] [CMType E] [WeilData E] [Fintype n] [Fintype n']
    {S : Space E n s} {T : Space E n' s'} a b {f} (hf : f ∈ (S.hom T).finitePart) :
    ∃ K K' : OpenSubgroup _, ∀ᵉ (k ∈ K) (k' ∈ K'), pairWeil S T a b ((1, k), 1, k') f = f := by
  let j : _ →ₜ* G E s × G E s' := .prodMap (.inr ..) (.inr ..)
  peel NonarchimedeanGroup.prod_subset ((char_eventually_eq_one (.comp (.coprod (b⁻¹.1.1.comp G.det)
    (a.1.1.comp G.det)) j.1) (by simp [Function.comp_def]; fun_prop)).and
    ((G.continuous_onHom.comp j.2).snd.tendsto' _ _ (by simp) (Space.eventually_omega_eq_self hf)))
  simp_all [pairWeil_apply, pairChar, j, ← G.onHom_fin, Set.subset_def]
```
