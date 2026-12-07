---
type: lemma
title: "The adelic frame of the induced Hom splitting at the identity"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_adapted_hom_basis, grh_std_form_2, grh_frame_at, grh_dual_frame, grh_k_adelic, grh_i_adelic, grh_space_hom]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameAt_homSource"
  module: "Lib.SiegelWeil.SingularForms.AdaptedHom"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/SingularForms/AdaptedHom.lean"
  lines: "168-170"
  statement_hash: "90c92847246e"
  proof_hash: "99808e88f5b6"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type. Let $`n,n',r,p`$ be finite index sets and let $`s:n\to\mathbb Z^\times`$, $`s':n'\to\mathbb Z^\times`$, and $`t:r\to\mathbb Z^\times`$ be sign vectors. Let $`W`$ and $`W'`$ be spaces over $`E`$ with indices and signs $`(n,s)`$ and $`(n',s')`$, respectively. Each such space $`U`$ carries a Gram matrix $`J_U`$ over $`E`$ and an invertible adelic frame $`x_U`$ satisfying $`x_U^H(J_U)_{\mathbb A}x_U=J_{s_U,\mathbb A}`$, where $`s_U`$ denotes the signs of $`U`$, $`J_{s_U,\mathbb A}`$ is the [standard adelic sign form](../definitions/grh_std_form_2.md), the subscript $`\mathbb A`$ denotes entrywise passage to the adeles, and $`H`$ denotes conjugate transpose. The standard form is diagonal with the specified signs at every infinite place and is the identity at the finite places.

Let $`A`$ be a splitting of $`W'`$ over $`W`$ indexed by $`p`$. Its matrices $`k,l\in\mathrm{Mat}_{n'\times p}(E)`$ and $`i\in\mathrm{Mat}_{n'\times n}(E)`$ satisfy, with $`J=J_{W'}`$, the identities $`k^HJk=l^HJl=0`$, $`l^HJk=I_p`$, $`i^HJi=J_W`$, and $`i^HJk=i^HJl=0`$, with $`|n'|=|n|+2|p|`$. Let $`T`$ be a space over $`E`$ with indices and signs $`(r,t)`$. Write $`D=\mathrm{Hom}(A,T)`$ for the induced splitting of $`\mathrm{Hom}(W',T)`$ over $`\mathrm{Hom}(W,T)`$ indexed by $`r\times p`$. Set $`B=B_T=(x_T^{-1})^H\otimes I_p`$, the [adapted Hom basis](../definitions/grh_adapted_hom_basis.md), and $`S=J_{t,\mathbb A}`$. Then the [adelic frame](../definitions/grh_frame_at.md) $`\mathrm{fr}_D`$ of $`D`$ satisfies

```math
\mathrm{fr}_D(1,B)=
\bigl[\,I_r\otimes (\tilde k^{\vee}_A)^{\mathsf T}
\mid S\otimes (\tilde\ell^{\vee}_A)^{\mathsf T}
\mid I_r\otimes (\tilde\iota^{\vee}_A)^{\mathsf T}\,\bigr].
```

Here $`1`$ is the identity of the adelic unitary group for the standard form of $`\mathrm{Hom}(W',T)`$. The superscript $`\mathsf T`$ denotes ordinary transpose, and $`\otimes`$ denotes the Kronecker product. The adelic coordinate matrices $`\tilde k^{\vee}_A`$, $`\tilde\ell^{\vee}_A`$, and $`\tilde\iota^{\vee}_A`$ are $`\tilde\ell_A^H J_{s',\mathbb A}`$, $`\tilde k_A^H J_{s',\mathbb A}`$, and $`J_{s,\mathbb A}\tilde\iota_A^H J_{s',\mathbb A}`$, where $`\tilde k_A=x_{W'}^{-1}k_{\mathbb A}`$ is the [isotropic frame in standard coordinates](../definitions/grh_k_adelic.md), $`\tilde\ell_A=x_{W'}^{-1}l_{\mathbb A}`$, and $`\tilde\iota_A=x_{W'}^{-1}i_{\mathbb A}x_W`$ is the [splitting embedding in standard coordinates](../definitions/grh_i_adelic.md). The matrix equality has row index $`r\times n'`$ and column index $`((r\times p)\sqcup(r\times p))\sqcup(r\times n)`$. The brackets concatenate the first two column blocks and then append the third.

