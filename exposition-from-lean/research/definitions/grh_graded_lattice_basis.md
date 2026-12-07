---
type: definition
title: "Graded lattice basis matrix"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "gradedLatticeBasis"
  module: "New.Seesaw.LatticeAndTorsionDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LatticeAndTorsionDefs.lean"
  lines: "16-19"
  statement_hash: "8551bb1adc46"
  proof_hash: "7776350fed73"
---

## Statement

Let $`R`$ be a commutative ring with involution $`r\mapsto\bar r`$, let $`X'`$ and $`\iota`$ be arbitrary sets, and let $`s\in\mathbb N`$. Put $`X=X'\sqcup\{\ast\}`$ and $`F_s=\{0,\ldots,s-1\}`$, with $`F_0=\varnothing`$. Given a bijection $`e:X\sqcup F_s\to\iota`$, units $`a,\pi\in R^\times`$, and a unitary element $`u\in R`$ satisfying $`\bar u u=u\bar u=1`$, we write $`\mathbf B_e(a,\pi,u)`$ for the graded lattice basis matrix, the $`\iota\times\iota`$ matrix $`M=\mathbf B_e(a,\pi,u)`$ over $`R`$ defined by

```math
M_{e(i),e(j)}=\begin{pmatrix}A&0\\ C&D\end{pmatrix}_{i,j}.
```

The block order on both axes is $`X,F_s`$. The $`X\times X`$ block $`A`$ is diagonal. Its diagonal entry is $`1`$ at every index in $`X'`$, and its entry at $`(\ast,\ast)`$ is $`(\bar\pi)^{-1}`$ if $`s`$ is odd and $`1`$ if $`s`$ is even. The $`X\times F_s`$ block is zero. The $`F_s\times X`$ block $`C`$ has zero entries in all columns indexed by $`X'`$. For $`b\in F_s`$, write $`b^{\mathrm{rev}}=s-1-b`$. Then

```math
C_{b,\ast}=\begin{cases}
u(\bar\pi\pi)^{-1} & b=b^{\mathrm{rev}},\\
0 & \text{otherwise}.
\end{cases}
```

The $`F_s\times F_s`$ block $`D`$ is diagonal, with

```math
D_{b,b}=u\begin{cases}
1 & s\text{ is odd},\\
a^{-1} & s\text{ is even and }2b< s,\\
\bar a & s\text{ is even and }2b\ge s.
\end{cases}
```

The comparison $`2b< s`$ uses the natural-number value of $`b`$. The inverses are taken in $`R^\times`$, and the resulting units are viewed as elements of $`R`$. When $`s=0`$, the blocks indexed by $`F_s`$ are empty and $`A`$ is the identity on $`X`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LatticeAndTorsionDefs.lean#L16-L19)

```lean
/-- A basis matrix with string rows multiplied by u: for odd s the identity with column e
replaced by e/π̄ + z/(ππ̄) (e last in X, z middle); for even s diag(1; a⁻¹, …, a⁻¹, ā, …,
ā). -/
noncomputable def gradedLatticeBasis {R X' ι : Type*} {s} [CommRing R] [StarRing R] (e :
  (X' ⊕ Unit) ⊕ Fin s ≃ ι) (a π : Rˣ) (u : unitary R) := reindex e e (fromBlocks (ite (Odd s)
  (diagonal (1 ⊕ᵥ fun _ ↦ (star π)⁻¹.1)) 1) 0 (of fun b ↦ 0 ⊕ᵥ fun _ ↦ ite (b = b.rev)
  (u * (star π * π)⁻¹.1) 0) (diagonal fun b ↦ u * ite (Odd s) 1 (ite (2 * b < s) a⁻¹.1 (star a))))
```
