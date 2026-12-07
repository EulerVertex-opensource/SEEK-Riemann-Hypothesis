---
type: lemma
title: "A compact tube in the real unitary group adapted to the frame-fixing unipotent subgroup"
status: draft
source:
  kind: note
depends_on: [grh_is_unimodular_haar_bessel_haar0, grh_measure_ball_le_covering, grh_mem_bessel_u0_iff_apply]
uses_definitions: [grh_shape_r, grh_shape_n, grh_bessel_haar0, grh_shape_j1, grh_fi_level, grh_bessel_u]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_tube"
  module: "Lib.DiscreteSeries.Bessel.RealMeasures"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/RealMeasures.lean"
  lines: "162-190"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with [rank](../definitions/grh_shape_r.md) $`r=2\varrho+|\kappa|+1`$ and $`n=\varrho+1`$ [frame vectors](../definitions/grh_shape_n.md). Let $`G_1`$ be the complex unitary group of the full Hermitian space (with $`\varrho`$ hyperbolic pairs $`(e_j,e_j^*)`$, the identity form on $`X_0=\mathbb C^\kappa`$ and Gram entry $`-1`$ at $`z`$), let $`\mathsf U^0\le G_1`$ be the subgroup of block upper unitriangular elements (for the levels) fixing every frame vector $`e_1,\dots,e_\varrho,z`$, and let $`\nu_0=du^0_{\mathfrak s}`$ be its [measure](../definitions/grh_bessel_haar0.md). For $`g\in G_1`$ write $`\|g\|`$ for the operator norm of its underlying matrix on the Euclidean coordinate space.

Let $`T\in\mathbb R`$ with $`8r\le T`$. Then there are a compact set $`B\subseteq G_1`$ and a measurable set $`\Omega\subseteq\mathsf U^0`$ such that

- $`0<\nu_0(\Omega)<\infty`$;
- $`\|y\|\le(T^n)^{20}`$ for every $`y\in B`$;
- $`uy\in B`$ for every $`u\in\Omega`$ and every $`y\in G_1`$ with $`\|y\|\le T`$;
- for every $`y\in G_1`$,

  $`\displaystyle \int_{\mathsf U^0}\mathbf 1_B(uy)\,d\nu_0(u)\le T\,\nu_0(\Omega),`$

  an inequality in $`[0,\infty]`$.

## Proof

Throughout, $`I`$ is the basis index set, $`|I|=r`$, and $`J=J_{T_1}`$ is the [Gram matrix](../definitions/grh_shape_j1.md), so $`G_1=\{g\in\mathrm{GL}_I(\mathbb C):g^*Jg=J\}`$ carries the subspace topology of the matrix space. $`\mathsf U\le G_1`$ is the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md), and $`\mathbf 1`$ is the identity matrix, with $`\|\mathbf 1\|=1`$. For $`c\in\mathbb R`$ put $`K_c=\{g\in G_1:\|g\|\le c\}`$.

**Step 1 (preliminaries).** Since $`r=2\varrho+|\kappa|+1\ge1`$, the hypothesis gives $`T\ge8r\ge8`$, and in particular $`T\ge1`$ and $`T>0`$.

(F1) For $`g\in G_1`$ we have $`\|g^{-1}\|=\|g\|`$. Indeed, $`J`$ is real symmetric with $`J^2=\mathbf 1`$, so $`J`$ is unitary. From $`g^*Jg=J`$ we get $`g^{-1}=J^{-1}g^*J=Jg^*J`$. Multiplication by unitary matrices does not change the operator norm, so $`\|g^{-1}\|=\|g^*\|=\|g\|`$.

(F2) Each $`K_c`$ is compact. A matrix $`g`$ with $`g^*Jg=J`$ satisfies $`|\det g|^2\det J=\det J\ne0`$, so it is invertible. Hence $`G_1`$ is the closed set $`\{g:g^*Jg=J\}`$ of the finite-dimensional matrix space. Then $`K_c`$ is closed and bounded there, hence compact by the Heine–Borel theorem.

(F3) By [the entrywise criterion](grh_mem_bessel_u0_iff_apply.md) for $`\mathsf U^0`$, $`u\in G_1`$ lies in $`\mathsf U^0`$ if and only if $`u_{ij}=\delta_{ij}`$ for all $`i,j`$ with $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$ or $`j`$ a frame index. So $`\mathsf U^0`$ is an intersection of closed subsets of $`G_1`$, hence closed. It is also contained in $`\mathsf U`$, whose defining condition is $`u_{ij}=\delta_{ij}`$ whenever $`\mathrm{lev}(i)\ge\mathrm{lev}(j)`$.