## Proof

By definition of the [adelic frame](../definitions/grh_frame_at.md), since the matrix of $`1^{-1}`$ is the identity, $`\mathrm{fr}_D(1,B)=[\,\tilde\ell_D(B^{-1})^H\mid\tilde k_DB\mid\tilde\iota_D\,]`$, where $`\tilde\ell_D,\tilde k_D,\tilde\iota_D`$ are the frames of $`D`$ in standard coordinates, and $`(B^{-1})^H=(x_T^H\otimes I_p)^H=x_T\otimes I_p`$.

By definition, the induced splitting $`D=\mathrm{Hom}(A,T)`$ has rational matrices
```math
\ell_D=I_r\otimes(l^HJ)^{\mathsf T},\qquad
k_D=J_T^{-1}\otimes(k^HJ)^{\mathsf T},\qquad
i_D=I_r\otimes(J_W^{-1}i^HJ)^{\mathsf T}.
```
For each space $`U\in\{W,W',T\}`$, the Gram identity $`x_U^H(J_U)_{\mathbb A}x_U=J_{s_U,\mathbb A}`$, together with the invertibility of $`x_U`$ and the relation $`J_{s_U,\mathbb A}^2=I`$ (each diagonal entry being $`(\pm 1)^2=1`$ at infinite places and $`1`$ at finite places), gives
```math
(J_U)_{\mathbb A}=(x_U^{-1})^HJ_{s_U,\mathbb A}x_U^{-1},\qquad
(J_U)_{\mathbb A}^{-1}=x_UJ_{s_U,\mathbb A}x_U^H.
```
Since the diagonal embedding $`E\to\mathbb A_E`$ is an injective ring homomorphism, $`J_U`$ is invertible over $`E`$ and $`(J_U^{-1})_{\mathbb A}=(J_U)_{\mathbb A}^{-1}`$. Multiplying the first identity on the right by $`x_{W'}`$ (for $`U=W'`$, where $`J=J_{W'}`$) and the second on the left by $`x_U^{-1}`$ (for $`U\in\{T,W\}`$) yields
```math
J_{\mathbb A}x_{W'}=(x_{W'}^{-1})^HJ_{s',\mathbb A},\qquad
x_U^{-1}(J_U^{-1})_{\mathbb A}=J_{s_U,\mathbb A}x_U^H\quad(U\in\{T,W\}).
```

