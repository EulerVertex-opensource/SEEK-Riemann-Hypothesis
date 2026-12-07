---
type: theorem
title: "Componentwise structure of Witt vectors of a perfect ring of characteristic p"
status: draft
source:
  kind: textbook
  paper_id: serre_local_fields
  location: "Ch. II, §6, Th. 6-7, pp. 40-42 (PDF pp. 48-50); 'The Maps V and r', pp. 42-43 (PDF pp. 50-51); Th. 8 and Cor., 'The Map F', pp. 43-44 (PDF pp. 51-52)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime. For a commutative ring $`A`$, the ring $`W(A)`$ of $`p`$-typical Witt vectors has as underlying set the sequences $`x=(x_0,x_1,x_2,\dots)`$ of elements of $`A`$.

1. (Universal polynomials.) For each $`n\ge0`$ there are polynomials $`S_n,D_n,P_n\in\mathbb Z[X_0,\dots,X_n,Y_0,\dots,Y_n]`$, independent of $`A`$, such that for all $`x,y\in W(A)`$ the $`n`$-th components of $`x+y`$, $`x-y`$ and $`xy`$ are $`S_n`$, $`D_n`$, $`P_n`$ evaluated at $`(x_0,\dots,x_n,y_0,\dots,y_n)`$. In particular the $`n`$-th component of a sum, difference or product depends only on the components of index $`\le n`$ of the two factors, and $`(x-y)_0=x_0-y_0`$.
2. (Functoriality.) A ring homomorphism $`f\colon A\to A'`$ induces the ring homomorphism $`W(f)\colon W(A)\to W(A')`$, $`(x_n)_n\mapsto(f(x_n))_n`$; it is injective if $`f`$ is.
3. (Verschiebung.) The map $`V\colon W(A)\to W(A)`$, $`V(x_0,x_1,\dots)=(0,x_0,x_1,\dots)`$, is additive. For every $`m\ge0`$, every $`x\in W(A)`$ and every $`y\in W(A)`$,

   $`\displaystyle (x_0,\dots,x_{m-1},0,0,\dots)+V^m(y)=(x_0,\dots,x_{m-1},y_0,y_1,\dots).`$

4. (Characteristic $`p`$.) If $`A`$ has characteristic $`p`$, the Witt vector Frobenius is $`F(x_0,x_1,\dots)=(x_0^p,x_1^p,\dots)`$; it is a ring endomorphism of $`W(A)`$, it commutes with $`V`$, and $`p\cdot x=VF(x)`$. If moreover $`A`$ is perfect, $`F`$ is an automorphism and, for every $`m\ge0`$,

   $`\displaystyle p^mW(A)=V^mW(A)=\{x\in W(A):x_0=\dots=x_{m-1}=0\}.`$

5. $`W(\mathbb F_p)=\mathbb Z_p`$, and for every ring $`A`$ of characteristic $`p`$ the $`\mathbb Z_p`$-algebra structure of $`W(A)`$ is $`W(\iota)\colon W(\mathbb F_p)\to W(A)`$ for the unique ring homomorphism $`\iota\colon\mathbb F_p\to A`$.
