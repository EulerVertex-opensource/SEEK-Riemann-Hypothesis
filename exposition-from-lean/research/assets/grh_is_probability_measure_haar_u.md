---
type: lemma
title: "The Cayley-chart measure on the compact unitary group has total mass one"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_haar_u, grh_cayley_density, grh_cayley_denom, grh_cayley_chart, grh_skew_of_real, grh_skew_column_equiv, grh_sphere_density]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "isProbabilityMeasure_haarU"
  module: "Lib.DiscreteSeries.Haar.HaarMass"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Haar/HaarMass.lean"
  lines: "18-24"
---

## Statement

Let $`n`$ be a finite index set and let $`U(1_n)=\{g\in\mathrm{GL}_n(\mathbb C):g^*g=1\}`$ be the unitary group of the identity form. Then the [Cayley-chart measure](../definitions/grh_haar_u.md) $`\mu_{1_n}`$ on $`U(1_n)`$ is a probability measure: $`\mu_{1_n}(U(1_n))=1`$.

## Proof

Throughout, for a finite index set $`T`$ let $`M_T(\mathbb R)`$ be the real $`T\times T`$ matrices, with $`\lambda_T`$ the product Lebesgue measure on the entries. For $`y\in M_T(\mathbb R)`$ let $`\mathrm{sk}(y)`$ be the [skew-Hermitian matrix](../definitions/grh_skew_of_real.md) of $`y`$, and let $`B_T(y)=I_T-\tfrac12\mathrm{sk}(y)`$ be the [Cayley denominator](../definitions/grh_cayley_denom.md) for $`J=I_T`$. Write $`D_T(y)=\bigl((|\det I_T|\,|\det B_T(y)|^2)^{|T|}\bigr)^{-1}=|\det B_T(y)|^{-2|T|}`$ for the [Cayley density](../definitions/grh_cayley_density.md) with $`J=I_T`$, and $`x^+=\max(x,0)\in[0,\infty]`$ for real $`x`$. Recall from the definition of the [Cayley-chart measure](../definitions/grh_haar_u.md) that $`\mathrm{vol}U(d)=\prod_{i=0}^{d-1}2\pi^{i+1}/i!`$. In terms of the [sphere density](../definitions/grh_sphere_density.md), $`2\pi^{i+1}/i!=\mathsf s_{i+1}(1)`$.

**Step 1 (the identity form).** Take $`J=I_n`$. Then $`J^*=J`$, $`J^2=I`$, $`J^{-1}=I`$ and $`|\det J|=1`$, so $`B_{I_n}(y)=B_n(y)`$ and the weight of the definition is $`w_{I_n}(y)=(D_n(y)/\mathrm{vol}U(|n|))^+`$. We claim that $`\det B_n(y)\ne0`$ for every $`y\in M_n(\mathbb R)`$. First, $`\mathrm{sk}(y)`$ is skew-Hermitian. Its diagonal entries $`\mathrm iy_{aa}`$ are purely imaginary, and for $`a\ne b`$,

```math
\overline{\mathrm{sk}(y)_{ba}}=\frac{(1-\mathrm i)y_{ba}-(1+\mathrm i)y_{ab}}{\sqrt2}=-\mathrm{sk}(y)_{ab}.
```

So for $`v\in\mathbb C^n`$ the number $`v^*\mathrm{sk}(y)v`$ is purely imaginary, and $`\mathrm{Re}\bigl(v^*B_n(y)v\bigr)=|v|^2`$. If $`B_n(y)v=0`$, then $`|v|^2=0`$, so $`v=0`$. Hence $`B_n(y)`$ is invertible. Consequently $`\Omega_{I_n}=M_n(\mathbb R)`$, the inclusion $`\iota_{I_n}`$ is the identity of $`M_n(\mathbb R)`$, and $`D_n(y)\in(0,\infty)`$ for every $`y`$.

**Step 2 (the total mass as an integral).** On $`\Omega_{I_n}=M_n(\mathbb R)`$ the entries of $`B_n(y)^{-1}`$ are, by Cramer's rule, polynomials in the entries of $`y`$ divided by the nowhere-vanishing polynomial $`\det B_n(y)`$. So the [Cayley chart](../definitions/grh_cayley_chart.md) $`C_{I_n}(y)=2B_n(y)^{-1}-I`$ has continuous matrix entries. It takes values in $`U(I_n)`$, where $`g^{-1}=g^*`$, so the inverse is continuous as well. Hence $`C_{I_n}`$ is continuous and in particular Borel measurable. Put $`\nu=w_{I_n}\,d\lambda_n`$. By the definition of the pushforward, and since $`\iota_{I_n}`$ is the identity,

