---
type: definition
title: "Theta kernel term attached to a rational matrix and a source splitting"
status: draft
depends_on: [grh_to_adele_2, grh_pair_weil, grh_weil_data, grh_space_2, grh_std_form_2, grh_splitting, grh_space_hom, grh_u1d4ae, grh_splitting_zero_term, grh_space_theta, grh_raw_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.Splitting.thetaTerm"
  module: "Lib.Weil.DualPair.FourierCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/FourierCoefficient.lean"
  lines: "80-81"
  statement_hash: "9e33d706115a"
  proof_hash: "e96734b1abba"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place inducing that place, and equip $`E`$ with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, and write $`M_{\mathbb A}=\iota(M)`$ for the matrix obtained from an $`E`$-matrix $`M`$ by the [diagonal adelic embedding](grh_to_adele_2.md) $`\iota`$, using the chosen embeddings at infinity.

Let $`n,n',n_0,p`$ be finite index sets, and let $`s,s',s_0`$ be sign vectors on $`n,n',n_0`$, respectively, with values in $`\mathbb Z^\times=\{\pm1\}`$. Let $`S,S_0`$ be [pointed Hermitian spaces](grh_space_2.md) on $`(n,s)`$ and $`(n_0,s_0)`$. Such a space $`V`$ consists of a rational Gram matrix $`J_V`$ and an invertible adelic frame $`x_V`$ satisfying $`x_V^*(J_V)_{\mathbb A}x_V=J_{s_V,\mathbb A}`$, where $`s_V`$ is the sign vector of $`V`$ and the [standard form](grh_std_form_2.md) $`J_{s_V,\mathbb A}`$ is the diagonal sign matrix at every infinite place and the identity at the finite places. Here $`*`$ denotes conjugate transpose. Take a [splitting](grh_splitting.md) $`D=(k,l,i)`$ of $`S`$ over $`S_0`$ indexed by $`p`$. Its matrices are $`k,l\in\mathrm{Mat}_{n\times p}(E)`$ and $`i\in\mathrm{Mat}_{n\times n_0}(E)`$, with

```math
k^*J_Sk=l^*J_Sl=0,\qquad l^*J_Sk=1_p,\qquad i^*J_Si=J_{S_0},\qquad i^*J_Sk=i^*J_Sl=0,\qquad |n|=|n_0|+2|p|.
```

Next take a pointed Hermitian space $`T`$ on $`(n',s')`$. Put $`H=\mathrm{Hom}(S,T)`$ and $`H_0=\mathrm{Hom}(S_0,T)`$, the [Hermitian Hom spaces](grh_space_hom.md). For $`H`$ the Gram matrix is $`J_T\otimes J_S^{-\mathsf T}`$, the adelic frame is $`x_T\otimes x_S^{-\mathsf T}`$, and the sign at $`(r,j)\in n'\times n`$ is $`s'(r)s(j)`$. The same construction with $`S_0`$ gives $`H_0`$. Here $`-\mathsf T`$ denotes inverse transpose. For a pointed space $`V`$, $`\mathcal S(V)`$ is the [Banach model](grh_u1d4ae.md) of integrable complex-valued functions on its adelic coordinate space satisfying $`c(u)=\int c(v)\beta_V(v,u)e_V(u-v)\,d\mu_V(v)`$, with the specified adelic Heisenberg bicharacter, vacuum function, and vacuum Haar measure, and with the $`L^1`$ norm.

Take, in order, continuous circle-valued characters $`a,b`$ of the norm-one adelic group of $`E`$ that are trivial on its rational elements, a vector $`f\in\mathcal S(H)`$, an element $`g\in G(E,s)`$, a rational matrix $`x\in\mathrm{Mat}_{n'\times p}(E)`$, and an element $`h\in G(E,s')`$. The group $`G(E,s)`$ is the product of the unitary groups of $`\mathrm{diag}(s)`$ over $`\mathbb C`$ at the infinite places and the unitary group of the identity over $`\mathbb A_{E,f}`$. The definition of $`G(E,s')`$ uses $`s'`$ in the same way.

Let $`\tilde\ell=x_S^{-1}l_{\mathbb A}`$ be the adelic matrix of $`l`$ in the frame of $`S`$, and let $`\tilde k^\vee=\tilde\ell^{\,*}J_{s,\mathbb A}`$ be the adelic matrix that takes the $`k`$-coordinate in the splitting. Let $`Z_{\mathrm{Hom}(D,T)}\colon\mathcal S(H)\to\mathcal S(H_0)`$ be the bounded mixed-model [zero-term map](grh_splitting_zero_term.md) for the splitting $`\mathrm{Hom}(D,T)`$ of $`H`$ over $`H_0`$ induced by $`D`$, along the subspace of maps killing $`k^\perp`$. Its three rational frames are $`J_T^{-1}\otimes(k^*J_S)^{\mathsf T}`$, $`1\otimes(l^*J_S)^{\mathsf T}`$, and $`1\otimes(J_{S_0}^{-1}i^*J_S)^{\mathsf T}`$. For an adelic matrix $`Y\in\mathrm{Mat}_{n'\times p}(\mathbb A_E)`$ the mixed-model term is $`f[Y]_{D,T}=Z_{\mathrm{Hom}(D,T)}\bigl(\varrho_H(\mathrm{vec}(Y\tilde k^\vee))f\bigr)`$. Here $`\mathrm{vec}`$ reads a matrix as a function of its row and column indices, and $`\varrho_H(y)c`$ is the function $`u\mapsto\beta_H(y,u)c(u-y)`$.

Write $`\omega_H`$ for the Weil representation on $`\mathcal S(H)`$ and $`A_{g,h}`$ for the action $`M\mapsto hMg^{-1}`$ in adelic coordinates, so that $`a(\det h)b(\det g)^{-1}\,\omega_H(A_{g,h})f=\omega_{a,b}(g,h)f`$ is the [determinant-twisted Weil representation](grh_pair_weil.md). The [theta functional](grh_space_theta.md) $`\theta_{H_0}`$ is the [raw theta functional](grh_raw_theta.md) $`\theta^{\mathrm{raw}}_{H_0}`$ composed with the identity Heisenberg operator $`\varrho_{H_0}(0)`$. In $`\theta^{\mathrm{raw}}_{H_0}`$, when a group element carries every rational vector of $`H_0`$ into the rational vectors of the standard space of the same signs, the construction composes the chosen standard-space theta functional with the Weil operator of a chosen such element. Otherwise, it uses a chosen theta functional on $`H_0`$.

We write $`\theta^D(x;g,h)`$ for the theta kernel term, with $`T,a,b,f`$ fixed as above; it is the complex number

```math
\theta^D(x;g,h)
=\theta_{H_0}\!\left(
 Z_{\mathrm{Hom}(D,T)}\!\left(
  \varrho_H\!\left(\mathrm{vec}\!\left((x_T^{-1}x_{\mathbb A})\tilde k^\vee\right)\right)
  \left[a(\det h)b(\det g)^{-1}\,\omega_H(A_{g,h})f\right]
 \right)
\right).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/FourierCoefficient.lean#L80-L81)

```lean
/-- For split S and a rational matrix x, the term θ((ω_{a,b}(g,h)f)[x_T⁻¹x]) of the theta
kernel, x_T the point of T, [·] being the mixed model along the isotropic subspace spanned by k. -/
noncomputable def thetaTerm :=
  θ _ (D.sourceTerm T (T.x⁻¹.1 * x.map toAdele) (pairWeil S T a b (g, h) f))
```
