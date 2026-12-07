---
type: lemma
title: "The measure of the frame-fixing Bessel unipotent subgroup is a unimodular Haar measure with a cutoff"
status: draft
source:
  kind: note
depends_on: [grh_unipotent_of_mem_bessel_u0]
uses_definitions: [grh_shape_j1, grh_fi_level, grh_bessel_haar0, grh_has_cutoff, grh_is_cutoff, grh_unipotent_of, grh_skew_of_real, grh_unipotent_params]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "isUnimodularHaar_besselHaar₀"
  module: "Lib.DiscreteSeries.Bessel.RealMeasures"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/RealMeasures.lean"
  lines: "145-147"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with basis index set $`I`$, and let $`G_1=\{g\in\mathrm{GL}_I(\mathbb C):g^*J_{T_1}g=J_{T_1}\}`$ be the unitary group of the [Gram matrix](../definitions/grh_shape_j1.md) $`J_{T_1}`$, with the subspace topology from the matrix space and its Borel $`\sigma`$-algebra. Let $`\mathsf U^0\le G_1`$ be the subgroup of elements that are block upper unitriangular for the [levels](../definitions/grh_fi_level.md) and fix every frame vector $`e_1,\dots,e_\varrho,z`$, with the subspace topology and its Borel $`\sigma`$-algebra, and let $`\nu_0=du^0_{\mathfrak s}`$ be its [measure](../definitions/grh_bessel_haar0.md). Then:

1. $`\nu_0`$ is a left Haar measure on the topological group $`\mathsf U^0`$: it is invariant under left translations, finite on compact sets and positive on nonempty open sets;
2. $`\nu_0`$ is invariant under right translations and under inversion;
3. $`\nu_0`$ is $`\sigma`$-finite;
4. the action of $`\mathsf U^0`$ on $`G_1`$ by left multiplication [admits a cutoff](../definitions/grh_has_cutoff.md) with respect to $`\nu_0`$.

## Proof

**Notation.** Write $`I_\varrho=\{0,\dots,\varrho-1\}`$. Order the basis in four blocks: $`E=(e_i)_{i\in I_\varrho}`$, $`X_0=(x_k)_{k\in\kappa}`$, $`Z=(z)`$ and $`E^*=(e_i^*)_{i\in I_\varrho}`$. With respect to these blocks,

```math
J_{T_1}=\begin{pmatrix}0&0&0&1\\0&1&0&0\\0&0&-1&0\\1&0&0&0\end{pmatrix}.
```

The [parameter space](../definitions/grh_unipotent_params.md) is $`P=\mathbb C^{I_\varrho\times\kappa}\times\mathbb R^{I_\varrho\times I_\varrho}`$, and $`\lambda=\lambda_1\otimes\lambda_2`$ is its Lebesgue measure. Here $`\lambda_1`$ is the Lebesgue measure of the real vector space $`\mathbb C^{I_\varrho\times\kappa}`$ (the product of planar Lebesgue measures) and $`\lambda_2`$ that of $`\mathbb R^{I_\varrho\times I_\varrho}`$. Write $`\|a\|^2=\sum|a_{ik}|^2`$ and $`\|b\|^2=\sum b_{ij}^2`$, the Euclidean norms on these spaces. Write $`\|m\|_F=(\sum_{i,j}|m_{ij}|^2)^{1/2}`$ for the Frobenius norm of a complex matrix. Let $`u\colon P\to\mathsf U^0`$ be the [unipotent isometry](../definitions/grh_unipotent_of.md) $`u(a,b)`$. It takes values in $`\mathsf U^0`$ by [the parameterized unipotent isometry belongs to the Bessel frame stabilizer](grh_unipotent_of_mem_bessel_u0.md), and by [definition](../definitions/grh_bessel_haar0.md) $`\nu_0=u_*\lambda`$. Write $`\mathrm{Sk}`$ for the real vector space of skew-Hermitian $`I_\varrho\times I_\varrho`$ complex matrices.

**Claim 1 (inverting $`\mathrm{sk}`$).** Define a real-linear map $`\tau`$ from complex $`I_\varrho\times I_\varrho`$ matrices to real ones by

```math
\tau(K)_{ii}=\mathrm{Im}K_{ii},\qquad \tau(K)_{ij}=\frac{\mathrm{Re}K_{ij}+\mathrm{Im}K_{ij}}{\sqrt2}\quad(i\ne j).
```

Then the following hold:

