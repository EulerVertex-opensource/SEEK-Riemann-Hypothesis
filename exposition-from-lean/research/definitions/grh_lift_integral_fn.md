---
type: definition
title: "Linear lift of matrix functions by zero outside the subring"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "liftIntegralFn"
  module: "Lib.General.LinearAlgebra.ColumnLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ColumnLattices.lean"
  lines: "164-166"
  statement_hash: "0a2511d5cd5e"
  proof_hash: "9c10f7603f75"
---

## Statement

Let $`A`$ be a commutative ring, $`R`$ a subring of $`A`$, $`m`$ and $`n`$ finite index sets for rows and columns, respectively, and $`B`$ any set. For each function $`\pi:R\to B`$, we write $`\mathrm{infl}_\pi`$ for the $`\mathbb C`$-linear map

```math
\mathrm{infl}_\pi:\bigl(\mathrm{Mat}_{m\times n}(B)\to\mathbb C\bigr)\longrightarrow\bigl(\mathrm{Mat}_{m\times n}(A)\to\mathbb C\bigr),
```

where both function spaces have pointwise addition and scalar multiplication. For $`f:\mathrm{Mat}_{m\times n}(B)\to\mathbb C`$ and $`S\in\mathrm{Mat}_{m\times n}(A)`$, it is given by

```math
(\mathrm{infl}_\pi f)(S)=
\begin{cases}
f\!\left(\bigl(\pi(S_{ij})\bigr)_{i\in m,\,j\in n}\right), & \text{if }S_{ij}\in R\text{ for all }i\in m,\ j\in n,\\
0, & \text{otherwise}.
\end{cases}
```

In the first branch, each $`S_{ij}`$ is regarded as an element of $`R`$, so $`\pi(S_{ij})`$ is defined. If either index set is empty, the membership condition holds vacuously. The map is linear: $`\mathrm{infl}_\pi(f+g)=\mathrm{infl}_\pi(f)+\mathrm{infl}_\pi(g)`$ and $`\mathrm{infl}_\pi(c\cdot f)=c\cdot \mathrm{infl}_\pi(f)`$ for all input functions $`f,g`$ and all $`c\in\mathbb C`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ColumnLattices.lean#L164-L166)

```lean
/-- For π : R → B, the ℂ-linear map sending a function f on matrices over B to the function on
matrices S over A that is f(πS) for S integral, else 0. -/
noncomputable def liftIntegralFn {B} (π : R → B) [Fintype m] :=
  IsLinearMap.mk' (R := ℂ) (fun (f : _ → ℂ) (S
  : Matrix m n A) ↦ if h : ∀ i j, S i j ∈ R then f (of (π ⟨_, h · ·⟩)) else 0) ⟨by aesop, by aesop⟩
```
