---
type: definition
title: "Terminal grading with an empty string"
status: draft
depends_on: [grh_grading_2, grh_space_y, grh_data_n_2, grh_init_index, grh_last_index_equiv, grh_graded_gram]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.lastGrading"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "200-202"
  statement_hash: "6e743c2ea06e"
  proof_hash: "0006311ec353"
---

## Statement

For parameters $`P`$, admissible data $`D`$ for $`P`$, a natural number $`M`$, and an equality $`m=M`$, where $`m`$ is the number of theta lifts, we write $`\mathcal Y_m`$ for the [grading](grh_grading_2.md) of the [chosen space](grh_space_y.md) $`Y_M`$ with base index set the [initial basis indices](grh_init_index.md) $`\mathrm{Fin}(n_M-1)`$, an empty string, and distinguished scalar $`1`$.

Write $`E`$ for the CM field of $`D`$, $`\nu`$ for the [level prime](grh_data_n_2.md) $`N`$ viewed in $`E`$, $`I_j`$ for the basis index set of $`Y_j`$, and
```math
\mathrm{Fin}(n_j-1)=\bigl\{0,\ldots,\max\{k+j(t+1)-1,0\}-1\bigr\}.
```
Here $`n_j=k+j(t+1)`$, and the maximum records truncated natural-number subtraction. Let
```math
\ell:I_m\xrightarrow{\ \sim\ }\mathrm{Fin}(n_m-1)
```
be the [fixed bijection](grh_last_index_equiv.md). At $`M=m`$, the definition is the following grading of $`Y_m`$ with parameters $`(\nu,\mathrm{Fin}(n_m-1),0)`$:

- Its index bijection is

  $`\displaystyle q:\mathrm{Fin}(n_m-1)\sqcup\varnothing\xrightarrow{\ \sim\ } I_m, \qquad q(i)=\ell^{-1}(i).`$

  There are no elements in the second summand, so $`q`$ is $`\ell^{-1}`$ on the first summand.
- It is required that the Gram matrix of $`Y_m`$ satisfies

  $`\displaystyle J_{Y_m}=J_{q,\nu}.`$

  Explicitly, this is the identity matrix on $`I_m`$: the [graded Gram matrix](grh_graded_gram.md) $`J_{q,\nu}`$ transports the block matrix with identity block on $`\mathrm{Fin}(n_m-1)`$ and an empty second block along $`q`$. Its entries are $`1`$ when the two indices agree and $`0`$ otherwise.
- It is required that

  $`\displaystyle \nu\ne0,\qquad \overline{\nu}=\nu.`$

- Its distinguished scalar is the element

  $`\displaystyle c=1\in\{z\in E:z\ne0\ \text{and}\ \overline z=z\}.`$

  For general $`M`$ and the supplied equality $`m=M`$, $`\mathcal Y_m`$ is this entire grading transported along that equality, giving a grading of $`Y_M`$ with parameters $`(\nu,\mathrm{Fin}(n_M-1),0)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L200-L202)

```lean
def Data.lastGrading {M} (e : D.m = M) : Grading (D.spaceY M) D.N (D.InitIndex M) 0 := e ▸ by
  use .trans (.sumEmpty ..) D.lastIndexEquiv.symm,
    D.isStd_spaceY.std_induction (funext₂ ?_), ?_, 1 <;> simp [gradedGram, ne]
```
