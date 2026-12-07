---
type: theorem
title: "Adelic Mahler compactness criterion"
status: draft
source:
  kind: textbook
  paper_id: godement_domaines_fondamentaux
  location: "§2.2, Théorème 1, p. 204, with the constant c from the proof, p. 205, and §1.1 (ii), (iii); stated only for k = Q, the number-field case follows by restriction of scalars to Q (not written in the source)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`k`$ be a number field with adele ring $`\mathbb A_k`$, let $`n\ge1`$, and let $`\mathrm{GL}_n(\mathbb A_k)^1=\{g\in\mathrm{GL}_n(\mathbb A_k):|\det g|_{\mathbb A}=1\}`$, where $`|\cdot|_{\mathbb A}`$ is the product of the normalized local absolute values over all places of $`k`$. For $`y=(y_v)_v\in\mathbb A_k^n`$ put $`H(y)=\prod_v\|y_v\|_v`$, where at a finite place $`\|y_v\|_v`$ is the maximum of the normalized absolute values of the coordinates, at a real place it is the Euclidean norm, and at a complex place it is the square of the Hermitian norm (for $`y=g\xi`$ with $`\xi\in k^n\setminus\{0\}`$ all but finitely many factors equal $`1`$). A subset $`X\subseteq\mathrm{GL}_n(\mathbb A_k)^1`$ has relatively compact image in $`\mathrm{GL}_n(\mathbb A_k)^1/\mathrm{GL}_n(k)`$ if and only if there is $`c>0`$ such that

```math
H(g\xi)\ge c\qquad\text{for all }g\in X\text{ and all }\xi\in k^n\setminus\{0\}.
```
