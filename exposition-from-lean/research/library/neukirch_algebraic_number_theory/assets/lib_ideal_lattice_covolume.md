---
type: theorem
title: "Covolume of an ideal lattice in Minkowski space"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. I, Prop. (5.2), p. 31 (PDF p. 47); Minkowski space K_R and Prop. (5.1), p. 30 (PDF p. 46); canonical vs Lebesgue measure, p. 31 (PDF p. 47)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field of degree $`n=r+2s`$, with $`r`$ real embeddings and $`s`$ pairs of complex conjugate embeddings, and let $`d_K`$ be its discriminant. Let $`K_{\mathbb R}=\{(z_\tau)\in\prod_\tau\mathbb C : z_{\bar\tau}=\overline{z_\tau}\}`$ be the Minkowski space, where $`\tau`$ runs over the embeddings $`K\to\mathbb C`$, and let $`j\colon K\to K_{\mathbb R}`$, $`a\mapsto(\tau a)_\tau`$. Identify $`K_{\mathbb R}`$ with $`\mathbb R^{r}\times\mathbb C^{s}\cong\mathbb R^{n}`$ by keeping the real coordinates and one coordinate $`z_\sigma=x_\sigma+iy_\sigma\mapsto(x_\sigma,y_\sigma)`$ from each complex pair. The canonical measure on $`K_{\mathbb R}`$ is $`2^{s}`$ times Lebesgue measure on $`\mathbb R^n`$.

If $`\mathfrak a\neq0`$ is an ideal of the ring of integers $`\mathcal O_K`$, then $`j(\mathfrak a)`$ is a complete lattice in $`K_{\mathbb R}`$ whose fundamental mesh has canonical volume

```math
\mathrm{vol}\bigl(j(\mathfrak a)\bigr)=\sqrt{|d_K|}\,(\mathcal O_K:\mathfrak a).
```

Equivalently, its covolume for Lebesgue measure on $`\mathbb R^{r}\times\mathbb C^{s}`$ is $`2^{-s}\sqrt{|d_K|}\,(\mathcal O_K:\mathfrak a)`$.
