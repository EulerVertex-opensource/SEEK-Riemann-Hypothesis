---
type: theorem
title: "Cuspidal class functions on matrices over $\\mathbb F_q$ are supported on primary classes"
status: draft
source:
  kind: textbook
  paper_id: zelevinsky_representations_finite_classical
  location: "not found in zelevinsky_representations_finite_classical, nor in Green, Trans. AMS 80 (1955), which has only the special case of the characters I_d[1], p. 431 (checked 2026-11-30); by the researcher's decision (2026-12-01) the manuscript proves it directly instead of citing a source"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\mathbb F_q`$ be a finite field and let $`n\ge1`$. Let $`F\colon M_n(\mathbb F_q)\to\mathbb C`$ be invariant under conjugation by $`\mathrm{GL}_n(\mathbb F_q)`$. Call $`F`$ cuspidal if, for every decomposition $`n=m+m'`$ with $`m,m'\ge1`$ and all $`A\in M_m(\mathbb F_q)`$ and $`B\in M_{m'}(\mathbb F_q)`$,

```math
\sum_{X\in M_{m\times m'}(\mathbb F_q)}F\begin{pmatrix}B&0\\X&A\end{pmatrix}=0 .
```

If $`F`$ is cuspidal and $`g\in M_n(\mathbb F_q)`$ satisfies $`F(g)\ne0`$, then the characteristic polynomial of $`g`$ is a power of a single monic irreducible polynomial: there are a monic irreducible $`P\in\mathbb F_q[X]`$ and an integer $`j\ge1`$ with

```math
\det(X-g)=P^{\,j}.
```

The same holds for class functions on $`\mathrm{GL}_n(\mathbb F_q)`$, with $`A`$ and $`B`$ invertible in the definition of cuspidality; there the condition is the vanishing of the constant terms $`\sum_{u\in U}F(lu)`$ along the maximal parabolic subgroups $`P=LU`$ for every $`l\in L`$, and it implies the same vanishing along every proper parabolic subgroup. The reason is that when $`\det(X-g)=f_1f_2`$ with $`f_1,f_2`$ nonconstant and coprime, $`g`$ is conjugate to $`\mathrm{diag}(g_2,g_1)`$ with $`\det(X-g_i)=f_i`$, and every block matrix $`\begin{pmatrix}g_2&0\\Y&g_1\end{pmatrix}`$ is conjugate to $`\mathrm{diag}(g_2,g_1)`$, so the sum above equals $`q^{mm'}F(g)`$.
