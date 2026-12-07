---
type: lemma
title: "Block average of a function multiplied by the Hall Möbius function"
status: draft
source:
  kind: note
depends_on: [grh_block_average_mul, grh_is_semisimple_of_mu_ne_zero]
uses_definitions: [grh_hall, grh_moebius, grh_block_average]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Hall.blockAverage_mulMu"
  module: "Lib.LocalGL.Green.CuspidalFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/CuspidalFunction.lean"
  lines: "80-93"
---

## Statement

Let $`k`$ be a finite field, $`\mathrm{Sim}(k)`$ the set of similarity classes of endomorphisms over $`k`$, and $`B\in\mathrm{Hall}(k)`$ a [complex function on similarity classes](../definitions/grh_hall.md). Let $`\mu`$ be the [Hall Möbius function](../definitions/grh_moebius.md) and $`B\cdot\mu`$ the pointwise product. Then for all $`\alpha,\beta\in\mathrm{Sim}(k)`$, the [block average](../definitions/grh_block_average.md) satisfies

```math
\mathrm{Av}(B\cdot\mu)(\alpha,\beta)=\mu(\alpha)\,\mu(\beta)\,B\bigl([\,b\oplus a\,]\bigr),
```

where $`a`$ and $`b`$ are the fixed representatives of $`\alpha`$ and $`\beta`$ (endomorphisms of $`k^m`$ and $`k^n`$), $`b\oplus a`$ is the endomorphism $`(w,v)\mapsto(b(w),a(v))`$ of $`k^n\times k^m`$, and $`[\,\cdot\,]`$ is its similarity class.

## Proof

Write $`1_{\mathrm{Hall}}`$ for the unit of the induction product (the indicator of the class of dimension zero), and recall that $`\mathbf 1`$ is a unit with inverse $`\mu`$, so right multiplication by $`\mathbf 1`$ is injective on $`\mathrm{Hall}(k)`$. For a function $`f`$ on classes, $`(f*\mathbf 1)([g])=\sum_{A}f([g|_A])`$, the sum over the $`g`$-stable subspaces $`A`$.

First, $`\mathrm{Av}\mu(\alpha,\beta)=\mu(\alpha)\mu(\beta)`$. Since $`\mu*\mathbf 1=1_{\mathrm{Hall}}`$ by the defining identity of the Möbius function, and a block triangular endomorphism of $`W\times V`$ has dimension $`\dim W+\dim V`$, the [block average](../definitions/grh_block_average.md) of $`\mu*\mathbf 1`$ is $`1_{\mathrm{Hall}}(\alpha)1_{\mathrm{Hall}}(\beta)`$. On the other hand, [the block average of a product](grh_block_average_mul.md), together with $`\mathrm{Av}\mathbf 1(\gamma,\cdot)=\mathbf 1`$, gives, for an endomorphism $`g`$ and a class $`\beta`$,
```math
\mathrm{Av}(\mu*\mathbf 1)([g],\beta)=\sum_{A}\bigl(\mathrm{Av}\mu([g|_A],\cdot\,)*\mathbf 1\bigr)(\beta).
```
By the stable-subspace sum of the Möbius function, $`\sum_A\mu([g|_A])1_{\mathrm{Hall}}(\beta)=1_{\mathrm{Hall}}([g])1_{\mathrm{Hall}}(\beta)`$ as well. So, for fixed $`\beta`$, the functions $`\gamma\mapsto(\mathrm{Av}\mu(\gamma,\cdot)*\mathbf 1)(\beta)`$ and $`\gamma\mapsto\mu(\gamma)1_{\mathrm{Hall}}(\beta)`$ have the same product with $`\mathbf 1`$; cancelling $`\mathbf 1`$ gives $`\mathrm{Av}\mu(\alpha,\cdot)*\mathbf 1=\mu(\alpha)1_{\mathrm{Hall}}=\mu(\alpha)\,\mu*\mathbf 1`$, and cancelling $`\mathbf 1`$ again gives $`\mathrm{Av}\mu(\alpha,\cdot)=\mu(\alpha)\mu`$.

Next, with $`T_x(w,v)=(b(w),x(w)+a(v))`$ for $`x\in\mathrm{Hom}_k(k^n,k^m)`$, we claim $`\mu([T_x])B([T_x])=\mu([T_x])B([b\oplus a])`$ for every $`x`$. If $`\mu([T_x])\ne0`$, then $`T_x`$ is semisimple by [the semisimplicity of endomorphisms with nonzero Möbius value](grh_is_semisimple_of_mu_ne_zero.md), so the $`T_x`$-stable subspace $`0\times k^m`$ has a $`T_x`$-stable complement $`C`$. The first projection maps $`C`$ isomorphically onto $`k^n`$ and intertwines $`T_x|_C`$ with $`b`$, while $`T_x`$ acts on $`0\times k^m`$ by $`a`$; hence $`T_x`$ is similar to $`b\oplus a`$ and $`[T_x]=[b\oplus a]`$. Averaging over $`x`$ and using the first step,
```math
\mathrm{Av}(B\cdot\mu)(\alpha,\beta)=B([b\oplus a])\mathrm{Av}\mu(\alpha,\beta)=\mu(\alpha)\,\mu(\beta)\,B([b\oplus a]).
```

## Formalization

```lean
@[simp ↓] lemma blockAverage_mulMu a b : B.mulMu.blockAverage a b =
  moebius a * moebius b * B (simClassOf (b.out.2.prodMap a.out.2)) :=
```