- (a) $`\mathrm{sk}(b)\in\mathrm{Sk}`$ and $`\tau(\mathrm{sk}(b))=b`$ for every real $`b`$;
- (b) $`\mathrm{sk}(\tau(K))=K`$ for every $`K\in\mathrm{Sk}`$;
- (c) $`\|\mathrm{sk}(b)\|_F^2\ge\|b\|^2`$.

So $`\mathrm{sk}\colon\mathbb R^{I_\varrho\times I_\varrho}\to\mathrm{Sk}`$ is a real-linear bijection with continuous inverse $`\tau|_{\mathrm{Sk}}`$.

*Proof.* Recall the [definition](../definitions/grh_skew_of_real.md): $`\mathrm{sk}(b)_{ii}=\mathrm i b_{ii}`$ and $`\mathrm{sk}(b)_{ij}=((1+\mathrm i)b_{ij}-(1-\mathrm i)b_{ji})/\sqrt2`$ for $`i\ne j`$.

(a) The diagonal entry $`\mathrm ib_{ii}`$ is purely imaginary. For $`i\ne j`$,

```math
-\overline{\mathrm{sk}(b)_{ij}}=\frac{-(1-\mathrm i)b_{ij}+(1+\mathrm i)b_{ji}}{\sqrt2}=\mathrm{sk}(b)_{ji},
```

so $`\mathrm{sk}(b)\in\mathrm{Sk}`$. For $`i\ne j`$ we have $`\mathrm{Re}\mathrm{sk}(b)_{ij}=(b_{ij}-b_{ji})/\sqrt2`$ and $`\mathrm{Im}\mathrm{sk}(b)_{ij}=(b_{ij}+b_{ji})/\sqrt2`$. Their sum divided by $`\sqrt2`$ is $`b_{ij}`$, and $`\mathrm{Im}(\mathrm ib_{ii})=b_{ii}`$. So $`\tau(\mathrm{sk}(b))=b`$.

(b) Let $`K\in\mathrm{Sk}`$ and write $`K_{ij}=R_{ij}+\mathrm iS_{ij}`$. Skewness gives $`R_{ii}=0`$, $`R_{ji}=-R_{ij}`$ and $`S_{ji}=S_{ij}`$. On the diagonal, $`\mathrm{sk}(\tau K)_{ii}=\mathrm iS_{ii}=K_{ii}`$. For $`i\ne j`$ we have $`\tau(K)_{ij}=(R_{ij}+S_{ij})/\sqrt2`$ and $`\tau(K)_{ji}=(S_{ij}-R_{ij})/\sqrt2`$. Hence

```math
\mathrm{sk}(\tau K)_{ij}=\frac{(1+\mathrm i)(R_{ij}+S_{ij})-(1-\mathrm i)(S_{ij}-R_{ij})}{2}=\frac{2R_{ij}+2\mathrm iS_{ij}}{2}=K_{ij}.
```

(c) We have $`|\mathrm{sk}(b)_{ii}|^2=b_{ii}^2`$. For $`i\ne j`$, $`|\mathrm{sk}(b)_{ij}|^2=\tfrac12\bigl((b_{ij}-b_{ji})^2+(b_{ij}+b_{ji})^2\bigr)=b_{ij}^2+b_{ji}^2`$. Summing gives $`\|\mathrm{sk}(b)\|_F^2=\sum_ib_{ii}^2+2\sum_{i\ne j}b_{ij}^2\ge\|b\|^2`$. $`\square`$

**Claim 2 (block form).** For $`(a,b)\in P`$ put $`c(a,b)=\mathrm{sk}(b)-\tfrac12aa^{\mathrm H}`$. In the block order $`E,X_0,Z,E^*`$,

```math
u(a,b)=\begin{pmatrix}1&a&0&c(a,b)\\0&1&0&-a^{\mathrm H}\\0&0&1&0\\0&0&0&1\end{pmatrix}.
```

*Proof.* $`X`$, $`W`$ and $`D`$ are the inclusions of the $`E`$, $`X_0`$ and $`E^*`$ coordinates. So $`XaW^{\mathrm H}`$ has the block $`a`$ in position $`(E,X_0)`$ and zeros elsewhere. Likewise $`Wa^{\mathrm H}D^{\mathrm H}`$ has $`a^{\mathrm H}`$ in position $`(X_0,E^*)`$, and $`XcD^{\mathrm H}`$ has $`c`$ in position $`(E,E^*)`$. $`\square`$

