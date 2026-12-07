---
type: definition
title: "Unitary sign frame for the split Hermitian Gram matrix"
status: draft
depends_on: [grh_shape_2, grh_sign_frame, grh_shape_j1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Frame"
  module: "New.DiscreteSeries.BesselExistence"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/BesselExistence.lean"
  lines: "16-17"
  statement_hash: "c8ae234e50d5"
  proof_hash: "c3d46ee87e99"
---

## Statement

Let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md) consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Put $`I=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$, where $`\{0,\ldots,\varrho-1\}`$ is empty for $`\varrho=0`$ and $`\{z\}`$ denotes the singleton summand. In this block order, the [complex Gram matrix](grh_shape_j1.md) $`J_{T_1}`$ associated with $`\mathfrak{s}`$, abbreviated $`J_1`$ below, is

```math
J_{T_1}=\begin{pmatrix}
0&0&I_{\varrho}\\
0&\mathrm{diag}(I_{\kappa},-1)&0\\
I_{\varrho}&0&0
\end{pmatrix}.
```

For a sign function $`\varepsilon:I\to\{-1,1\}`$, a unitary sign frame for $`(\mathfrak{s},\varepsilon)`$, satisfying $`p^*J_1p=\mathrm{diag}(\varepsilon)`$, consists of the following data.

- An element $`p`$ of $`\mathrm{GL}_I(\mathbb C)`$, the group of invertible complex matrices indexed by $`I`$. Write $`P`$ for its underlying matrix.
- It is required that

  $`\displaystyle P^*J_1P=\mathrm{diag}\bigl((\varepsilon(i))_{i\in I}\bigr),`$

  where $`P^*`$ is the conjugate transpose and the diagonal entries are the signs viewed as complex numbers.
- It is required that $`P`$ is unitary, $`P^*P=1`$, for the usual conjugate transpose.

The matrix $`p`$ and the first requirement make $`p`$ a [sign frame](grh_sign_frame.md) for $`J_1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/BesselExistence.lean#L16-L17)

```lean
/-- A fixed unitary matrix p with pᴴJ₁p the diagonal matrix of the signs ε, where J₁ =
`Shape.J₁`. -/
class Frame (𝔰 : Shape) (ε :
  outParam _) extends SignFrame 𝔰.J₁ ε where mem_unitary : p.1 ∈ unitary _
```