```math
\mu_{I_n}\bigl(U(I_n)\bigr)=\nu\bigl(C_{I_n}^{-1}(U(I_n))\bigr)=\nu\bigl(M_n(\mathbb R)\bigr)=\int_{M_n(\mathbb R)}\left(\frac{D_n(y)}{\mathrm{vol}U(|n|)}\right)^{+}d\lambda_n(y)=:\mathcal I(n).
```

It therefore suffices to prove:

*Claim.* $`\mathcal I(n)=1`$ for every finite index set $`n`$.

We prove the claim by induction on $`d=|n|`$, for all index sets $`n`$ of cardinality $`d`$ at once. The integrand of $`\mathcal I(n)`$ is a continuous function on $`M_n(\mathbb R)`$ by Step 1, hence Borel.

**Step 3 (base case $`d=0`$).** If $`n=\emptyset`$, then $`M_n(\mathbb R)`$ has exactly one element, the empty matrix. The measure $`\lambda_n`$, a product over an empty index family, is the unit point mass. The exponent $`|n|`$ is zero, so the density $`D_n`$ is identically $`1`$. The volume $`\mathrm{vol}U(0)=1`$ is given by the empty product. Hence $`\mathcal I(n)=1^+\cdot\lambda_n(M_n(\mathbb R))=1`$.

**Step 4 (inductive step $`d\to d+1`$).** Let $`|n|=d+1`$ and assume the claim for all index sets of cardinality $`d`$. Choose $`k_0\in n`$, which is possible since $`n\ne\emptyset`$, and put $`S=\{a\in n:a\ne k_0\}`$, so $`|S|=d`$. Splitting off the last factor of the product,

```math
\mathrm{vol}U(d+1)=\prod_{i=0}^{d}\mathsf s_{i+1}(1)=\mathsf s_{d+1}(1)\cdot\mathrm{vol}U(d),\qquad \mathrm{vol}U(d)>0,
```

the latter because every factor $`2\pi^{i+1}/i!`$ is positive. Hence, with $`F(y)=\bigl(D_n(y)/(\mathsf s_{|n|}(1)\mathrm{vol}U(d))\bigr)^+`$,

```math
\mathcal I(n)=\int_{M_n(\mathbb R)}F\,d\lambda_n .
```

Let $`\sigma_{k_0}\colon(\mathbb R\times\mathbb C^S)\times M_S(\mathbb R)\to M_n(\mathbb R)`$ be the [skew-column equivalence](../definitions/grh_skew_column_equiv.md). It is a linear homeomorphism carrying the product measure $`\beta\otimes\lambda_S`$ to $`\lambda_n`$. Here $`\beta`$ is Lebesgue measure on $`\mathbb R`$ times planar Lebesgue measure on each coordinate of $`\mathbb C^S`$. Since $`F`$ is a nonnegative Borel function, the change-of-variables formula for a measure-preserving map gives

```math
\int_{M_n(\mathbb R)}F\,d\lambda_n=\int_{(\mathbb R\times\mathbb C^S)\times M_S(\mathbb R)}F\circ\sigma_{k_0}\,d(\beta\otimes\lambda_S).
```

The function $`F\circ\sigma_{k_0}`$ is nonnegative and Borel, and $`\beta`$, $`\lambda_S`$ are $`\sigma`$-finite. So Tonelli's theorem allows integrating first over $`\theta`$:

```math
\int F\circ\sigma_{k_0}\,d(\beta\otimes\lambda_S)=\int_{M_S(\mathbb R)}\left(\int_{\mathbb R\times\mathbb C^S}\left(\frac{D_n(\sigma_{k_0}(\theta,\eta))}{\mathsf s_{|n|}(1)\mathrm{vol}U(d)}\right)^{+}d\beta(\theta)\right)d\lambda_S(\eta).
```

*Claim 4.1 (sphere-fibre integral).* For every $`\eta\in M_S(\mathbb R)`$ and every real $`a>0`$,

```math
\int_{\mathbb R\times\mathbb C^S}\left(\frac{D_n(\sigma_{k_0}(\theta,\eta))}{\mathsf s_{|n|}(1)\,a}\right)^{+}d\beta(\theta)=\left(\frac{D_S(\eta)}{a}\right)^{+}.
```

*Proof of Claim 4.1.* Fix $`\eta`$ and write $`\theta=(t,z)`$ with $`t\in\mathbb R`$, $`z\in\mathbb C^S`$; put $`Y=\sigma_{k_0}(\theta,\eta)`$ and $`B=B_S(\eta)`$. Recall $`|S|=d`$ and $`|n|=d+1`$.

