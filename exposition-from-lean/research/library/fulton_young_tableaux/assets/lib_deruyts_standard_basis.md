---
type: theorem
title: "Products of minors of semistandard tableaux are linearly independent"
status: draft
source:
  kind: textbook
  paper_id: fulton_young_tableaux
  location: "§8.1, (6)-(7) p. 109, Theorem 1 and proof p. 110, Corollary of proof and (8) p. 111, Exercises 4-5 p. 112 (PDF pp. 119-122); §8.2 Theorem 2, p. 114 (PDF p. 124)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`m\ge1`$, let $`Z=(Z_{i,j})_{1\le i\le m,\,j\ge1}`$ be a matrix of independent indeterminates, and let $`\lambda`$ be a partition with at most $`m`$ parts. For a filling $`T`$ of the Young diagram of $`\lambda`$ with entries in $`\{1,\dots,m\}`$ and a column of $`T`$ with entries $`i_1,\dots,i_p`$ read from top to bottom, let $`D`$ be the determinant of the $`p\times p`$ matrix $`(Z_{i_r,s})_{1\le r,s\le p}`$, and let $`D_T\in\mathbb C[Z]`$ be the product of these determinants over all columns of $`T`$. Then the polynomials $`D_T`$, as $`T`$ ranges over the Young tableaux of shape $`\lambda`$ with entries in $`\{1,\dots,m\}`$ whose rows weakly increase and whose columns strictly increase (Fulton's Young tableaux, often called semistandard), are linearly independent. They form a basis of the subspace $`D_\lambda`$ of $`\mathbb C[Z]`$ spanned by all $`D_T`$ of shape $`\lambda`$, which is stable under the substitutions $`Z\mapsto gZ`$ for $`g\in\mathrm{GL}_m(\mathbb C)`$. It is an irreducible representation of $`\mathrm{GL}_m(\mathbb C)`$ under $`(g\cdot f)(Z)=f(g^{\mathsf T}Z)`$; equivalently, it has no nonzero proper subspace stable under these substitutions.
