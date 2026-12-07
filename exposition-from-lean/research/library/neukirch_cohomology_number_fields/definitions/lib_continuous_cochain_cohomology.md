---
type: definition
title: "Continuous cochain cohomology of a profinite group"
status: draft
source:
  kind: textbook
  paper_id: neukirch_cohomology_number_fields
  location: "I §2: Definition (1.2.2), p. 13 (PDF p. 27); inhomogeneous cochains and coboundaries, p. 14 (PDF p. 28); H^0, H^1, p. 15 (PDF p. 29); H^2, p. 17 (PDF p. 31); discrete modules: Definition (1.1.7) and Proposition (1.1.8), p. 7-8 (PDF p. 21-22); general topological modules: Definition (2.7.1), p. 137 (PDF p. 151) [2nd edition, electronic version 2.3 (2020)]"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a profinite group and $`A`$ a discrete $`G`$-module. This means $`A`$ is an abelian group with the discrete topology on which $`G`$ acts by group automorphisms, written $`(\sigma,a)\mapsto\sigma a`$, such that the action map $`G\times A\to A`$ is continuous. Equivalently, the stabilizer of every $`a\in A`$ is open in $`G`$. The same definitions apply verbatim to any topological group $`G`$ acting continuously on a discrete abelian group.

For $`n\ge0`$ let $`C^n(G,A)`$ be the group of continuous maps $`x\colon G^n\to A`$ (inhomogeneous cochains), with pointwise addition. Here $`C^0(G,A)=A`$. The coboundary $`\partial^{n}\colon C^n(G,A)\to C^{n+1}(G,A)`$ is

```math
(\partial^{n}x)(\sigma_1,\dots,\sigma_{n+1})=\sigma_1x(\sigma_2,\dots,\sigma_{n+1})+\sum_{i=1}^{n}(-1)^i\,x(\sigma_1,\dots,\sigma_i\sigma_{i+1},\dots,\sigma_{n+1})+(-1)^{n+1}x(\sigma_1,\dots,\sigma_n).
```

One has $`\partial^{n+1}\circ\partial^{n}=0`$. The groups of continuous $`n`$-cocycles and $`n`$-coboundaries are

```math
Z^n(G,A)=\ker\partial^{n},\qquad B^n(G,A)=\mathrm{im}\partial^{n-1}\quad(B^0=0),
```

and the $`n`$-th continuous cohomology group is $`H^n(G,A)=Z^n(G,A)/B^n(G,A)`$.

In low degrees:

- $`(\partial^0a)(\sigma)=\sigma a-a`$ for $`a\in A`$, so $`H^0(G,A)=A^G`$;
- $`Z^1(G,A)`$ is the group of continuous $`x\colon G\to A`$ with $`x(\sigma\tau)=x(\sigma)+\sigma x(\tau)`$ for all $`\sigma,\tau\in G`$, and $`B^1(G,A)=\{\sigma\mapsto\sigma a-a:a\in A\}`$;
- $`(\partial^1x)(\sigma,\tau)=\sigma x(\tau)-x(\sigma\tau)+x(\sigma)`$, so $`B^2(G,A)`$ is the group of maps $`G\times G\to A`$ of this form with $`x\colon G\to A`$ continuous.

If $`A`$ is moreover a module over a commutative ring $`R`$ and $`G`$ acts $`R`$-linearly, then all $`C^n`$, $`Z^n`$, $`B^n`$, $`H^n`$ are $`R`$-modules and the $`\partial^n`$ are $`R`$-linear.