(F4) By [the unimodular Haar property](grh_is_unimodular_haar_bessel_haar0.md) of $`\nu_0`$, $`\nu_0`$ is finite on compact subsets of $`\mathsf U^0`$, positive on nonempty open subsets, and right invariant. Since $`\mathsf U^0`$ is a subspace of a finite-dimensional space, it is second countable. So the Borel $`\sigma`$-algebra of $`\mathsf U^0\times\mathsf U^0`$ is the product $`\sigma`$-algebra, and the continuous multiplication of $`\mathsf U^0`$ is measurable.

**Claim D (level dilation).** Let $`t\in\mathbb R`$ with $`t\ge1`$. There is $`d\in G_1`$ with $`\|d\|\le t^{\varrho}`$ and, for every $`x\in\mathsf U`$,

```math
\|d^{-1}xd\|\le1+r^2\frac{\|x\|}{t}.
```

*Proof of Claim D.* Recall that the [level](../definitions/grh_fi_level.md) $`\mathrm{lev}(i)`$ is $`a`$ on the index $`a`$ of the first copy of $`\{0,\dots,\varrho-1\}`$, $`\varrho`$ on the middle indices (those of $`\kappa`$ and $`z`$), and $`2\varrho-a`$ on the index $`a`$ of the last copy; so $`0\le\mathrm{lev}(i)\le2\varrho`$. Let $`d`$ be the real diagonal matrix with $`d_{ii}=t^{\varrho-\mathrm{lev}(i)}`$ (an integer power of $`t>0`$).

(a) $`d\in G_1`$. Since $`d`$ is real diagonal, $`(d^*Jd)_{ij}=d_{ii}J_{ij}d_{jj}`$. By the definition of $`J`$, the entry $`J_{ij}`$ is nonzero only in two cases. Either $`i,j`$ are the indices $`a`$ of the first and of the last copy (in some order), and then $`\mathrm{lev}(i)+\mathrm{lev}(j)=a+(2\varrho-a)=2\varrho`$, so $`d_{ii}d_{jj}=t^{2\varrho-2\varrho}=1`$; or $`i=j`$ is a middle index, and then $`d_{ii}=t^0=1`$. Hence $`d^*Jd=J`$; also $`d`$ is invertible because its diagonal entries are nonzero.

(b) The operator norm of a diagonal matrix is the largest modulus of its diagonal entries. Since $`t\ge1`$ and $`\varrho-\mathrm{lev}(i)\le\varrho`$, each $`d_{ii}=t^{\varrho-\mathrm{lev}(i)}\le t^{\varrho}`$, so $`\|d\|\le t^{\varrho}`$.

(c) For every matrix $`x`$ and all $`i,j`$, $`(d^{-1}xd)_{ij}=d_{ii}^{-1}x_{ij}d_{jj}=t^{\mathrm{lev}(i)-\mathrm{lev}(j)}x_{ij}`$.

(d) Let $`x\in\mathsf U`$ and put $`M=d^{-1}xd-\mathbf 1`$, so $`\|d^{-1}xd\|\le\|\mathbf 1\|+\|M\|=1+\|M\|`$. By (c), $`M_{ij}=t^{\mathrm{lev}(i)-\mathrm{lev}(j)}x_{ij}-\delta_{ij}`$. If $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$, then $`x_{ij}=\delta_{ij}`$ by the definition of $`\mathsf U`$; for $`i=j`$ the exponent is $`0`$, so in all cases $`M_{ij}=0`$. If $`\mathrm{lev}(j)>\mathrm{lev}(i)`$, then $`\delta_{ij}=0`$ and the exponent is at most $`-1`$, so $`|M_{ij}|\le|x_{ij}|/t\le\|x\|/t`$, using $`|x_{ij}|=|\langle e_i,xe_j\rangle|\le\|x\|`$ for the standard basis vectors. Writing $`M=\sum_{i,j}M_{ij}E_{ij}`$ with the matrix units $`E_{ij}`$, which have operator norm $`1`$, the triangle inequality gives $`\|M\|\le\sum_{i,j}|M_{ij}|\le r^2\|x\|/t`$, since $`|I|=r`$. Hence $`\|d^{-1}xd\|\le1+r^2\|x\|/t`$. $`\square`$

