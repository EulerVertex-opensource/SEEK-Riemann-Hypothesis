---
type: lemma
title: "The Cayley-chart measure is a left Haar measure on the unitary group of a Hermitian involution"
status: draft
source:
  kind: note
depends_on: [grh_measure_preserving_haar_u]
uses_definitions: [grh_haar_u, grh_cayley_chart, grh_cayley_denom, grh_cayley_density, grh_skew_of_real]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  module: "Lib.DiscreteSeries.Haar.CompactDualMeasure"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Haar/CompactDualMeasure.lean"
  lines: "181-189"
---

## Statement

Let $`n`$ be a finite index set and let $`J\in M_n(\mathbb C)`$ satisfy $`J^*=J`$ and $`J^2=I`$. Put $`U(J)=\{g\in\mathrm{GL}_n(\mathbb C):g^*Jg=J\}`$. Give $`U(J)`$ the topology induced by the inclusion $`g\mapsto g`$ into $`M_n(\mathbb C)`$, and equip it with the [Cayley-chart measure](../definitions/grh_haar_u.md) $`\mu_J`$, a measure on the Borel sets of $`U(J)`$. Then $`\mu_J`$ is a left Haar measure on $`U(J)`$. That is:

1. $`\mu_J(C)<\infty`$ for every compact $`C\subseteq U(J)`$;
2. $`\mu_J(V)>0`$ for every nonempty open $`V\subseteq U(J)`$;
3. $`\mu_J(xA)=\mu_J(A)`$ for every $`x\in U(J)`$ and every Borel set $`A\subseteq U(J)`$.

## Proof

Write $`d=|n|`$, $`\lambda`$ for Lebesgue measure on $`M_n(\mathbb R)`$, $`\|\cdot\|`$ for the Euclidean norm on $`M_n(\mathbb R)`$, and $`B(y)=B_J(y)=I-\tfrac12J^{-1}\mathrm{sk}(y)`$ for the [Cayley denominator](../definitions/grh_cayley_denom.md). Let $`\Omega=\{y:\det B(y)\ne0\}`$, let $`w=w_J`$ be the density in the [definition](../definitions/grh_haar_u.md) of $`\mu_J`$, and let $`C=C_J\colon\Omega\to U(J)`$ be the [Cayley chart](../definitions/grh_cayley_chart.md), $`C(y)=2B(y)^{-1}-I`$. To avoid a clash with the chart, the compact set of property 1 is written $`Q`$.

**Claim 1 (the density).** $`J^{-1}=J`$ and $`|\det J|=1`$. The set $`\Omega`$ is open and contains $`0`$, $`C(0)=I`$, and on $`\Omega`$ we have $`w(y)=|\det B(y)|^{-2d}/\mathrm{vol}U(d)`$, a continuous, strictly positive function.

*Proof.* From $`J^2=I`$ we get $`J^{-1}=J`$ and $`(\det J)^2=\det(J^2)=1`$, so $`|\det J|=1`$. The map $`\mathrm{sk}`$ of the [skew-Hermitian matrix](../definitions/grh_skew_of_real.md) of $`y`$ is real-linear, so $`y\mapsto B(y)=I-\tfrac12J\mathrm{sk}(y)`$ is affine and $`y\mapsto\det B(y)`$ is continuous; hence $`\Omega`$ is open. Also $`B(0)=I`$, so $`0\in\Omega`$ and $`C(0)=2I-I=I`$. For $`y\in\Omega`$ the number $`(|\det J|\,|\det B(y)|^2)^d=|\det B(y)|^{2d}`$ is strictly positive, so the [Cayley density](../definitions/grh_cayley_density.md) is its ordinary reciprocal $`|\det B(y)|^{-2d}>0`$. The constant $`\mathrm{vol}U(d)=\prod_{k=0}^{d-1}2\pi^{k+1}/k!`$ is a finite product of positive reals, so $`0<\mathrm{vol}U(d)<\infty`$. Hence $`w(y)=|\det B(y)|^{-2d}/\mathrm{vol}U(d)`$ on $`\Omega`$, which is continuous and strictly positive there. $`\square`$

**Claim 2 (the chart and the integral formula).** $`C`$ is continuous on $`\Omega`$, and for every Borel set $`A\subseteq U(J)`$

```math
\mu_J(A)=\int_{E_A}w\,d\lambda,\qquad E_A=\{y\in\Omega:C(y)\in A\}. \qquad\text{(1)}
```

