---
type: lemma
title: "The adjoint of the finite adelic frame swaps the two hyperbolic coordinates"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_frame_vector, grh_std_form_2, grh_frame_at, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.Splitting.adjoint_mulVec_finFrameVector"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "441-443"
  statement_hash: "8ea26f36e966"
  proof_hash: "23a68de0aba3"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Write $`\mathbb A_{E,f}`$ for its finite adele ring and $`\mathbb A_E=\mathbb C^{V_E^\infty}\times \mathbb A_{E,f}`$ for its adele ring. Let $`n,n_0,p`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`s_0:n_0\to\mathbb Z^\times`$, and let $`V`$ and $`V_0`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) with index sets and signs $`(n,s)`$ and $`(n_0,s_0)`$, respectively. Each such space consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ satisfying $`x^H J_{\mathbb A} x=J_{s,\mathbb A}`$ for its sign function, where $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$ and the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places.

Fix a splitting $`D\in\mathrm{Spl}_p(V,V_0)`$. Its matrices $`k,l\in E^{n\times p}`$ and $`i\in E^{n\times n_0}`$ satisfy $`k^HJk=l^HJl=0`$, $`l^HJk=I_p`$, $`i^HJi=J_0`$, $`i^HJk=i^HJl=0`$, and $`|n|=|n_0|+2|p|`$, where $`J`$ and $`J_0`$ are the matrices of $`V`$ and $`V_0`$. Take $`g\in G(E,s)`$, the adelic unitary group for the standard form, and $`t\in\mathrm{GL}_p(\mathbb A_E)`$. Let $`F=\mathrm{fr}_D(g,t)`$ be the [adelic frame](../definitions/grh_frame_at.md), the adelic matrix with column blocks obtained by multiplying $`(\tilde\ell(t^{-1})^H,\ \tilde kt,\ \tilde\iota)`$ on the left by the adelic matrix of $`g^{-1}`$. Here $`\tilde\ell=x^{-1}l_{\mathbb A}`$, $`\tilde k=x^{-1}k_{\mathbb A}`$, and $`\tilde\iota=x^{-1}i_{\mathbb A}x_0`$ are the matrices in standard adelic coordinates. Let $`F_f`$ be the entrywise finite component of $`F`$.

For every $`a\in\mathbb A_{E,f}^p`$, $`w\in\mathbb A_{E,f}^{n_0}`$, and $`b\in\mathbb A_{E,f}^p`$, set $`v=\mathrm{fr}_{D,f}(g,t)(a,w,b)=F_f(a\oplus b\oplus w)`$, the [finite frame vector](../definitions/grh_fin_frame_vector.md). Then, with $`H`$ denoting conjugate transpose for the finite adelic involution,
```math
F_f^H v=b\oplus a\oplus w.
```
Both concatenations are indexed by $`(p\sqcup p)\sqcup n_0`$, with the first two blocks grouped together.

## Proof

The splitting relations and $`x^HJ_{\mathbb A}x=J_{s,\mathbb A}`$ give the Gram identity $`F^HJ_{s,\mathbb A}F=\begin{pmatrix}0&I_p&0\\ I_p&0&0\\ 0&0&J_{s_0,\mathbb A}\end{pmatrix}`$. The standard forms have finite component the identity, so taking finite components gives $`F_f^HF_f`$ equal to the same block matrix with $`I_{n_0}`$ in the corner, and applying it to $`a\oplus b\oplus w`$ gives $`F_f^Hv=b\oplus a\oplus w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L441-L443)

```lean
lemma adjoint_mulVec_finFrameVector : ((D.frameAt g t).map snd)ᴴ *ᵥ D.finFrameVector g t a w b = b
  ⊕ᵥ a ⊕ᵥ w := by simpa [finFrameVector, stdForm, fromBlocks_mulVec, ↓Matrix.map_mul, -frameAt]
  using! congr(.map $(D.gram_frameAt ..) (snd _ _) *ᵥ _)
```
