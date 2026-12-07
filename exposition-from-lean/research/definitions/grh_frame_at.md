---
type: definition
title: "Adelic frame of a splitting at a unitary element and a change of basis"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.Splitting.frameAt"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "259-259"
  statement_hash: "953ee3bd65c7"
  proof_hash: "c722607bbabe"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Write $`\mathbb A_{E,f}`$ for its finite adele ring and $`\mathbb A_E=\bigl(\prod_{w\mid\infty}\mathbb C\bigr)\times\mathbb A_{E,f}`$. For a matrix $`M`$ over $`E`$, write $`M_{\mathbb A}`$ for its image under the entrywise diagonal embedding, given by $`\Phi_w`$ at each infinite place and the canonical map to the finite adeles. The superscript $`H`$ denotes transpose followed by entrywise involution. On $`E`$ the involution is CM conjugation $`c`$. On $`\mathbb A_E`$ it is complex conjugation at each infinite place and the induced finite adelic involution $`c_{\mathbb A_f}`$ on the finite factor.

Let $`n,n_0,p`$ be finite index sets and let $`s:n\to\mathbb Z^\times`$ and $`s_0:n_0\to\mathbb Z^\times`$ be sign functions. Fix spaces $`V=(J,x)`$ and $`V_0=(J_0,x_0)`$ with $`J\in\mathrm{Mat}_{n,n}(E)`$, $`J_0\in\mathrm{Mat}_{n_0,n_0}(E)`$, $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and $`x_0\in\mathrm{GL}_{n_0}(\mathbb A_E)`$. The matrix $`x^H J_{\mathbb A}x`$ equals $`\mathrm{diag}(s)`$ at every infinite place and the identity on the finite adelic factor. The matrix $`x_0^H(J_0)_{\mathbb A}x_0`$ satisfies the corresponding condition for $`s_0`$.

Fix a splitting $`D`$ of $`V`$ over $`V_0`$ with index set $`p`$. Its data are $`k,l\in\mathrm{Mat}_{n,p}(E)`$ and $`i\in\mathrm{Mat}_{n,n_0}(E)`$ satisfying

```math
k^H Jk=l^H Jl=0,\qquad l^H Jk=I_p,\qquad i^H Ji=J_0,\qquad i^H Jk=i^H Jl=0,\qquad |n|=|n_0|+2|p|.
```

For any $`g\in G(E,s)`$ and $`t\in\mathrm{GL}_p(\mathbb A_E)`$, we define the adelic frame $`\mathrm{fr}_D(g,t)`$ as follows. The group $`G(E,s)`$ is the product of the complex unitary group of $`\mathrm{diag}(s)`$ at each infinite place and the unitary group of the identity form over $`\mathbb A_{E,f}`$. For a form matrix $`B`$, its unitary group consists of invertible matrices $`u`$ satisfying $`u^HBu=B`$. Write $`\mathrm{mat}(g^{-1})`$ for the underlying adelic matrix assembled from the components of $`g^{-1}`$.

Set $`\tilde\ell=x^{-1}l_{\mathbb A}`$, $`\tilde k=x^{-1}k_{\mathbb A}`$, and $`\tilde\iota=x^{-1}i_{\mathbb A}x_0`$. The frame is the matrix in $`\mathrm{Mat}_{n,(p\sqcup p)\sqcup n_0}(\mathbb A_E)`$ defined by

```math
\mathrm{fr}_D(g,t)=\mathrm{mat}(g^{-1})\bigl[\,\tilde\ell(t^{-1})^H\mid \tilde kt\mid\tilde\iota\,\bigr].
```

The brackets denote horizontal concatenation, first joining the two $`p`$-indexed blocks and then adjoining the $`n_0`$-indexed block. The products use the underlying matrices of the indicated group elements.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L259-L259)

```lean
/-- For g in G and t in GL_p(𝔸), the adelic matrix g⁻¹(l t*⁻¹, kt, ι) with three column blocks. -/
def frameAt := g⁻¹.mat * ((D.lAdelic * t⁻¹.1ᴴ).fromCols (D.kAdelic * t.1)).fromCols D.iAdelic
```
