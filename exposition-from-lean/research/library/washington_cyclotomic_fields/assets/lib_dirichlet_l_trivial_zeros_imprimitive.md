---
type: theorem
title: "Zeros of Dirichlet $L$-functions at negative integers, for imprimitive characters"
status: draft
source:
  kind: textbook
  paper_id: washington_cyclotomic_fields
  location: "Euler-factor relation: §11.1, p. 206 (PDF p. 220); zero pattern for primitive chi: Ch. 4, p. 31 (PDF p. 45) with Theorem 4.2, p. 32 (PDF p. 46)"
depends_on: [lib_dirichlet_l_values_negative_integers]
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`N\ge1`$ and let $`\chi`$ be a Dirichlet character modulo $`N`$, not necessarily primitive, with $`L(s,\chi)=\sum_{m\ge1}\chi(m)m^{-s}`$ continued meromorphically to $`\mathbb C`$. Let $`\chi^*`$ be the primitive character inducing $`\chi`$. Then

```math
L(s,\chi)=L(s,\chi^*)\prod_{p\mid N}\bigl(1-\chi^*(p)p^{-s}\bigr)
```

as meromorphic functions on $`\mathbb C`$, and the Euler factors are nonzero at every $`s=-e`$ with $`e\ge1`$ an integer. Consequently, for every integer $`e\ge1`$,

```math
L(-e,\chi)=0\quad\Longleftrightarrow\quad\chi(-1)=(-1)^{e}.
```
