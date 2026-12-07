---
type: lemma
title: "Inverse finite-adelic action on vectorized matrices"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_mat_to_vec, grh_vec_to_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "onHom_snd_inv_mulVec"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "31-32"
  statement_hash: "7de6b0c94d5c"
  proof_hash: "cd1463a46f27"
---

## Statement

Let $`E`$ be a CM number field and write $`R=\mathbb A_{E,f}`$ for its ring of finite adeles, with the involution induced by CM conjugation. For a finite index set $`I`$ and a sign function $`t:I\to\mathbb Z^\times`$, write $`G(E,t)`$ for the product of one copy of $`U(\mathrm{diag}t)`$ over $`\mathbb C`$ at each infinite place of $`E`$ and the finite-adelic group $`U(1_I)`$ over $`R`$. Here $`U(J)`$ consists of the invertible matrices $`a`$ satisfying $`a^*Ja=J`$, where $`a^*`$ is conjugate transpose.

Let $`n,n'`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$, and let $`(g,h)\in G(E,s)\times G(E,s')`$. Write $`g_f,h_f`$ for the underlying matrices of their finite components and $`M_f`$ for the underlying matrix of the finite component of $`\rho_{\mathrm{Hom}}(g,h)`$, the image under the [action on the Hom space](grh_on_hom_eq.md). This homomorphism takes values in $`G(E,t)`$ for $`t(i,j)=s'(i)s(j)`$ on $`n'\times n`$. For every function $`x:n'\times n\to R`$, let $`X=\mathrm{vec}^{-1}(x)`$ be the [matrix](../definitions/grh_vec_to_mat.md) with entries $`X_{ij}=x(i,j)`$, and write $`\mathrm{vec}(Y)(i,j)=Y_{ij}`$ for the [vectorization](../definitions/grh_mat_to_vec.md). Then, with $`M_f^{-1}`$ acting by matrix–vector multiplication,

```math
M_f^{-1}x=\mathrm{vec}\bigl(h_f^{-1}Xg_f\bigr).
```

## Proof

Since $`\rho_{\mathrm{Hom}}`$ is a homomorphism, $`M_f^{-1}`$ is the finite matrix of $`\rho_{\mathrm{Hom}}(g^{-1},h^{-1})`$, which is $`h_f^{-1}\otimes g_f^{\mathsf T}`$ because the projection $`\mathbb A_E\to R`$ is a ring homomorphism and so commutes entrywise with inverses, transposes and Kronecker products. The identity $`(A\otimes B^{\mathsf T})x=\mathrm{vec}(A\mathrm{vec}^{-1}(x)B)`$ over the commutative ring $`R`$, with $`A=h_f^{-1}`$ and $`B=g_f`$, gives the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L31-L32)

```lean
@[simp↓] lemma onHom_snd_inv_mulVec x : (onHom p).2⁻¹.1.1 *ᵥ x =
  matToVec (p.2.2⁻¹.1.1 * vecToMat x * p.1.2.1.1) := kronecker_mulVec_eq_matToVec ..
```
