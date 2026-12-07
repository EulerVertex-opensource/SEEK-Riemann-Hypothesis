---
type: definition
title: "Adelic matrix of the graded string map"
status: draft
depends_on: [grh_graded_blocks, grh_to_adele_2, grh_space_2, grh_grading_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.stringMap"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "23-24"
  statement_hash: "4f948c6d12cf"
  proof_hash: "95146989138f"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a choice of complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, and let $`\iota\colon E\to\mathbb A_E`$ be the [diagonal embedding](grh_to_adele_2.md) given by the $`\Phi_w`$ at the infinite places and the canonical map at the finite adeles.

Let $`n,n'`$ be finite index sets, let $`X,X'`$ be sets, let $`s,s'\in\mathbb N`$, and let $`\varepsilon\colon n\to\mathbb Z^\times`$ and $`\varepsilon'\colon n'\to\mathbb Z^\times`$. Take [spaces](grh_space_2.md) $`V`$ and $`V'`$ over $`E`$ with these index sets and sign functions. Each space consists of a Gram matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$, with $`x^{\mathrm H}\iota(J)x`$ equal to the diagonal sign matrix at each infinite place and the identity at the finite adeles. Here $`\iota(J)`$ is obtained entrywise.

For $`N\in E`$, take [gradings](grh_grading_2.md) $`Y`$ of $`V`$ with parameters $`(N,X,s)`$ and $`Y'`$ of $`V'`$ with parameters $`(N,X',s')`$. Their indexing bijections are $`e\colon X\sqcup\{0,\dots,s-1\}\to n`$ and $`e'\colon X'\sqcup\{0,\dots,s'-1\}\to n'`$. Each grading requires $`N\ne 0`$ and $`\overline N=N`$, and supplies a nonzero conjugation-fixed scalar. In the basis given by its indexing bijection, the Gram matrix has identity on the complementary block and zero mixed blocks. In the string block of length $`m`$, the $`(a,b)`$ entry is zero unless $`a+b+1=m`$. When $`a+b+1=m`$, the entry is $`-N`$ if $`a=b`$ and $`1`$ otherwise.

Write $`c\in E`$ for the scalar supplied by $`Y`$. To define the string map $`\mathsf T_{Y,Y'}`$, first form the matrix over $`E`$ with row indices $`X'\sqcup\{0,\dots,s'-1\}`$ and column indices $`X\sqcup\{0,\dots,s-1\}`$. The $`X'\times X`$ block and both mixed blocks are zero. In the string block, for $`b\in\{0,\dots,s'-1\}`$ and $`a\in\{0,\dots,s-1\}`$, use their underlying natural-number indices and set
```math
B_{b,a}=\begin{cases}
t_a,&b=a,\\
0,&b\ne a,
\end{cases}
\qquad
t_a=\begin{cases}
1,&\bigl(s\text{ is odd}\iff 2a+1< s\bigr),\\
c,&\text{otherwise}
\end{cases}
\cdot
\begin{cases}
-N,&2a+1=s,\\
1,&2a+1\ne s.
\end{cases}
```
Reindex the rows along $`e'`$ and the columns along $`e`$, then apply $`\iota`$ entrywise. We write $`\mathsf T_{Y,Y'}\in\mathrm{Mat}_{n'\times n}(\mathbb A_E)`$ for the result, the adelic matrix of the graded string map. The lengths $`s`$ and $`s'`$ are independent. A source string index with no matching target index contributes a zero column, and if either string is empty the whole matrix is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L23-L24)

```lean
/-- The rational matrix 𝖳: V → V' killing X, with e_a ↦ t_a e'_a on strings; for grade > 0, 0, <
0, t_a = 1, −Nc, c (s odd) or c, none, 1 (s even). -/
noncomputable def Grading.stringMap := (gradedBlocks Y'.indexEquiv Y.indexEquiv 0 (.of fun b a ↦
  ite (b.1 = a) (ite (Odd s ↔ 2 * a + 1 < s) 1 ↑Y.c * ite (2 * a + 1 = s) (-N) 1) 0)).map toAdele
```
