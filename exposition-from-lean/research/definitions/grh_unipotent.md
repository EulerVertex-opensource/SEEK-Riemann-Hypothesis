---
type: definition
title: "The unipotent subgroup attached to a grading"
status: draft
depends_on: [grh_grade_of, grh_rat_coord_matrix, grh_space_2, grh_std_form_2, grh_grading_2, grh_graded_gram, grh_graded_blocks]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.unipotent"
  module: "Lib.Weil.Periods.DegreeAndUnipotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeAndUnipotent.lean"
  lines: "56-56"
  statement_hash: "3a6d70edff33"
  proof_hash: "169f422d3170"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`\iota`$ be a finite index set, and let $`\varepsilon\colon\iota\to\mathbb Z^\times`$ be a sign function. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the finite adele ring. The group $`G(E,\varepsilon)`$ is the product of the groups preserving $`\mathrm{diag}(\varepsilon)`$ at the infinite places and the group preserving the identity form over $`\mathbb A_{E,f}`$. For a form matrix $`H`$, preservation means $`g^*Hg=H`$ with $`g`$ invertible and $`*`$ the conjugate transpose for the coefficient involution.

Let $`V=(J,x)`$ be a [space](grh_space_2.md) of the specified signs. Its data are $`J\in\mathrm{Mat}_{\iota\times\iota}(E)`$ and $`x\in\mathrm{GL}_{\iota}(\mathbb A_E)`$, and it is required that $`x^*J_{\mathbb A_E}x=J_{\varepsilon,\mathbb A}`$. Here $`J_{\mathbb A_E}`$ is obtained by applying the diagonal embedding entrywise, and the [standard form](grh_std_form_2.md) $`J_{\varepsilon,\mathbb A}`$ has matrix $`\mathrm{diag}(\varepsilon)`$ at each infinite place and the identity at the finite adeles.

For a set $`X`$, a natural number $`s`$, and $`N\in E`$, let $`Y`$ be a [grading](grh_grading_2.md) of $`V`$ with these parameters. It consists of a bijection $`e=e_Y\colon X\sqcup\{0,\dots,s-1\}\xrightarrow{\sim}\iota`$, the required equality $`J=J_{e,N}`$ with the [graded Gram matrix](grh_graded_gram.md), the required conditions $`N\ne0`$ and $`\overline N=N`$, and an element $`c\in E`$ for which $`c\ne0`$ and $`\overline c=c`$ are required. The Gram matrix is given by the [reindexed block-diagonal matrix](grh_graded_blocks.md) $`J_{e,N}=I_X\oplus_{e,e}B`$, where $`I_X`$ is the identity on $`X`$ and, for $`0\le a,b< s`$,

```math
B_{ab}=\begin{cases}
-N & a+b=s-1\text{ and }a=b,\\
1 & a+b=s-1\text{ and }a\ne b,\\
0 & \text{otherwise}.
\end{cases}
```

Identify $`X`$ and $`\{0,\dots,s-1\}`$ with the two summands of the disjoint union. Write $`d=\mathrm{gr}_Y`$ for the [integer grade](grh_grade_of.md), given by $`d(e(u))=0`$ for $`u\in X`$ and $`d(e(k))=s-1-2k`$ for $`k\in\{0,\dots,s-1\}`$, with the latter expression evaluated in $`\mathbb Z`$. For $`g\in G(E,\varepsilon)`$ write $`M_V(g)=xgx^{-1}`$ for its invertible [adelic matrix in rational coordinates](grh_rat_coord_matrix.md), using the adelic matrix associated to the components of $`g`$. We write $`N_Y\subseteq G(E,\varepsilon)`$ for the unipotent subgroup of $`Y`$, defined by

```math
N_Y
=\left\{g\in G(E,\varepsilon)\mid
\forall i,j\in\iota,\quad d(i)\le d(j)\ \Longrightarrow\ M_V(g)_{ij}=\delta_{ij}\right\}.
```

Here $`\delta_{ij}`$ is the identity matrix entry in $`\mathbb A_E`$. This is the inverse image, under the rational-coordinate homomorphism into $`\mathrm{GL}_{\iota}(\mathbb A_E)`$, of the block upper unitriangular subgroup $`N_{-d}(\mathbb A_E)`$ for the levels $`-d`$. Equivalently, the row-$`i`$, column-$`j`$ entry of $`M_V(g)-I`$ can be nonzero only when the output grade $`d(i)`$ strictly exceeds the input grade $`d(j)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeAndUnipotent.lean#L56-L56)

```lean
/-- The unipotent subgroup of the g in G whose matrix in rational coordinates, minus 1, strictly
raises grades. -/
def unipotent := (unitriangular (-Y.gradeOf ·) _).comap V.ratCoordMatrix.toHomUnits
```
