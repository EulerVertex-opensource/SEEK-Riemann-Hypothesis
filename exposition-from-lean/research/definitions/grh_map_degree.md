---
type: definition
title: "Degree of a target–source index pair"
status: draft
depends_on: [grh_grade_of, grh_space_2, grh_to_adele_2, grh_std_form_2, grh_grading_2, grh_graded_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.mapDegree"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "33-33"
  statement_hash: "53b07a075e9a"
  proof_hash: "8b337ed2413a"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_w\colon E\to\mathbb C`$ inducing each infinite place $`w`$. Let $`n`$ be a finite source index set, and let $`n'`$ and $`X`$ be arbitrary index sets. Fix $`s\in\mathbb N`$, $`\varepsilon\colon n\to\mathbb Z^\times`$, and $`N\in E`$.

Let $`V`$ be a [space](grh_space_2.md) over $`E`$ indexed by $`n`$ with sign function $`\varepsilon`$. Its data are a matrix $`J`$ over $`E`$ with rows and columns indexed by $`n`$ and an invertible matrix $`x\in\mathrm{GL}_{n}(\mathbb A_E)`$ satisfying

```math
x^{\mathrm H}\iota(J)x=J_{\varepsilon,\mathbb A}.
```

Here $`x^{\mathrm H}`$ is the conjugate transpose, and the [diagonal embedding](grh_to_adele_2.md) $`\iota\colon E\to\mathbb A_E`$ is applied entrywise. The adelic embedding uses $`\Phi_w`$ at each infinite place and the canonical diagonal embedding into the finite adeles. The [standard form](grh_std_form_2.md) $`J_{\varepsilon,\mathbb A}`$ is diagonal, with entries $`\varepsilon(a)`$ for $`a\in n`$ at each infinite place and the identity matrix at the finite places.

Let $`Y`$ be a [grading](grh_grading_2.md) of $`V`$ with parameters $`N`$, $`X`$, and $`s`$. It consists of a bijection $`e\colon X\sqcup\{0,\dots,s-1\}\to n`$, the required equality $`J=J_{e,N}`$ with the [graded Gram matrix](grh_graded_gram.md) described below, the required conditions $`N\ne 0`$ and $`\overline N=N`$, and an element $`c\in E`$ with $`c\ne 0`$ and $`\overline c=c`$. The bar denotes the field's conjugation. The string indices are $`0\le i< s`$. The matrix $`J_{e,N}`$ is specified in the labels of the disjoint union, so the entry for labels $`u,v`$ is at row $`e(u)`$ and column $`e(v)`$. On $`X\times X`$ it is the identity, and both blocks between the two summands are zero. On $`\{0,\dots,s-1\}\times\{0,\dots,s-1\}`$ its entry at labels $`i,j`$ is

```math
\begin{cases}
-N & \text{if } i+j=s-1 \text{ and } i=j,\\
1 & \text{if } i+j=s-1 \text{ and } i\ne j,\\
0 & \text{otherwise}.
\end{cases}
```

Given any target weight function $`d\colon n'\to\mathbb Z`$, we write $`\deg_{Y,d}\colon n'\times n\to\mathbb Z`$ for the degree of an index pair, defined by

```math
\deg_{Y,d}(b,a)=d(b)-\mathrm{gr}_Y(a),\qquad
\mathrm{gr}_Y(a)=
\begin{cases}
0 & \text{if }e^{-1}(a)\text{ belongs to the }X\text{ summand},\\
s-1-2i & \text{if }e^{-1}(a)\text{ is the string index }i\in\{0,\dots,s-1\},
\end{cases}
```

where $`\mathrm{gr}_Y`$ is the [integer grade](grh_grade_of.md). The grade and the degree use integer arithmetic. If $`s=0`$, the string is empty and the degree is $`d(b)`$ for every $`(b,a)\in n'\times n`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L33-L33)

```lean
/-- For weights d on the target basis and an index pair (b,a), the integer d(b) minus the grade
of a in Y. -/
abbrev Grading.mapDegree (r : _ × _) := d r.1 - Y.gradeOf r.2
```
