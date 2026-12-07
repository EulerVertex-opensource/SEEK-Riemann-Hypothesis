---
type: definition
title: "Adelic coordinate matrix"
status: draft
depends_on: [grh_to_adele_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.coordMatrix"
  module: "Lib.Weil.DualPair.KernelDecay"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/KernelDecay.lean"
  lines: "20-20"
  statement_hash: "323717439522"
  proof_hash: "56cd61eac5bd"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles. Let $`\iota:E\to\mathbb A_E`$ be the [diagonal embedding](grh_to_adele_2.md), given by $`\Phi_w`$ at each infinite place and by the canonical map to $`\mathbb A_{E,f}`$ in the finite component. For a matrix $`M`$ over $`E`$, write $`M_{\mathbb A}=\iota(M)`$ for its entrywise image.

Let $`n`$ be a finite index set, let $`q`$ be an arbitrary index set, and fix $`s:n\to\mathbb Z^\times=\{\pm1\}`$. Let $`D_s`$ be the adelic matrix with component $`\mathrm{diag}(s)`$ at every infinite place and identity matrix in the finite component. A Hermitian space $`S`$ with a chosen adelic point, for $`E`$, $`n`$ and $`s`$, consists of $`J_S\in\mathrm{Mat}_{n\times n}(E)`$, $`x_S\in\mathrm{GL}_n(\mathbb A_E)`$, and the condition $`x_S^*\iota(J_S)x_S=D_s`$. Here $`*`$ is conjugate transpose for the adelic involution, which is complex conjugation at infinity and is induced by the CM involution in the finite component.

Let $`g\in G(E,s)`$, the product of one copy of $`U(\mathrm{diag}(s))`$ at each infinite place and $`U(I_n)`$ over the finite adeles. Here $`U(H)`$ consists of invertible matrices $`u`$ satisfying $`u^*Hu=H`$ over the corresponding ring. For $`h\in G(E,s)`$, let $`\mathrm{mat}(h)`$ be the underlying $`n\times n`$ adelic matrix of its image under the canonical isomorphism $`G(E,s)\simeq U(D_s)`$. For $`c\in\mathrm{Mat}_{n\times q}(E)`$, put $`\tilde c=x_S^{-1}c_{\mathbb A}`$. We write $`g^{-1}\tilde c\in\mathrm{Mat}_{n\times q}(\mathbb A_E)`$ for the coordinate matrix of $`c`$ with respect to $`S`$ and $`g`$ (the space $`S`$ is suppressed from the notation), defined by

```math
g^{-1}\tilde c=\mathrm{mat}(g^{-1})\bigl(x_S^{-1}c_{\mathbb A}\bigr).
```

The inverses are taken in $`G(E,s)`$ and $`\mathrm{GL}_n(\mathbb A_E)`$, respectively, and $`x_S^{-1}`$ in the product denotes its underlying matrix. Each matrix product sums over the finite index set $`n`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/KernelDecay.lean#L20-L20)

```lean
/-- For a matrix c over E and an adelic point g, the adelic matrix g⁻¹x⁻¹c, where x carries the
form of S to the standard form. -/
noncomputable def Space.coordMatrix := g⁻¹.mat * (S.x⁻¹.1 * c.map toAdele)
```
