---
type: definition
title: "Agreement with the string map from positive grades to lower grades"
status: draft
depends_on: [grh_grade_of, grh_string_map, grh_to_adele_2, grh_space_2, grh_grading_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.AgreesWithT"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "28-29"
  statement_hash: "3515c4a7dd44"
  proof_hash: "17a1b1834c05"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ for its adele ring, where $`V_E^\infty`$ is the set of infinite places of $`E`$, with [diagonal embedding](grh_to_adele_2.md) $`\iota\colon E\to\mathbb A_E`$ given by the chosen embeddings at the infinite places and the canonical map at the finite adeles.

Let $`n,n'`$ be finite index sets, let $`\varepsilon\colon n\to\mathbb Z^\times`$ and $`\varepsilon'\colon n'\to\mathbb Z^\times`$, and let $`V`$ and $`V'`$ be the corresponding [spaces](grh_space_2.md) over $`E`$. Each space consists of a square matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ on its index set such that $`x^*\iota(J)x`$ is diagonal with the specified signs at each infinite place and is the identity at the finite adeles. Here $`x^*`$ denotes conjugate transpose.

Fix sets $`X,X'`$ and lengths $`s,s'\in\mathbb N`$. Let $`Y`$ be a [grading](grh_grading_2.md) of $`V`$ with parameters $`(N,X,s)`$, and let $`Y'`$ be a grading of $`V'`$ with parameters $`(N,X',s')`$, for the same $`N\in E`$. The grading $`Y`$ carries a bijection $`e\colon X\sqcup\{0,\dots,s-1\}\to n`$, the required conditions $`N\ne0`$ and $`\overline N=N`$, and a scalar $`c_Y\in E`$ with $`c_Y\ne0`$ and $`\overline{c_Y}=c_Y`$. It requires that, in the indexing given by $`e`$, the Gram matrix of $`V`$ has the identity on $`X`$, zero mixed blocks, and string entry at $`(i,j)`$ equal to $`0`$ unless $`i+j=s-1`$. When $`i+j=s-1`$, that entry is $`-N`$ if $`i=j`$ and $`1`$ otherwise. The grading $`Y'`$ carries the corresponding data for $`V'`$, including its own bijection $`e'`$ and scalar $`c_{Y'}`$. The string indices are the integers $`0\le i< s`$.

Write $`\mathrm{gr}_Y(a)`$ for the [integer grade](grh_grade_of.md) of $`a\in n`$. It is $`0`$ on the indices from $`X`$ and $`s-1-2i`$ on the string index $`i`$, with arithmetic in $`\mathbb Z`$. Define $`\mathrm{gr}_{Y'}`$ by the same rule with $`X'`$ and $`s'`$. Let $`\mathsf T=\mathsf T_{Y,Y'}`$ be the [string map](grh_string_map.md). If the row $`b`$ and column $`a`$ both come from string indices with the same integer value $`i`$, then $`\mathsf T_{ba}=\iota(u_i v_i)`$, where

```math
\begin{aligned}
u_i&=\begin{cases}
1,&\text{if }(s\text{ is odd})\iff(2i+1< s),\\
c_Y,&\text{otherwise},
\end{cases}\\
v_i&=\begin{cases}
-N,&\text{if }2i+1=s,\\
1,&\text{otherwise}.
\end{cases}
\end{aligned}
```

All other entries of $`\mathsf T`$ are zero. For $`w\in\mathrm{Mat}_{n'\times n}(\mathbb A_E)`$, we say that $`w`$ agrees with $`\mathsf T`$ above positive grades if

```math
\forall b\in n'\;\forall a\in n,\qquad
0<\mathrm{gr}_Y(a)\ \Longrightarrow\ \mathrm{gr}_{Y'}(b)<\mathrm{gr}_Y(a)\ \Longrightarrow\ w_{ba}=\mathsf T_{ba}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L28-L29)

```lean
/-- The condition that the matrix w agrees with 𝖳 (`Grading.stringMap`) at all entries (b, a) where
a has positive grade and b has grade below that of a. -/
abbrev Grading.AgreesWithT (w : Matrix ..) := ∀ b a, 0 < Y.gradeOf a → Y'.gradeOf b < Y.gradeOf a →
  w b a = Y.stringMap Y' b a
```