**Claim 3 (every element of $`\mathsf U^0`$ is some $`u(a,b)`$).** Let $`g\in\mathsf U^0`$. Then $`g=u(a,b)`$ for a unique $`(a,b)\in P`$, namely $`a=g_{EX_0}`$ and $`b=\tau\bigl(g_{EE^*}+\tfrac12aa^{\mathrm H}\bigr)`$. Here $`g_{EX_0}`$ and $`g_{EE^*}`$ denote the blocks of $`g`$ in the indicated rows and columns.

*Proof.* By definition, $`g_{ij}=\delta_{ij}`$ whenever $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$ or $`j`$ is a frame index, that is, an index of $`E`$ or $`z`$. The levels are $`i`$ on $`e_i`$, $`\varrho`$ on $`X_0`$ and $`z`$, and $`2\varrho-i`$ on $`e_i^*`$. Go through the columns.

- The columns of $`E`$ and $`z`$ are identity columns.
- In a column $`x_k`$ (level $`\varrho`$), every row of level $`\ge\varrho`$ (the rows of $`X_0`$, $`Z`$ and $`E^*`$) agrees with the identity.
- In a column $`e_j^*`$ (level $`2\varrho-j`$), the rows $`e_i^*`$ with $`i\le j`$ agree with the identity.

Hence

```math
g=\begin{pmatrix}1&a&0&c\\0&1&0&m\\0&0&1&\zeta\\0&0&0&L\end{pmatrix}
```

with $`a=g_{EX_0}`$, $`c=g_{EE^*}`$, $`m=g_{X_0E^*}`$, $`\zeta=g_{ZE^*}`$ and $`L=g_{E^*E^*}`$. The rows of $`J_{T_1}g`$ in the blocks $`E,X_0,Z,E^*`$ are $`(0,0,0,L)`$, $`(0,1,0,m)`$, $`(0,0,-1,-\zeta)`$ and $`(1,a,0,c)`$. The block rows of $`g^{\mathrm H}`$ are $`(1,0,0,0)`$, $`(a^{\mathrm H},1,0,0)`$, $`(0,0,1,0)`$ and $`(c^{\mathrm H},m^{\mathrm H},\zeta^{\mathrm H},L^{\mathrm H})`$. Comparing $`g^{\mathrm H}J_{T_1}g`$ with $`J_{T_1}`$ block row by block row:

- row $`E`$: $`(0,0,0,L)=(0,0,0,1)`$, so $`L=1`$;
- row $`X_0`$: $`(0,1,0,a^{\mathrm H}L+m)=(0,1,0,0)`$, so $`m=-a^{\mathrm H}`$;
- row $`Z`$: $`(0,0,-1,-\zeta)=(0,0,-1,0)`$, so $`\zeta=0`$;
- row $`E^*`$: entry $`(E^*,E^*)`$ is $`c^{\mathrm H}L+m^{\mathrm H}m-\zeta^{\mathrm H}\zeta+L^{\mathrm H}c=c^{\mathrm H}+aa^{\mathrm H}+c`$, and it must vanish.

Thus $`c+c^{\mathrm H}=-aa^{\mathrm H}`$. So $`K:=c+\tfrac12aa^{\mathrm H}`$ satisfies $`K^{\mathrm H}=c^{\mathrm H}+\tfrac12aa^{\mathrm H}=-c-\tfrac12aa^{\mathrm H}=-K`$, that is, $`K\in\mathrm{Sk}`$. Put $`b=\tau(K)`$. By Claim 1(b), $`\mathrm{sk}(b)=K`$, so $`c=\mathrm{sk}(b)-\tfrac12aa^{\mathrm H}=c(a,b)`$, and Claim 2 gives $`g=u(a,b)`$.

Uniqueness: if $`u(a,b)=u(a',b')`$, then Claim 2 gives $`a=a'`$ from the $`(E,X_0)`$ block. The $`(E,E^*)`$ block then gives $`\mathrm{sk}(b)=\mathrm{sk}(b')`$, and Claim 1(a) gives $`b=\tau\mathrm{sk}(b)=b'`$. $`\square`$

**Claim 4 ($`u`$ is a homeomorphism and a Borel isomorphism $`P\to\mathsf U^0`$).**

*Proof.* The entries of $`u(a,b)`$ are real polynomials in the real coordinates of $`(a,b)`$, so $`u`$ is continuous into the matrix space, hence into $`\mathsf U^0`$ with its subspace topology. It is a bijection by Claim 3. Define $`\Psi`$ on all complex matrices $`m`$ by

