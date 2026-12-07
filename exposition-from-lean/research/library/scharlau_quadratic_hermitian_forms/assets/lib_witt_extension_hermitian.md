---
type: theorem
title: "Witt's extension theorem for Hermitian forms"
status: draft
source:
  kind: textbook
  paper_id: scharlau_quadratic_hermitian_forms
  location: "Ch. 7, Thm 9.5, §9, p. 269 (PDF p. 279) for char ≠ 2; Thm 9.1, p. 265 (PDF p. 275) with Lemma 6.5, p. 260 (PDF p. 270) for any characteristic; conventions Def. 1.2, p. 236 (PDF p. 246)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a field with a nontrivial involution $`a\mapsto\bar a`$ (a field automorphism of order $`2`$). Let $`V`$ be a finite-dimensional $`F`$-vector space with a nondegenerate Hermitian form $`h`$, that is $`h`$ is linear in the first variable, $`h(y,x)=\overline{h(x,y)}`$, and $`h(x,V)=0`$ only for $`x=0`$. Let $`U\subseteq V`$ be a subspace (not necessarily nondegenerate) and let $`\sigma\colon U\to V`$ be an injective linear map with $`h(\sigma x,\sigma y)=h(x,y)`$ for all $`x,y\in U`$. Then $`\sigma`$ extends to an isometry of $`V`$: there is a linear bijection $`g\colon V\to V`$ with $`h(gx,gy)=h(x,y)`$ for all $`x,y\in V`$ and $`g|_U=\sigma`$.
