---
type: lemma
title: "Bessel size bound from a bounded isotropic dual chain of frame vectors"
status: draft
source:
  kind: note
depends_on: [grh_frame_vector_eq_sum, grh_lift_unitri_mem_bessel_u, grh_mem_unitri_group_of_mem_bessel_u, grh_mem_unitri_group, grh_bessel_size_bessel_s_mul, grh_norm_le_of_mem_frame_box]
uses_definitions: [grh_shape_2, grh_shape_n, grh_bessel_index, grh_shape_j1, grh_bessel_frame, grh_frame_vector, grh_bessel_size, grh_lift_unitri, grh_bessel_u, grh_frame_matrix, grh_fi_level, grh_floor_of, grh_frame_box, grh_e_star]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "besselSize_le_of_dual"
  module: "New.RealPlace.FrameNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FrameNorm.lean"
  lines: "97-127"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a [shape](../definitions/grh_shape_2.md) with $`n=\varrho+1`$ [frame vectors](../definitions/grh_shape_n.md), let $`I_{\mathrm{Bessel}}`$ be its [Bessel index set](../definitions/grh_bessel_index.md), let $`J_1`$ be the [complex Gram matrix](../definitions/grh_shape_j1.md) of $`\mathfrak s`$ and $`G_1=U(J_1)`$. For $`v,w\in\mathbb C^{I_{\mathrm{Bessel}}}`$ write $`\langle v,w\rangle=\sum_i\overline{v_i}\,w_i`$ and $`\lVert v\rVert`$ for the Euclidean norm. Let $`x\in G_1`$ and $`M\in\mathbb R`$ with $`1\le M`$, and let $`(V_a)_{a\in\mathbb N}`$ be vectors in $`\mathbb C^{I_{\mathrm{Bessel}}}`$ such that:

1. $`V_a=x^{-1}f_a`$ is the [moved frame vector](../definitions/grh_frame_vector.md) for every $`a\in\{0,\dots,\varrho\}`$, where $`f_a`$ is the basis vector of the [Bessel frame](../definitions/grh_bessel_frame.md) index $`a`$;
2. $`\lVert V_a\rVert\le M`$ for every $`a\le 2\varrho`$;
3. for all $`a,b\in\mathbb N`$ with $`a+b\le 2\varrho`$,

```math
\langle V_a,J_1V_b\rangle=\begin{cases}-1,&a+b=2\varrho,\\0,&a+b<2\varrho.\end{cases}
```

Then the [Bessel size](../definitions/grh_bessel_size.md) of $`x`$ satisfies

```math
\lVert x\rVert_{\mathsf S}\le 8(\varrho+1)\,M.
```

## Proof

**Notation.** Write $`J=J_1`$ and $`h(p,q)=\langle p,Jq\rangle=p^{\mathsf H}Jq`$ for $`p,q\in\mathbb C^{I_{\mathrm{Bessel}}}`$, a Hermitian form that is conjugate-linear in $`p`$. The standard basis vectors are $`e_a`$ and $`e^*_a`$ ($`0\le a<\varrho`$), $`x_k`$ ($`k\in\kappa`$) and $`z`$, and $`f_a`$ ($`0\le a\le\varrho`$) is the frame vector: $`f_a=e_a`$ for $`a<\varrho`$ and $`f_\varrho=z`$. Put $`\varphi_a=x^{-1}f_a`$, so $`\varphi_a=V_a`$ for $`a\le\varrho`$ by hypothesis 1. We use the following properties of $`J`$ and $`G_1`$.

- (J1) Each row and each column of $`J`$ has exactly one nonzero entry, equal to $`\pm1`$, so $`J`$ is a signed permutation matrix. Hence $`\|Jq\|=\|q\|`$, $`J^{\mathsf H}=J`$ and $`J^2=1`$. By Cauchy–Schwarz, $`|h(p,q)|\le\|p\|\,\|Jq\|=\|p\|\,\|q\|`$.
- (J2) From the block form of $`J`$: $`h(e_a,q)=q_{e^*_a}`$, $`h(x_k,q)=q_{x_k}`$ and $`h(z,q)=-q_z`$. Also $`h(e_a,e_b)=h(e_a,z)=h(e_a,x_k)=h(z,x_k)=0`$, $`h(x_k,x_l)=\delta_{kl}`$ and $`h(z,z)=-1`$.
- (G) If $`g\in G_1`$, then $`g^{\mathsf H}Jg=J`$, so $`h(gp,gq)=h(p,q)`$ for all $`p,q`$. Since $`G_1`$ is a group, the same holds for $`g^{-1}`$.