```math
\Psi(m)=\bigl(m_{EX_0},\ \tau(m_{EE^*}+\tfrac12m_{EX_0}m_{EX_0}^{\mathrm H})\bigr).
```

It is continuous, and Claim 3 says $`\Psi(g)=u^{-1}(g)`$ for $`g\in\mathsf U^0`$. So $`u^{-1}=\Psi|_{\mathsf U^0}`$ is continuous. A homeomorphism maps Borel sets to Borel sets in both directions. Hence, for every Borel $`B\subseteq\mathsf U^0`$, $`\nu_0(B)=\lambda(u^{-1}(B))`$, and every Borel set of $`\mathsf U^0`$ has the form $`u(A)`$ with $`A\subseteq P`$ Borel. $`\square`$

**Claim 5 (group law in coordinates).** Define the continuous, real-bilinear map

```math
\beta(a,a')=\tau\bigl(\tfrac12(a'a^{\mathrm H}-aa'^{\mathrm H})\bigr).
```

Then $`u(a,b)\,u(a',b')=u\bigl(a+a',\,b+b'+\beta(a,a')\bigr)`$, $`u(0,0)=1`$, and $`u(a,b)^{-1}=u(-a,-b)`$.

*Proof.* Multiply the block matrices of Claim 2. The product has the same shape. Its $`(E,X_0)`$ block is $`a'+a`$ and its $`(X_0,E^*)`$ block is $`-a'^{\mathrm H}-a^{\mathrm H}=-(a+a')^{\mathrm H}`$. Its $`(E,E^*)`$ block is $`c(a',b')+a(-a'^{\mathrm H})+c(a,b)`$. Expanding,

```math
c(a,b)+c(a',b')-aa'^{\mathrm H}+\tfrac12(a+a')(a+a')^{\mathrm H}=\mathrm{sk}(b)+\mathrm{sk}(b')+\tfrac12(a'a^{\mathrm H}-aa'^{\mathrm H}).
```

The matrix $`N=\tfrac12(a'a^{\mathrm H}-aa'^{\mathrm H})`$ is skew-Hermitian, because $`(a'a^{\mathrm H})^{\mathrm H}=aa'^{\mathrm H}`$. By Claim 1(b), $`N=\mathrm{sk}(\beta(a,a'))`$, so the $`(E,E^*)`$ block equals $`\mathrm{sk}(b+b'+\beta(a,a'))-\tfrac12(a+a')(a+a')^{\mathrm H}`$. By Claim 2 the product is $`u(a+a',b+b'+\beta(a,a'))`$. Next, $`u(0,0)=1`$ since $`\mathrm{sk}(0)=0`$. Finally, $`\beta(a,-a)=\tau(\tfrac12(-aa^{\mathrm H}+aa^{\mathrm H}))=0`$, so $`u(a,b)u(-a,-b)=u(0,0)=1`$. $`\square`$

In particular, the left translation $`L_g(h)=gh`$, the right translation $`R_g(h)=hg`$ and the inversion $`\iota(h)=h^{-1}`$ of $`\mathsf U^0`$ read in coordinates as follows. For $`g=u(a,b)`$:

```math
L_g\circ u=u\circ\ell,\quad \ell(a',b')=(a'+a,\ b'+b+\beta(a,a')),
```

```math
R_g\circ u=u\circ r,\quad r(a',b')=(a'+a,\ b'+b+\beta(a',a)),
```

```math
\iota\circ u=u\circ(-\mathrm{id}_P).
```

These maps are continuous on $`\mathsf U^0`$ by Claim 4, so $`\mathsf U^0`$ is a topological group.

**Claim 6 (shear invariance).** Let $`V_1,V_2`$ be finite-dimensional real vector spaces with Lebesgue measures $`\lambda_1,\lambda_2`$. Let $`x_0\in V_1`$, let $`h\colon V_1\to V_2`$ be continuous, and put $`T(x,y)=(x+x_0,\ y+h(x))`$. Then $`T_*(\lambda_1\otimes\lambda_2)=\lambda_1\otimes\lambda_2`$.

*Proof.* $`T`$ is continuous, hence Borel. Let $`B\subseteq V_1\times V_2`$ be Borel, and write $`B_x=\{y:(x,y)\in B\}`$, a Borel set. For each $`x`$, $`\{y:T(x,y)\in B\}=B_{x+x_0}-h(x)`$. By Tonelli and translation invariance of $`\lambda_2`$,

