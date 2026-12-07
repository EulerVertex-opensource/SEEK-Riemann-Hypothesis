---
type: definition
title: "Stability under left and right Bessel unipotent translations"
status: draft
depends_on: [grh_filling_2, grh_filling_g_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.IsStable"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "400-400"
  statement_hash: "9ce5a7384497"
  proof_hash: "c78c3223ed6b"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Fix a shape $`\mathfrak{s}=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$, and let $`S`$ be a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak{s}`$. Write $`N`$ for the prime of $`S`$ and let $`T\subseteq G_S(E)`$.

Here $`G_S(E)`$ is the [unitary group of the filling form](grh_filling_g_2.md), the group of invertible matrices over $`E`$ preserving the Hermitian Gram matrix

```math
J=\begin{pmatrix}0&0&I_\varrho\\0&D&0\\I_\varrho&0&0\end{pmatrix},
\qquad D=\mathrm{diag}(I_\kappa,-N),
```

so its elements satisfy $`g^*Jg=J`$, where $`g^*`$ is the conjugate transpose for the CM involution of $`E`$. The first and last blocks are each indexed by $`i=0,\ldots,\varrho-1`$, and the middle block is indexed by $`\kappa`$ together with one extra index for the entry $`-N`$. The Bessel unipotent subgroup $`\mathsf U(E)`$ consists of the elements of $`G_S(E)`$ that are block upper triangular with identity diagonal blocks when indices are grouped and ordered by increasing level. The levels are $`i`$ on the first block, $`\varrho`$ on the entire middle block, and $`2\varrho-i`$ on the last block.

We say that $`T`$ is stable under $`\mathsf U(E)`$ on both sides if

```math
\forall u\in \mathsf U(E),\quad \forall u'\in \mathsf U(E),\quad \forall\gamma\in G_S(E),\qquad
u^{-1}\gamma u'\in T\ \Longleftrightarrow\ \gamma\in T.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L400-L400)

```lean
/-- A set T of rational elements is stable if u⁻¹γu' ∈ T for all γ ∈ T and all rational points
u, u' of 𝖴. -/
def IsStable := ∀ᵉ (u ∈ besselU) (u' ∈ besselU) (γ), u⁻¹ * γ * u' ∈ T ↔ γ ∈ T
```