**Claim 1 (Gram–Schmidt).** Define $`f'_0,\dots,f'_\varrho`$ recursively by

```math
f'_a=\varphi_a-\sum_{b< a}c_{ba}\,f'_b,\qquad c_{ba}=\frac{\langle f'_b,\varphi_a\rangle}{\|f'_b\|^2}\quad(b< a),
```

with the convention $`c_{ba}=0`$ when $`f'_b=0`$. Then (i) $`\langle f'_b,f'_a\rangle=0`$ for $`b\ne a`$, and (ii) $`f'_a\in\varphi_a+\mathrm{span}\{\varphi_b:b< a\}`$.

*Proof.* (i) We prove $`\langle f'_b,f'_a\rangle=0`$ for $`b< a`$ by strong induction on $`a`$; the case $`b>a`$ follows by conjugate symmetry. Let $`b< a`$. Then

```math
\langle f'_b,f'_a\rangle=\langle f'_b,\varphi_a\rangle-\sum_{c< a}c_{ca}\langle f'_b,f'_c\rangle=\langle f'_b,\varphi_a\rangle-c_{ba}\|f'_b\|^2.
```

This uses the induction hypothesis for the pairs $`\{b,c\}`$ with $`c\ne b`$, both indices $`< a`$. If $`f'_b\ne0`$, the right side is $`0`$ by the definition of $`c_{ba}`$. If $`f'_b=0`$, both terms vanish. (ii) Again by strong induction: each $`f'_b`$ with $`b< a`$ lies in $`\mathrm{span}\{\varphi_0,\dots,\varphi_b\}\subseteq\mathrm{span}\{\varphi_c:c< a\}`$, and the recursion gives the claim. $`\square`$

**Claim 2 (making the frame orthogonal).** Let $`c=(c_{ba})_{0\le b< a\le\varrho}`$, and let $`u=\mathrm{lift}(c)\in G_1`$ be its [lift](../definitions/grh_lift_unitri.md). Then $`u\in\mathsf S`$ and $`(ux)^{-1}f_a=f'_a`$ for every $`a\le\varrho`$.

