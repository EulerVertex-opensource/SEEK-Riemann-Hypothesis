---
type: lemma
title: "Nonvanishing of a product with the adjoint of a finite adelic coordinate matrix"
status: draft
source:
  kind: note
depends_on: [grh_mul_coord_matrix_ne_zero]
uses_definitions: [grh_a, grh_coord_matrix, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.coordMatrix_mul_ne_zero"
  module: "Lib.Weil.DualPair.KernelDecay"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/KernelDecay.lean"
  lines: "34-37"
  statement_hash: "bd8c329b559c"
  proof_hash: "0cf03459bb73"
---

## Statement

Let $`E`$ be a CM number field equipped, at each infinite place, with a complex embedding inducing that place. Write $`\mathbb A_{E,f}`$ for its finite adele ring, $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for the [adele ring](../definitions/grh_a.md), and let $`\pi_f\colon \mathbb A_E\to \mathbb A_{E,f}`$ be the second projection. Use $`B^H`$ for conjugate transpose, with the involution on $`\mathbb A_{E,f}`$ induced by CM conjugation. For a map $`f`$ on the coefficient ring, write $`f(B)`$ for its entrywise application to a matrix $`B`$.

Let $`n,p,q`$ be index sets, with $`n`$ and $`p`$ finite. Let $`s\colon n\to\mathbb Z^\times`$, and let $`S=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ indexed by $`n`$ with signs $`s`$. Thus $`J\in\mathrm{Mat}_{n,n}(E)`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfy $`x^H\iota(J)x=J_{s,\mathbb A}`$, where $`\iota\colon E\to \mathbb A_E`$ is the diagonal embedding using the chosen infinite embeddings, and the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ has diagonal $`s`$ at each infinite place and is the identity over $`\mathbb A_{E,f}`$. Take $`g\in G(E,s)`$, the product of the unitary groups for these standard forms at infinity and over the finite adeles, and $`c\in\mathrm{Mat}_{n,q}(E)`$. Put $`C_f=\pi_f(g^{-1}\tilde c)`$, where $`g^{-1}\tilde c=g^{-1}\,x^{-1}\iota(c)`$ is the [coordinate matrix](../definitions/grh_coord_matrix.md) of $`c`$, with $`g^{-1}`$ standing for the adelic matrix of $`g^{-1}`$.

Let $`R`$ be a nontrivial commutative ring and $`\varphi\colon \mathbb A_{E,f}\to R`$ a unital ring homomorphism. Assume $`c\ne 0`$. For every $`X\in\mathrm{GL}_p(\mathbb A_E)`$ and every $`M\in\mathrm{Mat}_{n,p}(\mathbb A_{E,f})`$, if $`\varphi(M)^{\mathsf T}`$ has a left inverse over $`R`$, meaning that some $`L\in\mathrm{Mat}_{n,p}(R)`$ satisfies $`L\varphi(M)^{\mathsf T}=I_n`$, then

```math
C_f^H\bigl(M\pi_f(X)\bigr)\ne 0
\qquad\text{in }\mathrm{Mat}_{q,p}(\mathbb A_{E,f}),
```

where $`\pi_f(X)`$ is applied to the underlying matrix of $`X`$.

## Proof

Since the involution $`\sigma`$ of $`\mathbb A_{E,f}`$ is a ring automorphism, $`\psi=\varphi\circ\sigma`$ is a unital ring homomorphism with $`\psi(M^H)=\varphi(M)^{\mathsf T}`$, so $`L`$ is also a left inverse of $`\psi(M^H)`$. The companion nonvanishing result for products $`\pi_f(X)^H\,N\,C_f`$ with $`N`$ left invertible after a ring homomorphism, applied to $`\psi`$ and $`N=M^H`$, gives $`\pi_f(X)^H(M^HC_f)\neq0`$. This matrix is the conjugate transpose of $`C_f^H(M\pi_f(X))`$, which is therefore nonzero.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/KernelDecay.lean#L34-L37)

```lean
lemma Space.coordMatrix_mul_ne_zero (hc : c ≠ 0) (X : GL p (𝔸 E)) {M : Matrix n p _} (h :
  HasLeftInv (M.map φ)ᵀ) :
  ((S.coordMatrix g c).map snd)ᴴ * (M * X.1.map snd) ≠ 0 := fun e ↦ S.mul_coordMatrix_ne_zero (φ :=
  φ.comp starRingAut.toRingHom) hc X (M := Mᴴ) (by convert h; aesop) (by simpa using congr($eᴴ))
```