*Proof.* For $`y\in\Omega`$ the matrix $`B(y)`$ is invertible and $`B(y)^{-1}=\mathrm{adj}B(y)/\det B(y)`$; the entries of the adjugate are polynomials in the entries of $`B(y)`$ and the denominator does not vanish on $`\Omega`$. So $`y\mapsto C(y)=2B(y)^{-1}-I`$ is continuous from $`\Omega`$ to $`M_n(\mathbb C)`$. It takes values in $`U(J)`$ by the definition of the chart, so it is continuous, hence Borel measurable, as a map into $`U(J)`$ with the subspace topology. Since $`\Omega`$ is open, a Borel subset $`E`$ of $`\Omega`$ is a Borel subset of $`M_n(\mathbb R)`$, and the pullback of $`w\,d\lambda`$ along the inclusion $`\Omega\hookrightarrow M_n(\mathbb R)`$ assigns to it $`\int_Ew\,d\lambda`$. The push-forward along the measurable map $`C`$ assigns to a Borel set $`A\subseteq U(J)`$ the value of that measure on $`C^{-1}(A)=E_A`$, which is (1). $`\square`$

**Claim 3 (a continuous left inverse of the chart).** Let $`U^0=\{g\in U(J):\det(g+I)\ne0\}`$. There is a continuous map $`\Psi\colon U^0\to M_n(\mathbb R)`$ such that $`C(\Omega)\subseteq U^0`$ and $`\Psi(C(y))=y`$ for every $`y\in\Omega`$. Moreover $`U^0`$ is open in $`U(J)`$, $`I\in U^0`$ and $`\Psi(I)=0`$.

*Proof.* Define the real-linear map $`L\colon M_n(\mathbb C)\to M_n(\mathbb R)`$ by $`L(Z)_{aa}=\mathrm{Im}Z_{aa}`$ and $`L(Z)_{ab}=(\mathrm{Re}Z_{ab}+\mathrm{Im}Z_{ab})/\sqrt2`$ for $`a\ne b`$. It is continuous, being linear between finite-dimensional spaces. It is a left inverse of $`\mathrm{sk}`$: on the diagonal, $`\mathrm{Im}(\mathrm iy_{aa})=y_{aa}`$; off the diagonal,

```math
\mathrm{sk}(y)_{ab}=\frac{(1+\mathrm i)y_{ab}-(1-\mathrm i)y_{ba}}{\sqrt2}=\frac{(y_{ab}-y_{ba})+\mathrm i\,(y_{ab}+y_{ba})}{\sqrt2},
```

so $`\mathrm{Re}+\mathrm{Im}`$ of this entry is $`\sqrt2\,y_{ab}`$, and $`L(\mathrm{sk}(y))_{ab}=y_{ab}`$. The set $`U^0`$ is open in $`U(J)`$ because $`g\mapsto\det(g+I)`$ is continuous. Put

```math
\Psi(g)=L\bigl(2J\,(I-2(g+I)^{-1})\bigr)\qquad(g\in U^0);
```

it is continuous on $`U^0`$ by the adjugate formula for $`(g+I)^{-1}`$, as in Claim 2. We have $`\det(2I)=2^d\ne0`$, so $`I\in U^0`$, and $`\Psi(I)=L\bigl(2J(I-2\cdot\tfrac12I)\bigr)=L(0)=0`$. Now let $`y\in\Omega`$ and $`B=B(y)`$. Then $`C(y)+I=2B^{-1}`$ is invertible, so $`C(y)\in U^0`$, and $`(C(y)+I)^{-1}=\tfrac12B`$. Hence $`I-2(C(y)+I)^{-1}=I-B=\tfrac12J^{-1}\mathrm{sk}(y)=\tfrac12J\mathrm{sk}(y)`$ by Claim 1, so $`2J(I-2(C(y)+I)^{-1})=J^2\mathrm{sk}(y)=\mathrm{sk}(y)`$ and $`\Psi(C(y))=L(\mathrm{sk}(y))=y`$. $`\square`$

**Claim 4 (translations).** For $`x\in U(J)`$ the left translation $`\ell_x(g)=xg`$ is a homeomorphism of $`U(J)`$ onto itself with inverse $`\ell_{x^{-1}}`$. In particular $`xV`$ is open, hence Borel, for every open $`V\subseteq U(J)`$.