*Proof.* By [the lift lemma](grh_lift_unitri_mem_bessel_u.md), $`u`$ lies in the [block unitriangular subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$. Then [the inclusion of U in the groups Q_l](grh_mem_unitri_group_of_mem_bessel_u.md) with $`l=\varrho+1`$ gives $`u\in Q_{\varrho+1}=\mathsf S`$. By the definition of the lift, its [frame block](../definitions/grh_frame_matrix.md), with entries $`F(u)_{b,a}=u_{f(b),f(a)}`$, is the upper unitriangular matrix $`I+c`$: these are the rows and columns $`e_0,\dots,e_{\varrho-1},z`$, which carry $`\begin{pmatrix}A&v\\0&1\end{pmatrix}`$. Put $`\psi_a=(ux)^{-1}f_a`$. Since $`u\in\mathsf U`$, [the frame-vector expansion](grh_frame_vector_eq_sum.md) with $`y=x`$ and $`s=u`$ gives

```math
\varphi_a=\sum_{b\le\varrho}F(u)_{b,a}\,\psi_b=\psi_a+\sum_{b< a}c_{ba}\,\psi_b .
```

By strong induction on $`a`$: if $`\psi_b=f'_b`$ for all $`b< a`$, then $`\psi_a=\varphi_a-\sum_{b< a}c_{ba}f'_b=f'_a`$. $`\square`$

Put $`g=ux\in G_1`$, so $`g^{-1}f_a=f'_a`$.

**Claim 3 (lower bound).** $`1\le\|f'_a\|\,M`$ for every $`a\le\varrho`$. In particular $`f'_a\ne0`$.

*Proof.* By Claim 1(ii), write $`f'_a=\varphi_a+\sum_{b< a}\lambda_b\varphi_b=V_a+\sum_{b< a}\lambda_bV_b`$, using hypothesis 1. Let $`m=2\varrho-a`$, so $`\varrho\le m\le2\varrho`$. Hypothesis 3 gives $`\langle V_a,JV_m\rangle=-1`$ (since $`a+m=2\varrho`$) and $`\langle V_b,JV_m\rangle=0`$ for $`b< a`$ (since $`b+m<2\varrho`$). So $`h(f'_a,V_m)=-1+\sum_{b< a}\overline{\lambda_b}\cdot0=-1`$. By (J1) and hypothesis 2, $`1=|h(f'_a,V_m)|\le\|f'_a\|\,\|V_m\|\le\|f'_a\|\,M`$. $`\square`$

**Claim 4 (upper bound).** $`\|f'_a\|\le M`$ for every $`a\le\varrho`$.

*Proof.* By the recursion and Claim 1(i), $`\|f'_a\|^2=\langle f'_a,\varphi_a\rangle-\sum_{b< a}c_{ba}\langle f'_a,f'_b\rangle=\langle f'_a,\varphi_a\rangle`$. Cauchy–Schwarz and hypothesis 2 (with $`a\le\varrho\le2\varrho`$) give $`\|f'_a\|^2\le\|f'_a\|\,\|V_a\|\le\|f'_a\|\,M`$. Divide by $`\|f'_a\|>0`$ (Claim 3). $`\square`$

**Claim 5 (dual vectors).** For $`b<\varrho`$ put $`v_b=\|f'_b\|^{-2}f'_b`$. Then $`\|v_b\|=\|f'_b\|^{-1}\le M`$ by Claim 3. Moreover, $`\langle f'_a,v_b\rangle=\delta_{ab}`$ for $`a\le\varrho`$, $`b<\varrho`$, and $`h(v_a,v_b)=0`$ for $`a,b<\varrho`$.

*Proof.* The first identity follows from Claim 1(i), together with $`\langle f'_b,f'_b\rangle=\|f'_b\|^2`$. For the second, $`h(v_a,v_b)=\|f'_a\|^{-2}\|f'_b\|^{-2}h(f'_a,f'_b)`$, and by (G) applied to $`g^{-1}`$, $`h(f'_a,f'_b)=h(g^{-1}e_a,g^{-1}e_b)=h(e_a,e_b)=0`$ by (J2). $`\square`$

**Claim 6 (completing the frame).** Put $`C_b=gJv_b`$ for $`b<\varrho`$. There is $`w\in G_1`$ with $`we_a=e_a`$ ($`a<\varrho`$), $`wz=z`$ and $`we^*_b=C_b`$ ($`b<\varrho`$).

*Proof.* First the pairings of the $`C_b`$. By (G), $`h(f_a,C_b)=h(g^{-1}f_a,Jv_b)=\langle f'_a,J^2v_b\rangle=\langle f'_a,v_b\rangle=\delta_{ab}`$ for $`a\le\varrho`$, by (J1) and Claim 5. Thus $`h(e_a,C_b)=\delta_{ab}`$ for $`a<\varrho`$, and $`h(z,C_b)=0`$ (the case $`a=\varrho\ne b`$). Next, $`h(C_a,C_b)=h(Jv_a,Jv_b)=\langle Jv_a,J^2v_b\rangle=\langle v_a,Jv_b\rangle=h(v_a,v_b)=0`$, by (G), $`J^{\mathsf H}=J`$, $`J^2=1`$ and Claim 5.

Let $`w`$ be the matrix whose columns are $`we_a=e_a`$, $`wz=z`$, $`we^*_b=C_b`$ and

```math
wx_k=x_k-\sum_{c<\varrho}\overline{(C_c)_{x_k}}\,e_c\qquad(k\in\kappa).
```

The $`(\varepsilon,\varepsilon')`$ entry of $`w^{\mathsf H}Jw`$ is $`h(w\varepsilon,w\varepsilon')`$ for basis vectors $`\varepsilon,\varepsilon'`$. We check that $`h(w\varepsilon,w\varepsilon')=h(\varepsilon,\varepsilon')=J_{\varepsilon\varepsilon'}`$. Since $`h(q,p)=\overline{h(p,q)}`$ and $`J`$ is real symmetric, it suffices to check unordered pairs, using (J2):
- $`(e_a,e_b)`$, $`(e_a,z)`$: unchanged, so both values are $`0`$.
- $`(e_a,x_k)`$: $`h(e_a,x_k)-\sum_c(\cdot)\,h(e_a,e_c)=0`$.
- $`(z,x_k)`$: $`0`$, likewise.
- $`(x_k,x_l)`$: the cross terms involve $`h(x_k,e_c)=h(e_c,x_l)=h(e_c,e_d)=0`$ for $`c,d<\varrho`$, so the value is $`h(x_k,x_l)=\delta_{kl}`$.
- $`(z,z)`$: $`-1`$.
- $`(e_a,e^*_b)`$: $`h(e_a,C_b)=\delta_{ab}`$.
- $`(z,e^*_b)`$: $`h(z,C_b)=0`$.
- $`(e^*_a,e^*_b)`$: $`h(C_a,C_b)=0`$.
- $`(x_k,e^*_b)`$: $`h(wx_k,C_b)=h(x_k,C_b)-\sum_c(C_c)_{x_k}h(e_c,C_b)=(C_b)_{x_k}-(C_b)_{x_k}=0`$.

Each value equals the corresponding entry of $`J`$. Hence $`w^{\mathsf H}Jw=J`$. Taking determinants gives $`|\det w|^2\det J=\det J\ne0`$ (as $`J^2=1`$), so $`w`$ is invertible and $`w\in G_1`$. When $`\varrho=0`$ there are no $`e_a,e^*_b`$ and $`w=1`$. $`\square`$

**Claim 7 ($`w^{-1}\in\mathsf S`$).** Since $`w`$ fixes $`e_a`$ and $`z`$, so does $`w^{-1}`$. So the columns of $`w^{-1}`$ at the indices $`e_a`$ ($`a<\varrho`$) and $`z`$ are those of the identity. By [the description of Q_l](grh_mem_unitri_group.md) with $`l=\varrho+1=n`$, membership in $`\mathsf S=Q_n`$ requires $`(w^{-1})_{ij}=\delta_{ij}`$ only for columns $`j`$ with $`\max\{\mathrm{fl}(j),\mathrm{lev}(j)\}< n`$ (the alternative $`n< n`$ is false). By the definitions of [level](../definitions/grh_fi_level.md) and [floor](../definitions/grh_floor_of.md), these columns are $`j=e_a`$ (floor and level $`a\le\varrho-1`$) and $`j=z`$ (floor and level $`\varrho`$). Every $`x_k`$ has floor $`n`$, and every $`e^*_a`$ has level $`2\varrho-a\ge\varrho+1`$. Hence $`w^{-1}\in\mathsf S`$. $`\square`$

**Claim 8 (the box estimate).** Put $`y=w^{-1}g=w^{-1}ux\in G_1`$. Then $`\|y\|+1\le8(\varrho+1)M`$.

*Proof.* We have $`y^{-1}=g^{-1}w`$. For $`a\le\varrho`$, $`y^{-1}f_a=g^{-1}wf_a=g^{-1}f_a=f'_a`$, which has norm $`\le M`$ by Claim 4. So $`y`$ lies in the [frame box](../definitions/grh_frame_box.md) $`\mathrm{Box}(M)`$. For $`b<\varrho`$, the column of $`y^{-1}`$ at $`e^*_b`$ is $`y^{-1}e^*_b=g^{-1}C_b=Jv_b`$, whose norm is $`\|v_b\|\le M`$ by (J1) and Claim 5. With $`1\le M`$, [the frame-box norm bound](grh_norm_le_of_mem_frame_box.md) gives $`\|y\|+1\le8(\varrho+1)M`$. $`\square`$

**Conclusion.** Since $`u\in\mathsf S`$ (Claim 2), [the invariance of the Bessel size](grh_bessel_size_bessel_s_mul.md) gives $`\lVert x\rVert_{\mathsf S}=\lVert ux\rVert_{\mathsf S}`$. By the definition of the [Bessel size](../definitions/grh_bessel_size.md) as an infimum over $`\mathsf S`$ (its terms are all $`\ge1`$), and since $`w^{-1}\in\mathsf S`$ (Claim 7),

```math
\lVert ux\rVert_{\mathsf S}\le\|w^{-1}ux\|+1=\|y\|+1\le8(\varrho+1)M
```

by Claim 8. Hence $`\lVert x\rVert_{\mathsf S}\le8(\varrho+1)M`$. $`\blacksquare`$

## Formalization

```lean
lemma besselSize_le_of_dual (hM : 1 ≤ M) (V : ℕ → _) (h : ∀ a, frameVector x a = V a) (n :
  ∀ a ≤ 2 * 𝔰.ϱ, ‖V a‖ ≤ M) (k : ∀ a b, a + b ≤ 2 * 𝔰.ϱ → ⟪V a, toEuclideanLin 𝔰.J₁ (V b)⟫_ℂ =
  ite (a + b = 2 * 𝔰.ϱ) (-1) 0) : besselSize x ≤ 8 * (𝔰.ϱ + 1) * M := by
```
