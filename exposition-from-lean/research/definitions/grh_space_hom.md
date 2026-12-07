---
type: definition
title: "Hermitian Hom space with its adelic frame"
status: draft
depends_on: [grh_space_2, grh_hom_signs, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.hom"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "272-274"
  statement_hash: "7639bd168861"
  proof_hash: "57dc9ba2fd98"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, so that each infinite place $`w`$ has a chosen complex embedding $`\Phi_w`$ inducing it. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ and let $`\iota:E\to\mathbb A_E`$ be the diagonal map given by the $`\Phi_w`$ and the canonical map to the finite adeles. For a sign function $`r`$ on a finite set $`I`$, let $`J_{r,\mathbb A}`$ be the [standard adelic sign form](grh_std_form_2.md), the adelic matrix that is $`\mathrm{diag}(r)`$ at each infinite place and the identity at the finite places. A [Hermitian space with a chosen adelic point](grh_space_2.md) $`V`$ for $`(E,I,r)`$ consists of a matrix $`J_V\in\mathrm{Mat}_{I\times I}(E)`$, a frame $`X_V\in\mathrm{GL}_I(\mathbb A_E)`$, and the equality $`X_V^*\iota(J_V)X_V=J_{r,\mathbb A}`$. Here $`\iota`$ acts entrywise and $`^*`$ is conjugate transpose for the adelic involution.

Let $`n,n'`$ be finite sets, let $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$, and take such spaces $`S`$ for $`(E,n,s)`$ and $`T`$ for $`(E,n',s')`$. Let $`s'\otimes s:n'\times n\to\mathbb Z^\times`$ be the [product sign vector](grh_hom_signs.md), $`(s'\otimes s)(i,j)=s'(i)s(j)`$. We write $`\mathrm{Hom}(S,T)`$ for the Hermitian Hom space, the space for $`(E,n'\times n,s'\otimes s)`$ with Gram matrix, adelic frame, and inverse frame given by

```math
J_{\mathrm{Hom}}=J_T\otimes(J_S^{-1})^{\mathsf T},\qquad
X_{\mathrm{Hom}}=X_T\otimes(X_S^{-1})^{\mathsf T},\qquad
X_{\mathrm{Hom}}^{-1}=X_T^{-1}\otimes X_S^{\mathsf T}.
```

The transpose $`^{\mathsf T}`$ is the ordinary transpose, and the Kronecker product has entries $`(A\otimes B)_{(i,j),(k,\ell)}=A_{ik}B_{j\ell}`$. The inverse of $`J_S`$ is defined because the Gram equality makes $`\iota(J_S)`$ invertible, which forces $`\det J_S\ne 0`$. The inverse frame displayed above is a two-sided inverse. The Gram condition of $`\mathrm{Hom}(S,T)`$ is the equality

```math
X_{\mathrm{Hom}}^*\,\iota(J_{\mathrm{Hom}})\,X_{\mathrm{Hom}}
= J_{s'\otimes s,\mathbb A} = J_{s',\mathbb A}\otimes J_{s,\mathbb A}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L272-L274)

```lean
/-- For hermitian spaces S, T, the space Hom(S,T), with rational Gram matrix J_T ⊗ J_S^{-T} and
adelic frame the Kronecker product x_T ⊗ x_S^{-T}. -/
@[simps -isSimp J] def Space.hom : Space E _ (homSigns s s') := by
  use! T.J ⊗ₖ S.J⁻¹ᵀ, T.x ⊗ₖ S.x⁻¹.1ᵀ, ↑T.x⁻¹ ⊗ₖ S.xᵀ
  repeat simp [gram_point, map_J_inv, map_kronecker, conjTranspose_nonsing_inv]
```