*Proof.* For $`g\in U(J)`$ the product $`xg`$ is invertible and $`(xg)^*J(xg)=g^*(x^*Jx)g=g^*Jg=J`$, so $`xg\in U(J)`$; also $`x^{-1}\in U(J)`$, since $`U(J)`$ is a group. The map $`\ell_x`$ is the restriction of the linear map $`Z\mapsto xZ`$ of $`M_n(\mathbb C)`$, hence continuous, and $`\ell_{x^{-1}}`$ is its continuous inverse. $`\square`$

**Step 1 (property 3, left invariance).** Let $`x\in U(J)`$ and let $`A\subseteq U(J)`$ be Borel. Apply [Haar measure preservation under two-sided matrix multiplication](grh_measure_preserving_haar_u.md) with $`J'=J`$, $`a=x^{-1}\in\mathrm{GL}_n(\mathbb C)`$, $`b=I`$, $`\varepsilon=1`$ and $`\phi=\ell_{x^{-1}}`$. By Claim 4, $`\phi`$ is a bijection of $`U(J)`$ with $`\phi(g)=agb`$, and $`b^*(\varepsilon J)b=J=J'`$. So $`\phi`$ is measurable and $`\phi_*\mu_J=\mu_J`$, that is, $`\mu_J(\phi^{-1}(A))=\mu_J(A)`$. Since $`\phi^{-1}(A)=\{g:x^{-1}g\in A\}=xA`$, this gives $`\mu_J(xA)=\mu_J(A)`$.

**Step 2 (property 1, finiteness on compact sets).** By Claim 1 the set $`\Omega`$ is open and contains $`0`$, so there is $`r>0`$ with closed ball $`\bar B(0,r)=\{y:\|y\|\le r\}\subseteq\Omega`$. Put

```math
W=\{g\in U^0:\|\Psi(g)\|< r\}.
```

By Claim 3, $`W`$ is open in $`U^0`$, hence in $`U(J)`$, and $`I\in W`$. If $`y\in E_W`$, then $`y\in\Omega`$ and $`C(y)\in W`$, so $`\|y\|=\|\Psi(C(y))\|< r`$ by Claim 3. Thus $`E_W\subseteq\bar B(0,r)`$. The function $`w`$ is continuous on the compact set $`\bar B(0,r)\subseteq\Omega`$ (Claim 1), so it is bounded there by some $`M<\infty`$, and (1) gives

```math
\mu_J(W)\le\int_{\bar B(0,r)}w\,d\lambda\le M\,\lambda(\bar B(0,r))<\infty.
```

Now let $`Q\subseteq U(J)`$ be compact. For each $`c\in Q`$ the set $`cW`$ is open (Claim 4) and contains $`c=cI`$. By compactness, $`Q\subseteq c_1W\cup\dots\cup c_kW`$ for some $`c_1,\dots,c_k\in Q`$. By Step 1, $`\mu_J(Q)\le\sum_{i=1}^k\mu_J(c_iW)=k\,\mu_J(W)<\infty`$.

**Step 3 (property 2, positivity on nonempty open sets).** Let $`V\subseteq U(J)`$ be open and nonempty, and pick $`g\in V`$. The set $`V'=g^{-1}V`$ is open (Claim 4) and contains $`I`$. By Claims 1 and 2, $`C`$ is continuous on the open set $`\Omega\ni0`$ with $`C(0)=I`$, so there is $`s>0`$ with $`B(0,s)=\{y:\|y\|< s\}\subseteq\Omega`$ and $`C(B(0,s))\subseteq V'`$. Then $`B(0,s)\subseteq E_{V'}`$, and by (1)

```math
\mu_J(V')\ge\int_{B(0,s)}w\,d\lambda>0,
```

because $`w`$ is strictly positive on $`B(0,s)`$ (Claim 1) and $`\lambda(B(0,s))>0`$; the integral of a strictly positive measurable function over a set of positive measure is positive. By Step 1 with $`x=g`$ and $`A=V'`$, $`\mu_J(V)=\mu_J(gV')=\mu_J(V')>0`$.

Steps 1 to 3 are the three properties of the statement. When $`n`$ is empty, $`M_n(\mathbb R)`$ is a point, $`\lambda`$ is the unit point mass, every ball around $`0`$ is $`\{0\}=\Omega`$ and has measure $`1`$, and the argument applies verbatim. $`\blacksquare`$

## Formalization

```lean
instance : (@volume (U J) _).IsHaarMeasure := by
```
