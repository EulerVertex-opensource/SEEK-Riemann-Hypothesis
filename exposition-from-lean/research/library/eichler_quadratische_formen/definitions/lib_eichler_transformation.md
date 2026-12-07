---
type: definition
title: "Eichler transformations"
status: draft
source:
  kind: textbook
  paper_id: eichler_quadratische_formen
  location: "Kap. I, §3 Nr. 1, formulas (3.1)-(3.3), pp. 12-13 (PDF pp. 28-29); standing assumptions p. 2 (PDF p. 18)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`A`$ be a commutative ring with an involution $`a\mapsto a^*`$, let $`V`$ be an $`A`$-module, and let $`h\colon V\times V\to A`$ be a hermitian form: $`h`$ is $`A`$-linear in the second variable, $`h(w,v)^*=h(v,w)`$, hence $`h(aw,v)=a^*h(w,v)`$. Let $`x\in V`$ be isotropic, $`h(x,x)=0`$, let $`u\in V`$ with $`h(x,u)=0`$, and let $`\sigma\in A`$ satisfy

```math
\sigma+\sigma^*=h(u,u).
```

The Eichler transformation $`E(x,u,\sigma)\colon V\to V`$ is

```math
E(x,u,\sigma)(v)=v+h(u,v)\,x-h(x,v)\,(u+\sigma x).
```

It is an isometry of $`(V,h)`$, with inverse $`E(x,-u,\sigma^*)`$. For the trivial involution and a symmetric bilinear form $`h=B`$ with $`2`$ invertible, $`\sigma=Q(u)=\tfrac12B(u,u)`$ and $`E(x,u)=E(x,u,Q(u))`$ is Eichler's transformation of the orthogonal group of the quadratic form $`Q`$. If $`V=A^N`$ and $`h(w,v)=\sum_{k,j}w_k^*J_{kj}v_j`$ for a matrix $`J`$, the matrix of $`E(x,u,\sigma)`$ has entries $`\delta_{ij}+x_i\sum_k u_k^*J_{kj}-(u_i+\sigma x_i)\sum_k x_k^*J_{kj}`$.
