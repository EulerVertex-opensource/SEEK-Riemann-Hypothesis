---
type: definition
title: "Blattner parameter (lowest $K$-type) of a discrete series parameter"
status: draft
source:
  kind: textbook
  paper_id: knapp_representation_semisimple
  location: "Theorem 9.20 and Terminology, Ch. IX §7, p. 310 (PDF p. 330); minimal K type: Ch. XV §1, Example (1), pp. 626-627 (PDF pp. 646-647)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a connected linear reductive group with maximal compact subgroup $`K`$, and suppose that $`\mathrm{rank}G=\mathrm{rank}K`$, so that a maximal torus $`T`$ of $`K`$ is a compact Cartan subgroup of $`G`$. Write $`\mathfrak g,\mathfrak k,\mathfrak t`$ for the Lie algebras of $`G,K,T`$, respectively. Let $`\Delta=\Delta(\mathfrak g_{\mathbb C},\mathfrak t_{\mathbb C})`$ be the set of roots, and write $`\Delta_K`$ for the compact roots (the roots of $`\mathfrak k_{\mathbb C}`$) and $`\Delta_n=\Delta\setminus\Delta_K`$ for the noncompact roots.

Use a Weyl-invariant inner product $`\langle\cdot,\cdot\rangle`$ on $`i\mathfrak t^*`$. Let $`\lambda\in i\mathfrak t^*`$ be a Harish-Chandra parameter: $`\lambda`$ is nonsingular, that is, $`\langle\lambda,\alpha\rangle\ne0`$ for every $`\alpha\in\Delta`$, and $`\lambda+\delta`$ is analytically integral for $`T`$, where $`\delta`$ is half the sum of the roots in the positive system

```math
\Delta^+=\{\alpha\in\Delta:\langle\lambda,\alpha\rangle>0\}.
```

Put

```math
\delta_K=\frac12\sum_{\alpha\in\Delta^+\cap\Delta_K}\alpha,\qquad \delta_n=\frac12\sum_{\alpha\in\Delta^+\cap\Delta_n}\alpha,
```

so that $`\delta=\delta_K+\delta_n`$.

**Definition.** The Blattner parameter of $`\lambda`$ is

```math
\Lambda=\lambda+\delta_n-\delta_K=\lambda+\delta-2\delta_K .
```

It is analytically integral for $`T`$ and dominant for $`\Delta^+\cap\Delta_K`$. The irreducible representation of $`K`$ with highest weight $`\Lambda`$ is called the lowest $`K`$-type of the discrete series representation with Harish-Chandra parameter $`\lambda`$ (by a theorem of Schmid it occurs in that representation with multiplicity one).

**The case $`G=\mathrm U(p,q)`$.** Let $`N=p+q`$, let $`K=\mathrm U(p)\times\mathrm U(q)`$, and let $`T`$ be the diagonal torus, so that weights are identified with $`N`$-tuples $`(a_1,\dots,a_N)`$ via $`\mathrm{diag}(z_1,\dots,z_N)\mapsto\prod_jz_j^{a_j}`$. The roots are $`e_i-e_j`$ for $`i\ne j`$, and $`e_i-e_j`$ is compact exactly when $`i`$ and $`j`$ lie in the same block $`\{1,\dots,p\}`$ or $`\{p+1,\dots,N\}`$. A Harish-Chandra parameter is a tuple $`\lambda=(\lambda_1,\dots,\lambda_N)`$ of pairwise distinct numbers with $`\lambda_i\in\mathbb Z+\frac{N-1}2`$. Then for each $`i`$

```math
2\delta_i=\#\{j:\lambda_j<\lambda_i\}-\#\{j:\lambda_j>\lambda_i\},\qquad
2(\delta_K)_i=\#\{j\sim i:\lambda_j<\lambda_i\}-\#\{j\sim i:\lambda_j>\lambda_i\},
```

where $`j\sim i`$ means that $`j`$ lies in the same block as $`i`$, and the Blattner parameter is the integer tuple

```math
\Lambda_i=\lambda_i+\delta_i-2(\delta_K)_i\qquad(1\le i\le N).
```
