---
type: lemma
title: "The upper unitriangular lift lies in the Bessel subgroup"
status: draft
source:
  kind: note
depends_on: [grh_mem_unitri_group, grh_unitri_group_dual_row]
uses_definitions: [grh_lift_unitri, grh_fi_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "liftUnitri_mem_besselU"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "212-213"
  statement_hash: "15624bb690d3"
  proof_hash: "4a5b70bb68e6"
---

## Statement

Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, with $`\rho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Put $`n=\rho+1`$. For every family $`x=(x_{ab})_{0\le a< b< n}`$ of complex numbers, the [lift](../definitions/grh_lift_unitri.md) $`\mathrm{lift}(x)`$ belongs to the Bessel subgroup $`\mathsf U`$ of $`G_1`$.

Here $`G_1`$ is the unitary group of the Hermitian form pairing $`e_i`$ with $`e_i^*`$ for $`0\le i<\rho`$, with Gram matrix $`I`$ on $`X_0=\mathbb C^\kappa`$ and $`-1`$ on the line spanned by $`z`$. The subgroup $`\mathsf U`$ consists of elements whose matrix entries agree with the identity whenever the column level is at most the row level. The [levels](../definitions/grh_fi_level.md) of $`e_i`$, the basis vectors of $`X_0`$ and $`z`$, and $`e_i^*`$ are $`i`$, $`\rho`$, and $`2\rho-i`$, respectively. Form the upper unitriangular matrix with strictly upper entries $`x_{ab}`$ and write it as $`\begin{pmatrix}A&v\\0&1\end{pmatrix}`$, where $`A`$ is $`\rho\times\rho`$. In the block order $`(e_i)_{i<\rho},X_0,z,(e_i^*)_{i<\rho}`$, the matrix of the lift is
```math
L=\begin{pmatrix}
A&0&v&\tfrac12 vv^*D\\
0&I&0&0\\
0&0&1&v^*D\\
0&0&0&D
\end{pmatrix},\qquad D=\mathrm{adj}(A)^*,
```
where $`*`$ denotes conjugate transpose.

## Proof

The lift is an element of $`G_1`$ by definition, so only the entry conditions need checking. The blocks below the block diagonal vanish and the middle block is the identity; $`A`$ is upper unitriangular, and $`D=\mathrm{adj}(A)^*=(A^{-1})^*`$ is lower unitriangular because $`\det A=1`$. Since levels increase along the first block and decrease along the last, these diagonal blocks have identity entries exactly where the column level is at most the row level.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L212-L213)

```lean
/-- For every family x of entries above the diagonal of a (ϱ+1)×(ϱ+1) complex matrix, the lift
of x lies in the subgroup 𝖴 (`Shape.Form.besselU`) of G₁. -/
lemma liftUnitri_mem_besselU : liftUnitri x ∈ besselU := by simp; grind [by simpa using
  (unitriGroup_dual_row (s := liftUnitri x) (by simp [mem_unitriGroup]; lia) <| isLt ·)]
```
