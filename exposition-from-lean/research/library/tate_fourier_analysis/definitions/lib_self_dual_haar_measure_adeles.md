---
type: definition
title: "Self-dual Haar measure on the adele ring"
status: draft
source:
  kind: paper
  paper_id: tate_fourier_analysis
  location: "§2.2, choice of dξ and Theorem 2.2.2, p. 310 (scan p. 164); §3.3, product measure and Corollary 3.3.1, pp. 325-327 (scan pp. 171-172); §4.1, Theorem 4.1.2, p. 328 (scan p. 173); |d| = ∏(N_p 𝔡_p), p. 331 (scan p. 174)"
depends_on: [lib_standard_additive_character_adeles]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field with $`r_1`$ real and $`r_2`$ complex places and discriminant $`d_K`$, let $`\mathbb A_K`$ be its adele ring, and let $`\psi=\prod_v\psi_v`$ be the standard additive character of $`\mathbb A_K`$. For each place $`v`$, the self-dual Haar measure $`dx_v`$ on $`K_v`$ is the Haar measure for which the Fourier transform $`\widehat f(y)=\int_{K_v}f(x)\psi_v(xy)\,dx_v`$ satisfies $`\widehat{\widehat f}(x)=f(-x)`$. Explicitly:

1. at a real place, $`dx_v`$ is Lebesgue measure $`dx`$ on $`\mathbb R`$;
2. at a complex place, $`dx_v=2\,dx\,dy`$ for $`z=x+iy`$, twice Lebesgue measure on $`\mathbb C`$;
3. at a finite place $`\mathfrak p`$, $`dx_{\mathfrak p}`$ is the Haar measure on $`K_{\mathfrak p}`$ with

   $`\displaystyle \mathrm{vol}(\mathcal O_{\mathfrak p})=\mathfrak N(\mathfrak D_{\mathfrak p})^{-1/2},`$

   where $`\mathfrak D_{\mathfrak p}`$ is the local different of $`K_{\mathfrak p}/\mathbb Q_p`$ and $`\mathfrak N`$ is the absolute ideal norm. The volume equals $`1`$ for almost all $`\mathfrak p`$.

The self-dual Haar measure on $`\mathbb A_K`$ is the restricted product measure $`dx=\prod_v dx_v`$. It is self-dual for $`\psi`$ in the same sense. Write $`\mathfrak D_{K/\mathbb Q}`$ for the global different of $`K/\mathbb Q`$. Since $`\prod_{\mathfrak p}\mathfrak N(\mathfrak D_{\mathfrak p})=\mathfrak N(\mathfrak D_{K/\mathbb Q})=|d_K|`$, its finite part gives $`\widehat{\mathcal O}_K=\prod_{\mathfrak p}\mathcal O_{\mathfrak p}`$ the volume $`|d_K|^{-1/2}`$. Equivalently, if one uses Lebesgue measure $`dx\,dy`$ at each complex place instead of $`2\,dx\,dy`$, the same measure on $`\mathbb A_K`$ is obtained by giving $`\widehat{\mathcal O}_K`$ the finite-adelic volume

```math
\frac{2^{r_2}}{\sqrt{|d_K|}}.
```