**Step 2 (dilation and balls).** Apply Claim D with $`t=T^6\ge1`$. It gives $`d\in G_1`$ with $`\|d\|\le T^{6\varrho}`$ and, for every $`x\in\mathsf U`$,

```math
\|d^{-1}xd\|\le1+r^2\frac{\|x\|}{T^6}.
```

Define $`j:\mathsf U^0\to G_1`$ by $`j(u)=d^{-1}ud`$. It is a continuous group homomorphism. For $`k\in\mathbb N`$ put

```math
A_k=\{u\in\mathsf U^0:\|j(u)\|\le k+2\},
```

so $`A_k\subseteq A_{k+1}`$. Each $`A_k`$ has four properties.

- It is compact. We have $`A_k=\mathsf U^0\cap dK_{k+2}d^{-1}`$, where $`dK_{k+2}d^{-1}`$ is compact by (F2) and $`\mathsf U^0`$ is closed by (F3). So $`A_k`$ is compact in $`G_1`$, hence in the subspace $`\mathsf U^0`$.
- It is measurable, since it is compact in a Hausdorff space and therefore closed.
- $`\nu_0(A_k)<\infty`$, by (F4).
- $`\nu_0(A_k)>0`$. The set $`\{u\in\mathsf U^0:\|j(u)\|<2\}`$ is open, because $`j`$ and the norm are continuous. It contains $`1`$ because $`\|j(1)\|=\|\mathbf 1\|=1<2`$, and it is contained in $`A_k`$. So (F4) applies.

**Step 3 (covering and pigeonhole).** Put $`N=10r^2\ge1`$ and $`a_k=\nu_0(A_k)\in(0,\infty)`$. From $`0\le8r\le T`$ and $`r\ge1`$ we get

```math
N+2=10r^2+2\le12r^2\le64r^2\le T^2 .
```

Hence $`3(N+2)^2\le3T^4\le T^5`$, since $`T\ge3`$. Now apply [the covering bound](grh_measure_ball_le_covering.md) with these data:

- the Hermitian involution $`J`$ of size $`|I|=r`$;
- the group $`S=\mathsf U^0`$, whose multiplication is measurable, with the right-invariant measure $`\nu_0`$ (F4);
- the homomorphism $`j`$;
- $`y=\mathbf 1`$, $`D=1`$, $`R=N+2\ge1`$ and $`K=T^5\ge3DR^2`$.

It gives

```math
a_N=\nu_0\{s:\|j(s)\|\le N+2\}\le(T^5)^{2r^2}\,\nu_0\{s:\|j(s)-\mathbf 1\|\le1\}\le T^N a_0 .
```

The last step holds because $`\|j(s)-\mathbf 1\|\le1`$ implies $`\|j(s)\|\le\|\mathbf 1\|+1=2`$, so $`s\in A_0`$.

We claim that there is $`i< N`$ with $`a_{i+1}\le T\,a_i`$. Suppose not. Then $`a_{k+1}>T\,a_k`$ for all $`k< N`$. These are finite positive reals, so induction gives $`a_k\ge T^ka_0`$ for $`k\le N-1`$. Then $`a_N>T\,a_{N-1}\ge T^Na_0`$, which contradicts the bound above. Fix such an $`i`$. Since $`i< N`$,

```math
i+2\le N+2\le T^2 .
```

**Step 4 (choice of $`B`$ and $`\Omega`$).** Put $`\Omega=A_i`$ and $`B=\Omega K_T=\{uz:u\in\Omega,\ z\in K_T\}\subseteq G_1`$.

- $`B`$ is compact, as the image of the compact set $`\Omega\times K_T`$ (Step 2 and (F2)) under the continuous multiplication of $`G_1`$.
- $`\Omega`$ is measurable and $`0<\nu_0(\Omega)<\infty`$, by Step 2.
- If $`u\in\Omega`$ and $`y\in G_1`$ with $`\|y\|\le T`$, then $`y\in K_T`$, so $`uy\in B`$ by definition.

**Step 5 (norm bound).** Let $`y=uz\in B`$ with $`u\in\Omega`$ and $`z\in K_T`$. Since $`u=d\,j(u)\,d^{-1}`$, (F1) gives

```math
\|u\|\le\|d\|\,\|j(u)\|\,\|d^{-1}\|=\|d\|^2\|j(u)\|\le T^{12\varrho}(i+2)\le T^{12\varrho+2}.
```

