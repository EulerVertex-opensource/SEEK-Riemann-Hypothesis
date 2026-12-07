---
type: theorem
title: "Parabolic induction product of class functions on finite general linear groups"
status: draft
source:
  kind: textbook
  paper_id: macdonald_symmetric_functions
  location: "Ch. IV §3, pp. 273-275 (PDF pp. 284-286): definition of u_1∘...∘u_r, (3.1), and (3.4) with the following sentence"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\mathbb F_q`$ be a finite field, let $`m,n\ge0`$, put $`V=\mathbb F_q^{m+n}`$, and let $`P\subseteq\mathrm{GL}_{m+n}(\mathbb F_q)`$ be the stabilizer of the subspace $`V_m`$ spanned by the first $`m`$ standard basis vectors; its elements are the block upper triangular matrices with diagonal blocks $`g_1\in\mathrm{GL}_m(\mathbb F_q)`$ and $`g_2\in\mathrm{GL}_n(\mathbb F_q)`$. For class functions $`u`$ on $`\mathrm{GL}_m(\mathbb F_q)`$ and $`v`$ on $`\mathrm{GL}_n(\mathbb F_q)`$, let $`u\times v`$ be the function $`p\mapsto u(g_1)v(g_2)`$ on $`P`$, and let

```math
u\circ v=\mathrm{Ind}_P^{\mathrm{GL}_{m+n}(\mathbb F_q)}(u\times v).
```

Then for every $`g\in\mathrm{GL}_{m+n}(\mathbb F_q)`$,

```math
(u\circ v)(g)=\sum_{W}u\bigl(g|_W\bigr)\,v\bigl(g|_{V/W}\bigr),
```

where $`W`$ runs over the $`g`$-stable subspaces of $`V`$ of dimension $`m`$, and $`u(g|_W)`$, $`v(g|_{V/W})`$ denote the values at matrices of the induced endomorphisms of $`W`$ and $`V/W`$ in any bases. With this product, $`R=\bigoplus_{n\ge0}R_n`$, where $`R_n`$ is the space of complex class functions on $`\mathrm{GL}_n(\mathbb F_q)`$ and $`R_0=\mathbb C`$, is a commutative and associative graded $`\mathbb C`$-algebra with unit $`1\in R_0`$. An iterated product $`u_1\circ\dots\circ u_r`$ with $`u_i\in R_{d_i}`$ is the class function induced from the parabolic subgroup of block upper triangular matrices with diagonal block sizes $`d_1,\dots,d_r`$ of the function $`p\mapsto\prod_iu_i(g_{ii})`$ of its diagonal blocks. Frobenius reciprocity holds:

```math
\langle u\circ v,w\rangle_{\mathrm{GL}_{m+n}(\mathbb F_q)}=\langle u\times v,\mathrm{Res}_Pw\rangle_P,
\qquad \langle a,b\rangle_H=\frac1{|H|}\sum_{h\in H}a(h)\overline{b(h)},
```

for every class function $`w`$ on $`\mathrm{GL}_{m+n}(\mathbb F_q)`$.
