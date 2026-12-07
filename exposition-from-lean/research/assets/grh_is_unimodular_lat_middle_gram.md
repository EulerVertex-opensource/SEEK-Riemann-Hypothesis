---
type: lemma
title: "Unimodularity of the middle Gram matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_lat_middle_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isUnimodular_latMiddleGram"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "148-150"
  statement_hash: "99c92c98ff98"
  proof_hash: "bf00fb8cf9d1"
---

## Statement

Let $`A`$ be a commutative ring with involution $`a\mapsto a^*`$, and let $`R\subseteq A`$ be a subring. For every shape $`\mathfrak{s}=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$, and every $`N\in A`$ satisfying $`N\in R`$ and $`N^*=N`$, the [lattice-basis middle Gram matrix](../definitions/grh_lat_middle_gram.md) $`G=T^{\mathrm{lat}}_{\mathfrak s}(N)`$ is Hermitian and belongs to the image of $`\mathrm{GL}_{I}(R)\to\mathrm{GL}_{I}(A)`$ under the inclusion $`R\hookrightarrow A`$, identifying invertible matrices with their underlying matrices. Here $`I=\kappa\sqcup\{z\}`$ with $`z`$ the extra index. The $`\kappa\times\kappa`$ block is diagonal with entry $`0`$ at $`k_0`$ and $`1`$ elsewhere. The entries $`G_{k_0,z}`$ and $`G_{z,k_0}`$ are both $`-1`$, all other entries joining $`z`$ to $`\kappa`$ are zero, and $`G_{z,z}=-N`$.

## Proof

The matrix $`G`$ is symmetric. Its entries are fixed by the involution because the involution fixes $`0`$, $`1`$, and $`-1`$, and $`N^*=N`$ implies $`(-N)^*=-N`$. Thus its conjugate transpose equals $`G`$.

Since $`N\in R`$, the displayed entries define a matrix over $`R`$ whose image in $`A`$ is $`G`$. With respect to the decomposition into the coordinates indexed by $`\kappa\setminus\{k_0\}`$ and the two coordinates ordered as $`(k_0,z)`$, this matrix is block diagonal. Its first block is the identity and its second block is $`B`$. Over $`R`$, set

```math
B=\begin{pmatrix}0&-1\\-1&-N\end{pmatrix},
\qquad
D=\begin{pmatrix}N&-1\\-1&0\end{pmatrix}.
```

Direct multiplication gives

```math
BD=\begin{pmatrix}1&0\\-N+N&1\end{pmatrix}=I_2,
\qquad
DB=\begin{pmatrix}1&-N+N\\0&1\end{pmatrix}=I_2.
```

The block diagonal matrix with the identity on the first block and $`D`$ on the second is therefore a two-sided inverse over $`R`$. This also covers $`\kappa=\{k_0\}`$, when only the two-coordinate block occurs. The resulting element of $`\mathrm{GL}_{I}(R)`$ maps to an element of the image of $`\mathrm{GL}_I(R)`$ in $`\mathrm{GL}_I(A)`$ with underlying matrix $`G`$, since that image is by definition the range of the map induced by the subring inclusion. Together with the Hermitian identity, this shows that $`G`$ is Hermitian unimodular over $`R`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L148-L150)

```lean
lemma isUnimodular_latMiddleGram [StarRing A] 𝔰 {N : A} (h : N ∈ R ∧ star N = N) : IsUnimodular R
  (latMiddleGram 𝔰 N) := by use ?_, ⟨latMiddleGram 𝔰 N, latMiddleGram 𝔰 0 + diagonal (Pi.single
  (inl 𝔰.k₀) N), ?_, ?_⟩ <;> aesop (add simp [latMiddleGram, mul_apply, diagonal, mem_intGL])
```