Hence $`\|y\|\le\|u\|\,\|z\|\le T^{12\varrho+3}`$. Since $`T\ge1`$ and $`12\varrho+3\le20(\varrho+1)`$, this is at most $`T^{20(\varrho+1)}=(T^n)^{20}`$.

**Step 6 (fibre bound).** Fix $`y\in G_1`$ and put $`E=\{u\in\mathsf U^0:uy\in B\}`$. The map $`u\mapsto uy`$ is continuous and $`B`$ is closed, so $`E`$ is closed, hence measurable. The integrand $`u\mapsto\mathbf 1_B(uy)`$ is the indicator of $`E`$, so

```math
\int_{\mathsf U^0}\mathbf 1_B(uy)\,d\nu_0(u)=\nu_0(E).
```

We show that $`\nu_0(E)\le\nu_0(A_{i+1})`$. If $`E=\varnothing`$ this is clear. Otherwise pick $`u\in E`$, write $`uy=sz`$ with $`s\in A_i`$ and $`z\in K_T`$, and put $`g=s^{-1}u\in\mathsf U^0`$.

Let $`v\in E`$, and write $`vy=qw`$ with $`q\in A_i`$ and $`w\in K_T`$. Then $`v=qwy^{-1}`$ and $`u^{-1}=yz^{-1}s^{-1}`$. Hence

```math
x:=q^{-1}vg^{-1}=q^{-1}vu^{-1}s=q^{-1}\,(qwy^{-1})\,(yz^{-1}s^{-1})\,s=wz^{-1}.
```

On one hand, $`x=q^{-1}vu^{-1}s`$ is a product of elements of $`\mathsf U^0`$, so $`x\in\mathsf U^0\subseteq\mathsf U`$ by (F3). On the other hand, by (F1), $`\|x\|=\|wz^{-1}\|\le\|w\|\,\|z\|\le T^2`$. The dilation bound of Step 2 gives

```math
\|j(x)\|\le1+r^2\frac{T^2}{T^6}=1+\frac{r^2}{T^4}.
```

Since $`vg^{-1}=qx`$ and $`j`$ is a homomorphism,

```math
\|j(vg^{-1})\|\le\|j(q)\|\,\|j(x)\|\le(i+2)\Bigl(1+\frac{r^2}{T^4}\Bigr)
\le(i+2)+\frac{T^2r^2}{T^4}=(i+2)+\Bigl(\frac rT\Bigr)^2\le(i+2)+\frac1{64}\le(i+1)+2 .
```

Here we used $`i+2\le T^2`$ (Step 3) and $`r/T\le1/8`$. Thus $`vg^{-1}\in A_{i+1}`$ for every $`v\in E`$, that is, $`Eg^{-1}\subseteq A_{i+1}`$. The set $`Eg^{-1}`$ is the preimage of $`E`$ under the right translation $`x\mapsto xg`$. Right invariance of $`\nu_0`$ (F4) gives

```math
\nu_0(E)=\nu_0(Eg^{-1})\le\nu_0(A_{i+1}).
```

Combining this with the choice of $`i`$ in Step 3,

```math
\int_{\mathsf U^0}\mathbf 1_B(uy)\,d\nu_0(u)=\nu_0(E)\le\nu_0(A_{i+1})\le T\,\nu_0(A_i)=T\,\nu_0(\Omega)
```

in $`[0,\infty]`$. Here $`T>0`$, so $`T`$ is its own image in $`[0,\infty]`$. Together with Steps 4 and 5, this proves every assertion of the statement. $`\blacksquare`$

## Formalization

```lean
lemma exists_tube (hM : 8 * 𝔰.r ≤ T) : ∃ B Ω, IsCompact B ∧ MeasurableSet Ω ∧ 𝔰.besselHaar₀ Ω ≠ 0 ∧
  𝔰.besselHaar₀ Ω ≠ ∞ ∧ (∀ y ∈ B, ‖y.1.1‖ ≤ (T ^ 𝔰.n) ^ 20) ∧
  (∀ u ∈ Ω, ∀ y, ‖y.1.1‖ ≤ T → u.1 * y ∈ B) ∧ ∀ y, ∫⁻ u, B.indicator 1 (u * y) ∂𝔰.besselHaar₀ ≤
  .ofReal T * 𝔰.besselHaar₀ Ω :=
```