```math
(\lambda_1\otimes\lambda_2)(T^{-1}B)=\int_{V_1}\lambda_2(B_{x+x_0}-h(x))\,d\lambda_1(x)=\int_{V_1}\lambda_2(B_{x+x_0})\,d\lambda_1(x).
```

The function $`x\mapsto\lambda_2(B_x)`$ is measurable (Tonelli). By translation invariance of $`\lambda_1`$, the last integral equals $`\int_{V_1}\lambda_2(B_x)\,d\lambda_1(x)=(\lambda_1\otimes\lambda_2)(B)`$. $`\square`$

**Proof of items 1–3.**

*Left and right invariance.* Let $`g=u(a,b)`$. The maps $`\ell`$ and $`r`$ above are of the form in Claim 6, with $`V_1=\mathbb C^{I_\varrho\times\kappa}`$, $`V_2=\mathbb R^{I_\varrho\times I_\varrho}`$ and $`x_0=a`$. The shift is $`h(a')=b+\beta(a,a')`$ for $`\ell`$ and $`h(a')=b+\beta(a',a)`$ for $`r`$, both continuous. Hence $`\ell_*\lambda=\lambda=r_*\lambda`$, and so

```math
(L_g)_*\nu_0=(L_g\circ u)_*\lambda=u_*\ell_*\lambda=\nu_0,\qquad (R_g)_*\nu_0=u_*r_*\lambda=\nu_0 .
```

*Inversion invariance.* Lebesgue measure on each factor is invariant under $`x\mapsto-x`$, so $`(-\mathrm{id}_P)_*\lambda=\lambda`$. Hence $`\iota_*\nu_0=u_*(-\mathrm{id}_P)_*\lambda=\nu_0`$.

*Finite on compacts.* Let $`K\subseteq\mathsf U^0`$ be compact. It is closed in the Hausdorff space $`\mathsf U^0`$, hence Borel. By Claim 4, $`u^{-1}(K)=\Psi(K)`$ is compact in $`P`$, so $`\nu_0(K)=\lambda(u^{-1}(K))<\infty`$.

*Positive on open sets.* Let $`O\subseteq\mathsf U^0`$ be open and nonempty. Then $`u^{-1}(O)`$ is open (since $`u`$ is continuous) and nonempty (since $`u`$ is onto). So $`\nu_0(O)=\lambda(u^{-1}(O))>0`$.

So $`\nu_0`$ is a left Haar measure (item 1) that is right and inversion invariant (item 2).

*$`\sigma`$-finiteness (item 3).* Let $`\bar B_n\subseteq P`$ be the closed ball of radius $`n`$. The sets $`C_n=u(\bar B_n)=\Psi|_{\mathsf U^0}^{-1}(\bar B_n)`$ are Borel, they cover $`\mathsf U^0`$ because $`u`$ is onto, and $`\nu_0(C_n)=\lambda(u^{-1}(u(\bar B_n)))=\lambda(\bar B_n)<\infty`$ because $`u`$ is injective.

**Claim 7 (a Gaussian bound).** For all $`(a,b)\in P`$, $`\|u(a,b)\|_F^2\ge\|a\|^2+\|b\|^2`$.

*Proof.* By Claim 2 the blocks $`(E,X_0)`$ and $`(E,E^*)`$ of $`u(a,b)`$ are off the diagonal and disjoint, and they equal $`a`$ and $`\mathrm{sk}(b)-\tfrac12aa^{\mathrm H}`$. So $`\|u(a,b)\|_F^2\ge\|a\|^2+\|\mathrm{sk}(b)-\tfrac12aa^{\mathrm H}\|_F^2`$. Use the real inner product $`\langle M,N\rangle=\mathrm{Re}\mathrm{tr}(MN^{\mathrm H})`$, whose norm is $`\|\cdot\|_F`$. Let $`K`$ be skew-Hermitian and $`H`$ Hermitian. Then $`\mathrm{tr}(KH^{\mathrm H})=\mathrm{tr}(KH)`$, and

```math
\overline{\mathrm{tr}(KH)}=\mathrm{tr}((KH)^{\mathrm H})=\mathrm{tr}(H^{\mathrm H}K^{\mathrm H})=-\mathrm{tr}(HK)=-\mathrm{tr}(KH),
```

so $`\langle K,H\rangle=0`$. With $`K=\mathrm{sk}(b)`$ (Claim 1(a)) and $`H=\tfrac12aa^{\mathrm H}`$, Pythagoras and Claim 1(c) give

