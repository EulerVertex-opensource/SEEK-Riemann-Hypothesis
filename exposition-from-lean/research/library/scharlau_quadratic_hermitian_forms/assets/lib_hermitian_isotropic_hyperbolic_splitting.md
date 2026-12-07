---
type: theorem
title: "A totally isotropic subspace lies in a hyperbolic subspace that splits off"
status: draft
source:
  kind: textbook
  paper_id: scharlau_quadratic_hermitian_forms
  location: "Ch. 7, Cor. 9.2(iii), p. 268 (PDF p. 278); proof of Thm 9.5 (totally isotropic case), p. 270 (PDF p. 280); Thm 7.3, p. 262 (PDF p. 272); Lemma 6.5, p. 260 (PDF p. 270)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a field with a nontrivial involution $`a\mapsto\bar a`$ (a field automorphism of order $`2`$). Let $`V`$ be a finite-dimensional $`F`$-vector space with a nondegenerate Hermitian form $`h`$, that is $`h`$ is linear in the first variable, $`h(y,x)=\overline{h(x,y)}`$, and $`h(x,V)=0`$ only for $`x=0`$. Let $`W\subseteq V`$ be a totally isotropic subspace, $`h(W,W)=0`$, with basis $`w_1,\dots,w_r`$. Then there are $`w_1',\dots,w_r'\in V`$ with
```math
h(w_i,w_j')=\delta_{ij},\qquad h(w_i',w_j')=0\qquad(1\le i,j\le r).
```
The span $`H`$ of $`w_1,\dots,w_r,w_1',\dots,w_r'`$ is a nondegenerate hyperbolic subspace of dimension $`2r`$ containing $`W`$, and $`V=H\perp H^\perp`$ with $`H^\perp`$ nondegenerate.
