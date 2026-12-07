---
type: lemma
title: "Equality of frame images and stabilization by the relative element"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frame_image]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frameImage_inv_mul_eq_iff"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "192-193"
  statement_hash: "1acb62602f2d"
  proof_hash: "8331ee953618"
---

## Statement

Let $`R`$ be a commutative ring with involution and let $`\mathfrak{s}=(\rho,\kappa,k_0)`$ be a shape, with $`\rho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Put $`M=\kappa\sqcup\{z\}`$ and $`I=\{0,\ldots,\rho-1\}\sqcup M\sqcup\{0,\ldots,\rho-1\}`$. Let $`T`$ be any $`M\times M`$ matrix over $`R`$ and set
```math
J=\begin{pmatrix}0&0&I_\rho\\0&T&0\\I_\rho&0&0\end{pmatrix},
\qquad G(T)=\{g\in\mathrm{GL}_I(R):g^*Jg=J\},
```
where $`g^*`$ is the conjugate transpose. Let $`F`$ be the $`I\times\{0,\ldots,\rho\}`$ matrix whose columns are the coordinate vectors for the first copy of $`\{0,\ldots,\rho-1\}`$ in order, followed by the coordinate vector for $`z`$. For an $`I\times I`$ matrix $`A`$, let the [frame image](../definitions/grh_frame_image.md) $`A[\ast,f]`$ be the submatrix consisting of the columns at these same indices, in the same order. For every $`s,s'\in G(T)`$, writing group elements as their underlying matrices,
```math
(s^{-1}s')[\ast,f]=1[\ast,f]
\quad\Longleftrightarrow\quad
s[\ast,f]=s'[\ast,f].
```

## Proof

Write $`f(j)\in I`$ for the index of frame column $`j`$. The entry $`F_{kj}`$ equals $`1`$ if $`k=f(j)`$ and equals $`0`$ otherwise. Thus for every $`I\times I`$ matrix $`A`$,
```math
(AF)_{ij}=\sum_{k\in I}A_{ik}F_{kj}=A_{i,f(j)}.
```
By the definition of the frame image as column selection, this gives $`A[\ast,f]=AF`$ and $`1[\ast,f]=F`$. The left side of the desired equivalence is therefore $`s^{-1}(s'F)=F`$, by associativity. Since $`s\in\mathrm{GL}_I(R)`$, we have $`F=s^{-1}(sF)`$. Left multiplication by $`s^{-1}`$ is injective on the rectangular frame matrices because left multiplication by $`s`$ is its inverse. Hence $`s^{-1}(s'F)=s^{-1}(sF)`$ is equivalent to $`s'F=sF`$. By symmetry of equality and the column selection identity, this is equivalent to $`s[\ast,f]=s'[\ast,f]`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L192-L193)

```lean
lemma frameImage_inv_mul_eq_iff : frameImage (s⁻¹ * s').1.1 = frameImage 1 ↔ frameImage s.1.1 =
  frameImage s' := s.1.4 ▸ comm.trans s⁻¹.1.1.mul_right_inj_of_invertible
```
