---
type: definition
title: "Finite adelic vector of a splitting frame"
status: draft
depends_on: [grh_splitting]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.Splitting.finFrameVector"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "421-421"
  statement_hash: "4bada6bcb49e"
  proof_hash: "5c804218aefa"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Write $`\mathbb A_{E,f}`$ for its ring of finite adeles and $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ for its adele ring, where $`V_E^\infty`$ is the set of infinite places of $`E`$. Let $`n,n_0,p`$ be finite index sets, and let $`s:n\to\mathbb Z^\times`$ and $`s_0:n_0\to\mathbb Z^\times`$ be sign functions. Take pointed Hermitian spaces $`V`$ and $`V_0`$ with these respective indices and signs. Each space has a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ such that $`x^\dagger J_{\mathbb A}x`$ is the diagonal matrix of its signs at every infinite place and the identity in the finite adelic component. Here $`M_{\mathbb A}`$ denotes entrywise extension along the diagonal embedding $`E\to\mathbb A_E`$, and $`\dagger`$ denotes conjugate transpose for the relevant involution.

Let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](grh_splitting.md) of $`V`$ over $`V_0`$ indexed by $`p`$. Its matrices $`k,l`$ have rows indexed by $`n`$ and columns by $`p`$, and its matrix $`\iota`$ has rows indexed by $`n`$ and columns by $`n_0`$, all over $`E`$. They satisfy $`k^\dagger J_Vk=l^\dagger J_Vl=0`$, $`l^\dagger J_Vk=I_p`$, $`\iota^\dagger J_V\iota=J_{V_0}`$, $`\iota^\dagger J_Vk=\iota^\dagger J_Vl=0`$, and $`|n|=|n_0|+2|p|`$. In standard adelic coordinates set $`\tilde\ell=x_V^{-1}l_{\mathbb A}`$, $`\tilde k=x_V^{-1}k_{\mathbb A}`$, and $`\tilde\iota=x_V^{-1}\iota_{\mathbb A}x_{V_0}`$.

Take $`g\in G(E,s)`$, the product of the complex unitary groups for $`\mathrm{diag}(s)`$ at the infinite places and the finite adelic unitary group for the identity form. Let $`g_{\mathrm{mat}}`$ be its adelic matrix. Take $`t\in\mathrm{GL}_p(\mathbb A_E)`$ and, in argument order, column vectors $`a\in\mathbb A_{E,f}^p`$, $`w\in\mathbb A_{E,f}^{n_0}`$, and $`b\in\mathbb A_{E,f}^p`$. Write $`[M]_f`$ for entrywise projection of an adelic matrix to its finite component. We write $`\mathrm{fr}_{D,f}(g,t)(a,w,b)`$ for the finite frame vector, the element of $`\mathbb A_{E,f}^n`$ defined by

```math
\mathrm{fr}_{D,f}(g,t)(a,w,b)
=\bigl[g_{\mathrm{mat}}^{-1}\bigl(\tilde\ell(t^{-1})^\dagger\mid \tilde kt\mid \tilde\iota\bigr)\bigr]_f
\begin{pmatrix}a\\ b\\ w\end{pmatrix}.
```

The three column blocks are indexed by $`(p\sqcup p)\sqcup n_0`$ in that order, so the product applies the finite part of the first block to $`a`$, the second to $`b`$, and the third to $`w`$, and adds the resulting vectors.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L421-L421)

```lean
/-- The finite adelic vector g⁻¹(l t*⁻¹a + ιw + ktb), formed with the finite parts of the
matrices g⁻¹l t*⁻¹, g⁻¹ι and g⁻¹kt. -/
def finFrameVector := (D.frameAt g t).map snd *ᵥ (a ⊕ᵥ b ⊕ᵥ w)
```