```math
\|\mathrm{sk}(b)-\tfrac12aa^{\mathrm H}\|_F^2=\|\mathrm{sk}(b)\|_F^2+\|\tfrac12aa^{\mathrm H}\|_F^2\ge\|b\|^2. \qquad\square
```

**Proof of item 4 (cutoff).** For $`x\in G_1`$ put $`F(x)=e^{-\|x\|_F^2}\in(0,1]`$, a continuous function on $`G_1`$, and

```math
\Phi(x)=\int_{\mathsf U^0}F(hx)\,d\nu_0(h)=\int_PF(u(p)x)\,d\lambda(p).
```

The second equality is the change of variables for the image measure $`\nu_0=u_*\lambda`$. Its integrand $`h\mapsto F(hx)`$ is continuous, hence Borel.

*Measurability.* The map $`(p,x)\mapsto F(u(p)x)`$ is continuous on $`P\times G_1`$. Both factors are second countable, being subspaces of finite-dimensional real vector spaces. So the Borel $`\sigma`$-algebra of $`P\times G_1`$ is the product of the Borel $`\sigma`$-algebras, and the map is measurable for the product. Since $`\lambda`$ is $`\sigma`$-finite, Tonelli's theorem shows that $`\Phi\colon G_1\to[0,\infty]`$ is measurable.

*$`0<\Phi<\infty`$.* The integrand is everywhere positive and $`\lambda(P)>0`$, so $`\Phi(x)>0`$. For the upper bound, $`x`$ is invertible, so $`\gamma:=\|x^{-1}\|_F>0`$. Submultiplicativity of the Frobenius norm (Cauchy–Schwarz) gives $`\|u(p)\|_F=\|(u(p)x)x^{-1}\|_F\le\gamma\|u(p)x\|_F`$. With Claim 7, for $`p=(a,b)`$,

```math
F(u(p)x)\le\exp\bigl(-\|u(p)\|_F^2/\gamma^2\bigr)\le\exp\bigl(-(\|a\|^2+\|b\|^2)/\gamma^2\bigr).
```

Hence $`\Phi(x)\le\int_Pe^{-(\|a\|^2+\|b\|^2)/\gamma^2}\,d\lambda=(\pi\gamma^2)^{d/2}<\infty`$, where $`d=\dim_{\mathbb R}P`$ (the Gaussian integral).

*Invariance.* Let $`g\in\mathsf U^0`$ and $`x\in G_1`$, and put $`f(h)=F(hx)`$. By right invariance (item 2), $`(R_g)_*\nu_0=\nu_0`$, so

```math
\Phi(gx)=\int f(hg)\,d\nu_0(h)=\int f\,d(R_g)_*\nu_0=\int f\,d\nu_0=\Phi(x).
```

*The cutoff.* Define $`\beta(x)=F(x)/\Phi(x)`$. It is a measurable function $`G_1\to(0,\infty)\subseteq[0,\infty]`$: a quotient of measurable functions whose denominator takes values in $`(0,\infty)`$. For every $`x\in G_1`$, using $`\Phi(hx)=\Phi(x)`$ for $`h\in\mathsf U^0`$,

```math
\int_{\mathsf U^0}\beta(hx)\,d\nu_0(h)=\int_{\mathsf U^0}\frac{F(hx)}{\Phi(x)}\,d\nu_0(h)=\frac{\Phi(x)}{\Phi(x)}=1 .
```

The integrand is measurable, so this lower integral is the ordinary one. Thus $`\beta`$ is a [cutoff](../definitions/grh_is_cutoff.md) for $`\nu_0`$ and the action $`h\cdot x=hx`$ of $`\mathsf U^0`$ on $`G_1`$. So that action [admits a cutoff](../definitions/grh_has_cutoff.md) with respect to $`\nu_0`$, which is item 4. $`\blacksquare`$

*Remark on the formal proof.* The Lean proof obtains the same four properties abstractly. It identifies $`\nu_0`$ with a multiple of a Haar measure through free-entry coordinates and conjugation by the Bessel subgroup (`IsUnimodularHaar.of_freeEntries`). The coordinate computation above replaces that route by the explicit group law of Claim 5.

## Formalization

```lean
instance isUnimodularHaar_besselHaar₀ : IsUnimodularHaar 𝔰.besselHaar₀ :=
  .of_freeEntries mem_besselU0_iff_apply (by simp; lia) besselS_le_normalizer_besselU0 inf_le_left
  besselHaar₀_spec.1 besselHaar₀_spec.2
```
