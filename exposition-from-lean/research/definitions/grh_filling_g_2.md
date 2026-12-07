---
type: definition
title: "Unitary group of the filling form"
status: draft
depends_on: [grh_rat_middle, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.G"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "82-82"
  statement_hash: "cc61f27739dc"
  proof_hash: "6caec6acaf0c"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, at each infinite place, of a complex embedding inducing that place. Let $`\mathfrak{s}`$ be a shape with hyperbolic rank $`\varrho`$, finite index set $`\kappa`$, and distinguished index $`k_0\in\kappa`$. Fix a [filling datum](grh_filling_2.md) $`S`$ over $`E`$ of shape $`\mathfrak{s}`$, and let $`R`$ be a commutative ring with involution $`r\mapsto\overline r`$. Write $`N_R`$ for the image of the prime $`N`$ of $`S`$ under the canonical map $`\mathbb N\to R`$.

Put $`F=\{j\in\mathbb N:j<\varrho\}`$ and $`B=F\sqcup((\kappa\sqcup\{z\})\sqcup F)`$. In the order given by the first copy of $`F`$, the middle block $`\kappa\sqcup\{z\}`$, and the last copy of $`F`$, the Gram matrix is

```math
J=\begin{pmatrix}0&0&I_F\\0&\mathrm{diag}(I_\kappa,-N_R)&0\\I_F&0&0\end{pmatrix}.
```

Here each $`I`$ denotes the identity matrix on its indicated index set, and the entry at $`z`$ is the scalar $`-N_R`$; the middle block is the [standard Gram matrix of the middle summand](grh_rat_middle.md) $`T_{S,R}`$. Thus the two copies of $`F`$ are paired by matching indices. We write $`G_S(R)`$ for the subgroup

```math
G_S(R)=\{g\in\mathrm{GL}_B(R):g^{\mathrm H}Jg=J\},
\qquad (g^{\mathrm H})_{ij}=\overline{g_{ji}}.
```

The ambient group consists of the invertible $`B\times B`$ matrices over $`R`$. The subgroup inherits matrix multiplication, the identity matrix, and matrix inversion. The same formula applies when $`N_R`$ is zero or a nonunit.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L82-L82)

```lean
/-- For a commutative ring R with involution, the unitary group over R of the form made of ϱ
hyperbolic pairs and the middle Gram matrix `Filling.ratMiddle`. -/
abbrev G [StarRing R] := (S.ratMiddle R).G
```
