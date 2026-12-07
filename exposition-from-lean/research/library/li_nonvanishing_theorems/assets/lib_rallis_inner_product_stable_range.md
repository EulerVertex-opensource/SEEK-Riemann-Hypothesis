---
type: theorem
title: "Rallis inner product formula and injectivity of the theta lift in the stable range"
status: draft
source:
  kind: paper
  paper_id: li_nonvanishing_theorems
  location: "Theorem 2.1, formula (26), §2, p. 184 (PDF p. 9); setting §1, pp. 177-178 (PDF pp. 2-3), (4) p. 178; epsilon in (21), p. 183; stable range definition and Theorem 5.4, Corollary 5.5, §5, p. 206 (PDF p. 31); Lemmas 5.2-5.3 and (52), p. 205 (PDF p. 30)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`E/F`$ be a quadratic extension of number fields with nontrivial automorphism $`x\mapsto\bar x`$, and let $`\mathbb A=\mathbb A_F`$. Let $`W`$ be a nondegenerate Hermitian space and $`V`$ a nondegenerate skew-Hermitian space over $`E`$ (or the reverse), of dimensions $`n`$ and $`m`$, and let $`G=\mathrm U(W)`$ and $`G'=\mathrm U(V)`$, viewed as reductive groups over $`F`$. Fix a nontrivial character of $`\mathbb A/F`$ and the auxiliary characters of $`\mathbb A_E^\times/E^\times`$ that split the metaplectic cover over $`G`$ and $`G'`$. Let $`\omega`$ be the resulting Weil representation of $`G(\mathbb A)\times G'(\mathbb A)`$ on the Schwartz space $`\mathcal S=\mathcal S(Y(\mathbb A))`$ of a Lagrangian $`Y`$ of the symplectic $`F`$-space $`\mathrm{Res}_{E/F}(W\otimes_E V)`$, with the $`L^2`$ inner product $`\langle\phi_1,\phi_2\rangle=\int_{Y(\mathbb A)}\phi_1\overline{\phi_2}`$. For $`\phi\in\mathcal S`$ the theta kernel
```math
\theta(\phi)(g,h)=\sum_{y\in Y(F)}\bigl(\omega(g,h)\phi\bigr)(y)
```
is a smooth function of moderate growth on $`G(F)\backslash G(\mathbb A)\times G'(F)\backslash G'(\mathbb A)`$. For a cusp form $`f`$ on $`G(F)\backslash G(\mathbb A)`$ put
```math
\theta(\phi,f)(h)=\int_{G(F)\backslash G(\mathbb A)}\theta(\phi)(g,h)\,\overline{f(g)}\,dg .
```
Assume that the pair is in the stable range: $`V`$ contains an isotropic $`E`$-subspace of dimension $`n`$, and $`m>2n`$. Then for all cusp forms $`f_1,f_2`$ on $`G`$ and all $`\phi_1,\phi_2\in\mathcal S`$, the functions $`\theta(\phi_i,f_i)`$ are square integrable on $`G'(F)\backslash G'(\mathbb A)`$, the integral below converges absolutely, and, for suitably normalized Haar measures,
```math
\bigl\langle\theta(\phi_1,f_1),\theta(\phi_2,f_2)\bigr\rangle
=\int_{G(\mathbb A)}\langle\omega(g)\phi_1,\phi_2\rangle\,\overline{\langle\pi(g)f_1,f_2\rangle}\,dg,
```
where the left side is the Petersson inner product on $`G'`$ and $`\langle\pi(g)f_1,f_2\rangle=\int_{G(F)\backslash G(\mathbb A)}f_1(xg)\overline{f_2(x)}\,dx`$. Consequently the theta lift is injective on cusp forms: if $`f`$ is a cusp form on $`G`$ with $`\theta(\phi,f)=0`$ for every $`\phi\in\mathcal S`$, then $`f=0`$.
