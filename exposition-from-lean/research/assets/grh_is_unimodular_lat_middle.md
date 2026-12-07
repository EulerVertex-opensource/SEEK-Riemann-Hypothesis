---
type: lemma
title: "Unimodularity of the middle lattice Gram matrix"
status: draft
source:
  kind: note
depends_on: [grh_is_unimodular_lat_middle_gram]
uses_definitions: [grh_lat_middle, grh_filling_2, grh_lat_middle_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.isUnimodular_latMiddle"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "108-109"
  statement_hash: "2803eedb55b3"
  proof_hash: "9baa2ece8dd1"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a chosen complex embedding inducing each infinite place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak s`$ over $`E`$, with natural-number component $`N`$. Let $`F`$ be a commutative ring with involution and let $`R\subseteq F`$ be any unital subring.

Set $`I=\kappa\sqcup\{\bullet\}`$ and $`J=\kappa\setminus\{k_0\}`$. The [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md) $`T=T^{\mathrm{lat}}_{S,F}`$, indexed by $`I`$, has the following block form under the decomposition into $`J`$ and the ordered pair $`(k_0,\bullet)`$, where $`N_F`$ is the image of $`N`$ in $`F`$.

```math
T=\mathrm{diag}\!\left(I_J,\begin{pmatrix}0&-1\\-1&-N_F\end{pmatrix}\right).
```

Then $`T`$ is Hermitian unimodular over $`R`$. Its conjugate transpose equals $`T`$, and it is the underlying matrix of an element in the image of $`\mathrm{GL}_I(R)\to\mathrm{GL}_I(F)`$.

## Proof

By the definitions of $`T^{\mathrm{lat}}_{S,F}`$ and of the [lattice-basis middle Gram matrix](../definitions/grh_lat_middle_gram.md) $`T^{\mathrm{lat}}_{\mathfrak s}(N_F)`$, the block on $`\kappa`$ is diagonal with entry $`0`$ at $`k_0`$ and $`1`$ at every other index. The column and row connecting $`\kappa`$ to $`\bullet`$ each have entry $`-1`$ at $`k_0`$ and $`0`$ elsewhere. The entry at $`(\bullet,\bullet)`$ is $`-N_F`$. This gives the displayed block form. The involution fixes $`1`$ and preserves addition and negation, so it fixes every entry of $`T`$. Since $`T`$ is symmetric, its conjugate transpose equals $`T`$.

Write $`N_R`$ for the image of $`N`$ in $`R`$. The unital inclusion $`R\hookrightarrow F`$ sends $`N_R`$ to $`N_F`$. Over $`R`$, the two matrices

```math
B=\begin{pmatrix}0&-1\\-1&-N_R\end{pmatrix},\qquad C=\begin{pmatrix}N_R&-1\\-1&0\end{pmatrix}
```

satisfy $`BC=I_2`$. The diagonal entries of the product are both $`1`$, and the off-diagonal entries are $`0`$ and $`-N_R+N_R=0`$. Transposing this equality gives $`CB=I_2`$ because both matrices are symmetric and $`R`$ is commutative. Thus $`\mathrm{diag}(I_J,B)`$ is invertible over $`R`$ with inverse $`\mathrm{diag}(I_J,C)`$. Its image under the map induced by $`R\hookrightarrow F`$ has underlying matrix $`T`$. By the definition of the integral general linear group, this image belongs to $`\mathrm{GL}_I(R)`$, viewed inside $`\mathrm{GL}_I(F)`$. Together with the conjugate-transpose equality, this gives both clauses of Hermitian unimodularity of $`T`$ over $`R`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L108-L109)

```lean
lemma isUnimodular_latMiddle [StarRing F] {R} :
  IsUnimodular R (S.latMiddle F) := by simp [isUnimodular_latMiddleGram]
```
