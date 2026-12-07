---
type: theorem
title: "Amitsur's formula for the determinant of a sum of matrices"
status: draft
source:
  kind: paper
  paper_id: amitsur_characteristic_polynomial_sum
  location: "Product formula: (4.6) and (4.8) with Theorems A and B, §4, pp. 179–182 (PDF pp. 4–7); (4.8) on p. 182 (PDF p. 7). The block-matrix consequence is not in the paper."
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`A`$ be a commutative ring, let $`d,k\ge1`$, let $`a_1,\dots,a_k\in M_d(A)`$, and let $`t_1,\dots,t_k`$ be commuting indeterminates. Totally order the alphabet $`\{1,\dots,k\}`$ and let $`\mathcal L`$ be the set of Lyndon words over it. For a word $`w=i_1i_2\cdots i_m`$ put $`a_w=a_{i_1}a_{i_2}\cdots a_{i_m}`$ and $`t^w=t_{i_1}t_{i_2}\cdots t_{i_m}`$. Then in $`A[[t_1,\dots,t_k]]`$

```math
\det\Bigl(I-\sum_{i=1}^k t_ia_i\Bigr)=\prod_{w\in\mathcal L}\det\bigl(I-t^w a_w\bigr),
```

where the product converges in the $`(t_1,\dots,t_k)`$-adic topology. Thus the coefficients of the characteristic polynomial of $`a_1+\cdots+a_k`$ are integral polynomial expressions in the coefficients of the characteristic polynomials of the products $`a_w`$, $`w\in\mathcal L`$.

Consequently, let $`R`$ be a commutative ring, $`L`$ a commutative $`R`$-algebra with $`C`$ the image of $`R\to L`$, $`\Lambda`$ an $`R`$-algebra, $`\sigma`$ a finite index set, and $`\rho\colon\Lambda\to M_\sigma(L)`$ an $`R`$-algebra homomorphism such that every coefficient of the characteristic polynomial of $`\rho(x)`$ lies in $`C`$ for every $`x\in\Lambda`$. Then for every finite index set $`N`$ and every $`P\in M_N(\Lambda)`$, every coefficient of the characteristic polynomial of the block matrix $`\bigl(\rho(P_{ij})\bigr)_{i,j\in N}\in M_{N\times\sigma}(L)`$ lies in $`C`$.