(a) *The Cayley denominator of $`Y`$.* By the definition of the [skew-column equivalence](../definitions/grh_skew_column_equiv.md), $`Y_{k_0k_0}=t`$, the block of $`Y`$ on $`S\times S`$ is $`\eta`$, and the column $`k_0`$ of $`\mathrm{sk}(Y)`$ with its diagonal entry omitted is $`z`$. Indeed, writing $`z_b=x+\mathrm iy`$ one has $`Y_{bk_0}=(x+y)/\sqrt2`$, $`Y_{k_0b}=(y-x)/\sqrt2`$, and $`\bigl((1+\mathrm i)(x+y)-(1-\mathrm i)(y-x)\bigr)/2=x+\mathrm iy`$. Since the off-diagonal entries of $`\mathrm{sk}`$ at $`(b,c)`$, $`b\ne c`$, depend only on $`Y_{bc},Y_{cb}`$, the $`S\times S`$ block of $`\mathrm{sk}(Y)`$ is $`\mathrm{sk}(\eta)`$. By the identity $`\overline{\mathrm{sk}(Y)_{ba}}=-\mathrm{sk}(Y)_{ab}`$ of Step 1, $`\mathrm{sk}(Y)_{k_0b}=-\overline{z_b}`$. Also $`\mathrm{sk}(Y)_{k_0k_0}=\mathrm it`$. Hence $`B_n(Y)=I_n-\tfrac12\mathrm{sk}(Y)`$ has entries

```math
B_n(Y)_{k_0k_0}=1-\tfrac{\mathrm i}{2}t,\qquad B_n(Y)_{bk_0}=-\tfrac12 z_b,\qquad B_n(Y)_{k_0b}=\tfrac12\overline{z_b}\quad(b\in S),
```

and its $`S\times S`$ block is $`B`$. By Step 1 (whose argument applies verbatim to any finite index set, here $`S`$), $`\det B\ne0`$.

(b) *Its determinant.* Put $`v=\tfrac12B^{-1}z\in\mathbb C^S`$, so $`z=2Bv`$. Add to column $`k_0`$ of $`B_n(Y)`$ the combination $`\sum_{c\in S}v_c\cdot(\text{column }c)`$; this does not change the determinant. The new entry in row $`b\in S`$ is $`-\tfrac12z_b+(Bv)_b=0`$, and the new entry in row $`k_0`$ is $`1-\tfrac{\mathrm i}{2}t+\tfrac12\sum_c\overline{z_c}v_c=1-\tfrac{\mathrm i}2t+\tfrac12z^*v`$. Expanding along column $`k_0`$, whose only nonzero entry is now the diagonal one,

```math
\det B_n(Y)=\det B\cdot\Bigl(1-\tfrac{\mathrm i}{2}t+\tfrac12 z^*v\Bigr).
```

Now $`\tfrac12z^*v=(Bv)^*v=v^*B^*v`$, and $`B+B^*=2I_S-\tfrac12(\mathrm{sk}(\eta)+\mathrm{sk}(\eta)^*)=2I_S`$ because $`\mathrm{sk}(\eta)`$ is skew-Hermitian (Step 1). Hence $`\mathrm{Re}(v^*B^*v)=\tfrac12v^*(B+B^*)v=|v|^2`$. Writing $`m(z)=\mathrm{Im}(v^*B^*v)\in\mathbb R`$, which does not depend on $`t`$,

```math
|\det B_n(Y)|^2=|\det B|^2\Bigl((1+|v|^2)^2+\bigl(\tfrac t2-m(z)\bigr)^2\Bigr),
```

so $`D_n(Y)=|\det B|^{-2(d+1)}\bigl((1+|v|^2)^2+(t/2-m(z))^2\bigr)^{-(d+1)}\in(0,\infty)`$.

(c) *A Gamma integral.* For $`p\ge1`$, Lebesgue measure on $`\mathbb R^p`$, $`\kappa>0`$ and $`s>p/2`$,

```math
\int_{\mathbb R^p}(\kappa+|x|^2)^{-s}\,dx=\pi^{p/2}\,\kappa^{p/2-s}\,\frac{\Gamma(s-p/2)}{\Gamma(s)},
```

and the same holds for $`p=0`$ (a point). Proof: for every $`x`$, since $`\kappa+|x|^2>0`$, $`(\kappa+|x|^2)^{-s}=\Gamma(s)^{-1}\int_0^\infty r^{s-1}e^{-r(\kappa+|x|^2)}\,dr`$. By Tonelli and the Gaussian integral $`\int_{\mathbb R^p}e^{-r|x|^2}dx=(\pi/r)^{p/2}`$, the left side equals $`\Gamma(s)^{-1}\pi^{p/2}\int_0^\infty r^{s-p/2-1}e^{-r\kappa}\,dr=\Gamma(s)^{-1}\pi^{p/2}\kappa^{p/2-s}\Gamma(s-p/2)`$.

