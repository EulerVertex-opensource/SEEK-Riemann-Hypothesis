---
type: theorem
title: "Invertibility in the pro-p Iwahori Hecke algebra"
status: draft
source:
  kind: paper
  paper_id: vigneras_pro_p_iwahori
  location: "Theorem 2.2, §2.1, pp. 5-6 (PDF pp. 5-6) (basis, braid and quadratic relations); bijection (4), p. 4 (PDF p. 4) (I(1)\\\\G/I(1) = W(1)); Prop. 4.1, p. 25 and Prop. 4.4, p. 26 (PDF pp. 25-26); Lemma 4.6, p. 29 (PDF p. 29) (quadratic relation for every lift); Prop. 4.13(1), p. 32 (PDF p. 32) (invertibility when the q_s are invertible); Example 4.10(2), p. 32 [numbering of the author's version 4 (2015)]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a nonarchimedean local field with valuation ring $`\mathcal O`$, maximal ideal $`\mathfrak p`$ and residue field of $`q`$ elements, let $`G=\mathrm{GL}_n(F)`$, let $`T`$ be the diagonal torus with $`T^0=T(\mathcal O)`$ and $`T^1=T(1+\mathfrak p)`$, and let $`I(1)`$ be the pro-$`p`$ Iwahori subgroup (the elements of $`\mathrm{GL}_n(\mathcal O)`$ whose reduction modulo $`\mathfrak p`$ is upper unitriangular). Let $`\mathcal H(1)`$ be the pro-$`p`$ Iwahori Hecke ring, the convolution ring of compactly supported $`\mathbb Z`$-valued functions on $`G`$ that are left and right $`I(1)`$-invariant, for the Haar measure giving $`I(1)`$ volume $`1`$. Let $`W(1)=N_G(T)/T^1`$, with length function $`\ell`$ inflated from the extended affine Weyl group $`N_G(T)/T^0`$, and for $`w\in W(1)`$ let $`T_w`$ be the characteristic function of $`I(1)\dot wI(1)`$ for any lift $`\dot w`$ of $`w`$. Then:

1. $`G=\bigsqcup_{w\in W(1)}I(1)\,\dot w\,I(1)`$, and $`(T_w)_{w\in W(1)}`$ is a $`\mathbb Z`$-basis of $`\mathcal H(1)`$.

2. (Braid relations.) $`T_wT_{w'}=T_{ww'}`$ whenever $`\ell(ww')=\ell(w)+\ell(w')`$; in particular $`T_u`$ is invertible with inverse $`T_{u^{-1}}`$ when $`\ell(u)=0`$.

3. (Quadratic relations.) For every lift $`n_s\in W(1)`$ of a simple affine reflection $`s`$,

```math
T_{n_s}^2=q\,T_{n_s^2}+c_{n_s}T_{n_s},
```

where $`n_s^2\in T^0/T^1`$ and $`c_{n_s}`$ is a $`\mathbb Z`$-linear combination of the $`T_t`$ with $`t\in T^0/T^1`$.

Consequently every $`T_w`$, $`w\in W(1)`$, is invertible in $`\mathcal H(1)\otimes_{\mathbb Z}\mathbb Z[1/q]`$, and hence in $`\mathcal H(1)\otimes_{\mathbb Z}\mathbb C`$.