For the [Hermitian Hom space](../definitions/grh_space_hom.md), the inverse adelic frame of $`\mathrm{Hom}(W',T)`$ is $`x_T^{-1}\otimes x_{W'}^{\mathsf T}`$, and the adelic frame of $`\mathrm{Hom}(W,T)`$ is $`x_T\otimes(x_W^{-1})^{\mathsf T}`$. Entrywise embedding into $`\mathbb A_E`$ commutes with Kronecker products, matrix multiplication, transposes, and conjugate transposes. Applying the mixed-product rule $`(P\otimes Q)(R\otimes U)=(PR)\otimes(QU)`$ and $`(MN)^{\mathsf T}=N^{\mathsf T}M^{\mathsf T}`$ gives the three standard-coordinate frames of $`D`$:
```math
\tilde\ell_D=(x_T^{-1}\otimes x_{W'}^{\mathsf T})\bigl(I_r\otimes(l_{\mathbb A}^HJ_{\mathbb A})^{\mathsf T}\bigr)
=x_T^{-1}\otimes(l_{\mathbb A}^HJ_{\mathbb A}x_{W'})^{\mathsf T}
=x_T^{-1}\otimes\bigl(l_{\mathbb A}^H(x_{W'}^{-1})^HJ_{s',\mathbb A}\bigr)^{\mathsf T}
=x_T^{-1}\otimes(\tilde k^{\vee}_A)^{\mathsf T},
```
```math
\tilde k_D=(x_T^{-1}\otimes x_{W'}^{\mathsf T})\bigl((J_T^{-1})_{\mathbb A}\otimes(k_{\mathbb A}^HJ_{\mathbb A})^{\mathsf T}\bigr)
=\bigl(x_T^{-1}(J_T^{-1})_{\mathbb A}\bigr)\otimes(k_{\mathbb A}^HJ_{\mathbb A}x_{W'})^{\mathsf T}
=(Sx_T^H)\otimes(\tilde\ell^{\vee}_A)^{\mathsf T},
```
where $`Sx_T^H=J_{t,\mathbb A}x_T^H`$ is the inverse of the [dual adelic frame](../definitions/grh_dual_frame.md) of $`T`$, and
```math
\tilde\iota_D=(x_T^{-1}\otimes x_{W'}^{\mathsf T})\bigl(I_r\otimes((J_W^{-1})_{\mathbb A}i_{\mathbb A}^HJ_{\mathbb A})^{\mathsf T}\bigr)\bigl(x_T\otimes(x_W^{-1})^{\mathsf T}\bigr)
=I_r\otimes\bigl(x_W^{-1}(J_W^{-1})_{\mathbb A}i_{\mathbb A}^HJ_{\mathbb A}x_{W'}\bigr)^{\mathsf T}
=I_r\otimes(\tilde\iota^{\vee}_A)^{\mathsf T},
```
using $`(x_{W'}^{-1}l_{\mathbb A})^H=l_{\mathbb A}^H(x_{W'}^{-1})^H`$, $`(x_{W'}^{-1}k_{\mathbb A})^H=k_{\mathbb A}^H(x_{W'}^{-1})^H`$, and
```math
x_W^{-1}(J_W^{-1})_{\mathbb A}i_{\mathbb A}^HJ_{\mathbb A}x_{W'}
=J_{s,\mathbb A}x_W^Hi_{\mathbb A}^H(x_{W'}^{-1})^HJ_{s',\mathbb A}
=J_{s,\mathbb A}(x_{W'}^{-1}i_{\mathbb A}x_W)^HJ_{s',\mathbb A}
=J_{s,\mathbb A}\tilde\iota_A^HJ_{s',\mathbb A}
=\tilde\iota^{\vee}_A.
```

Finally, applying the mixed-product rule once more to $`\tilde\ell_D(B^{-1})^H`$ and $`\tilde k_DB`$, together with $`x_T^{-1}x_T=I_r`$ and $`x_T^H(x_T^{-1})^H=(x_T^{-1}x_T)^H=I_r`$, gives
```math
\tilde\ell_D(B^{-1})^H=I_r\otimes(\tilde k^{\vee}_A)^{\mathsf T},\qquad
\tilde k_DB=S\otimes(\tilde\ell^{\vee}_A)^{\mathsf T},\qquad
\tilde\iota_D=I_r\otimes(\tilde\iota^{\vee}_A)^{\mathsf T},
```
which are the three asserted blocks.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/SingularForms/AdaptedHom.lean#L168-L170)

```lean
lemma frameAt_homSource : (A.homSource T).frameAt 1 (adaptedHomBasis p T) =
  ((1 ⊗ₖ A.kCoordᵀ).fromCols (stdForm E t ⊗ₖ A.lCoordᵀ)).fromCols
  (1 ⊗ₖ A.iCoordᵀ) := by simp [Splitting.frameAt, homSource_iAdelic, mul_assoc, dualFrame]
```