(d) *Integration in $`t`$.* By Tonelli on $`\beta`$ (a product of Lebesgue measures; the integrand is continuous and positive), integrate first in $`t`$ for fixed $`z`$. Put $`\kappa=1+|v|^2\ge1`$ and substitute $`u=t/2-m(z)`$, $`dt=2\,du`$. By (c) with $`p=1`$, $`\kappa^2`$ in place of $`\kappa`$ and $`s=d+1`$,

```math
\int_{\mathbb R}\Bigl(\kappa^2+\bigl(\tfrac t2-m(z)\bigr)^2\Bigr)^{-(d+1)}dt=2\sqrt\pi\,\frac{\Gamma(d+\frac12)}{d!}\,\bigl(1+|\tfrac12B^{-1}z|^2\bigr)^{-(2d+1)}.
```

(e) *Integration in $`z`$.* The map $`w\mapsto 2Bw`$ is a complex-linear bijection of $`\mathbb C^S`$; as a real-linear map of $`\mathbb C^S\cong\mathbb R^{2d}`$ its determinant is $`|\det(2B)|^2=4^d|\det B|^2`$. The linear change of variables formula for Lebesgue measure therefore gives, with (c) for $`p=2d`$, $`\kappa=1`$, $`s=2d+1`$,

```math
\int_{\mathbb C^S}\bigl(1+|\tfrac12B^{-1}z|^2\bigr)^{-(2d+1)}dz=4^d|\det B|^2\int_{\mathbb C^S}(1+|w|^2)^{-(2d+1)}dw=4^d|\det B|^2\,\pi^d\,\frac{d!}{(2d)!}.
```

(f) *Assembling.* By (b), (d), (e),

```math
\int_{\mathbb R\times\mathbb C^S}D_n(\sigma_{k_0}(\theta,\eta))\,d\beta(\theta)=|\det B|^{-2(d+1)}\cdot2\sqrt\pi\,\frac{\Gamma(d+\frac12)}{d!}\cdot4^d|\det B|^2\,\pi^d\frac{d!}{(2d)!}.
```

Legendre's duplication formula gives $`\Gamma(d+\tfrac12)=\sqrt\pi\,(2d)!/(4^d\,d!)`$ (e.g. Whittaker and Watson, *A Course of Modern Analysis*, §12.15), so the right side equals $`|\det B|^{-2d}\cdot2\pi^{d+1}/d!`$. Here $`2\pi^{d+1}/d!=\mathsf s_{d+1}(1)=\mathsf s_{|n|}(1)`$ by the definition of the [sphere density](../definitions/grh_sphere_density.md), and $`|\det B|^{-2d}=D_S(\eta)`$ since $`|S|=d`$. As $`D_n(\sigma_{k_0}(\theta,\eta))>0`$ and $`\mathsf s_{|n|}(1)\,a>0`$, the positive part in the claim is the identity, and pulling out the constant factor $`(\mathsf s_{|n|}(1)a)^{-1}`$ from the integral gives $`\mathsf s_{|n|}(1)D_S(\eta)/(\mathsf s_{|n|}(1)a)=D_S(\eta)/a=(D_S(\eta)/a)^+`$. This proves Claim 4.1. $`\square`$

Apply Claim 4.1 to each fixed $`\eta\in M_S(\mathbb R)`$ with $`a=\mathrm{vol}U(d)>0`$. It evaluates the inner integral as $`\bigl(D_S(\eta)/\mathrm{vol}U(d)\bigr)^+`$. Since $`d=|S|`$, this is the integrand of $`\mathcal I(S)`$, and therefore

```math
\mathcal I(n)=\int_{M_S(\mathbb R)}\left(\frac{D_S(\eta)}{\mathrm{vol}U(|S|)}\right)^{+}d\lambda_S(\eta)=\mathcal I(S)=1
```

by the induction hypothesis applied to the index set $`S`$ of cardinality $`d`$.

**Step 5 (conclusion).** By the claim and Step 2, $`\mu_{I_n}(U(I_n))=\mathcal I(n)=1`$, so $`\mu_{I_n}`$ is a probability measure on $`U(I_n)`$. $`\blacksquare`$

## Formalization

```lean
instance isProbabilityMeasure_haarU : @IsProbabilityMeasure (U (1 : Matrix n n ℂ)) _ volume :=
```
