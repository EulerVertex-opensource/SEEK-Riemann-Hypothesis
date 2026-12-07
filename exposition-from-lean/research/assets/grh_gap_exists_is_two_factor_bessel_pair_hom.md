---
type: lemma
title: "A steep parameter admits a Bessel graph homomorphism satisfying the two-factor conditions"
status: draft
source:
  kind: note
depends_on: [grh_witt_2, grh_bessel_size_le_of_dual, grh_trace_bessel_char_matrix_mul, grh_simple_root_sum_mul, grh_simple_root_sum_inv, grh_simple_root_sum_eq_zero_of_mem_bessel_h, grh_mem_bessel_s, grh_mem_bessel_u, grh_to_bessel_h_mem]
uses_definitions: [grh_shape_2, grh_shape_n, grh_bessel_index, grh_frame_2, grh_hc_param_2, grh_is_steep, grh_lowest_k_type, grh_bessel_graph, grh_bessel_pair_hom, grh_simple_root_sum, grh_bessel_size, grh_shape_j1, grh_middle_gram, grh_split_gram, grh_bessel_frame, grh_frame_vector, grh_e_star, grh_fi_level, grh_bessel_u, grh_embed_h, grh_trace_one_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsSteep.exists_isTwoFactor_besselPairHom"
  module: "New.DiscreteSeries.BesselExistence"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/BesselExistence.lean"
  lines: "108-173"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with number of frame vectors $`n=\varrho+1`$, Bessel index set $`I_{\mathrm{Bessel}}`$ and complex unitary group $`G_1`$. Let $`\varepsilon`$ be a sign function on $`I_{\mathrm{Bessel}}`$ and fix a unitary sign frame $`p`$ for $`(\mathfrak s,\varepsilon)`$ (Definition 8.13 of the paper). Let $`X`$ be a finite set, $`B\in\mathbb R`$, $`l`$ a Harish-Chandra parameter ([Definition A.575](../definitions/grh_hc_param_2.md)) for $`\varepsilon`$, and $`e\colon X\sqcup\{0,\dots,2\varrho+1\}\to I_{\mathrm{Bessel}}`$ a bijection such that $`l`$ is steep (Definition 8.17 of the paper) for $`(B,e)`$. Let $`\tau\colon X\sqcup\{*\}\to\kappa`$ be a bijection, $`a\in\mathbb N`$, and $`u`$ a Harish-Chandra parameter for the constant sign $`1`$ on $`\kappa`$ whose lowest $`K`$-type ([Definition A.579](../definitions/grh_lowest_k_type.md)) satisfies $`\Lambda(u)_i=a`$ for $`i=\tau(*)`$ and $`\Lambda(u)_i=0`$ otherwise. Let $`b\in\mathbb R`$ with

```math
1\le B,\qquad 3B+a\le 2b^2,\qquad 8(\varrho+1)\le b.
```

Then there is $`x\in G_1`$ with Bessel size $`\lVert x\rVert_{\mathsf S}\le b^{5n}`$ such that the Bessel graph homomorphism (Definition 8.21 of the paper) $`j_x\colon\mathrm{Gr}_{\mathfrak s}\to U(D_\varepsilon)\times U(I_\kappa)`$ on the Bessel graph satisfies the following conditions, where for $`s=(g,k)\in\mathrm{Gr}_{\mathfrak s}`$ one puts $`\phi(s)=\sigma(g)-\overline{\sigma(g)}`$ with $`\sigma`$ the sum of the superdiagonal frame entries, writes $`j_x(s)=(g',k')`$, and lets $`\Lambda(\cdot)`$ also denote the diagonal matrix of a lowest $`K`$-type:

1. $`\mathrm{tr}\bigl(\Lambda(l)(g'-1)\bigr)-\mathrm{tr}\bigl(\Lambda(u)(k'-1)\bigr)=\phi(s)`$ and $`\mathrm{tr}(g'-1)=\mathrm{tr}(k'-1)`$ for every $`s`$;
2. $`\phi(st)=\phi(s)+\phi(t)`$ and $`\mathrm{Re}\phi(s)=0`$ for all $`s,t`$;
3. $`\Lambda(u)_{\tau(y)}=0`$ for every $`y\in X`$, and $`0\le\Lambda(u)_i`$ for every $`i\in\kappa`$;
4. for every unitary $`w\in U(X)`$ there is $`s\in\mathrm{Gr}_{\mathfrak s}`$ with

   $`\displaystyle (g'-1,\ k'-1)=\bigl(P_e(w-1)P_e^{*},\ P_\tau(w-1)P_\tau^{*}\bigr),`$

   where $`P_e`$ and $`P_\tau`$ are the $`0/1`$ matrices of the inclusions $`y\mapsto e(y)`$ and $`y\mapsto\tau(y)`$ of $`X`$.

Together with the steepness of $`l`$, these are the conditions that $`j_x`$ satisfies the two-factor hypotheses for $`(l,u,\tau|_X,B,e,\phi)`$. The two remaining two-factor hypotheses, $`\eta(\tau(y))=1`$ for $`y\in X`$ and $`\Lambda(u)_i\le3B`$ whenever $`\eta(i)\ne\eta(i')`$, hold trivially, because the second factor $`U(I_\kappa)`$ carries the constant sign $`\eta=1`$.

## Proof

**Notation.** Write $`I=I_{\mathrm{Bessel}}`$, $`\delta_i\in\mathbb C^I`$ for the standard basis vector at $`i\in I`$, $`A^*`$ for the conjugate transpose, and $`\langle v,w\rangle_J=v^*J_1w`$, where $`J_1`$ is the Gram matrix of $`\mathfrak s`$. For $`0\le k<\varrho`$, write $`e_k`$ and $`e^*_k`$ for the indices numbered $`k`$ in the first and last blocks of $`I`$, respectively. Thus $`J_1`$ pairs $`\delta_{e_k}`$ with $`\delta_{e^*_k}`$, is the identity on the middle indices $`\kappa`$, and has entry $`-1`$ at $`z`$. It is Hermitian with $`J_1^2=1`$. Let $`f_k=\delta_{f(k)}`$ for $`0\le k\le\varrho`$, where $`f`$ is the Bessel frame ([Definition A.58](../definitions/grh_bessel_frame.md)). Thus $`f_k=\delta_{e_k}`$ for $`k<\varrho`$ and $`f_\varrho=\delta_z`$. Every element of $`\mathrm{Gr}_{\mathfrak s}`$ is written $`s=(s_1,s_2)`$, and $`\iota`$ is the embedding $`U(I_\kappa)\to G_1`$. Write $`\Lambda_l=\mathrm{diag}(\Lambda(l))`$ and $`\Lambda_u=\mathrm{diag}(\Lambda(u))`$, and let $`D_\varepsilon=\mathrm{diag}(\varepsilon)=p^*J_1p`$. For a statement $`P`$, $`[P]\in\{0,1\}`$ is its indicator, and $`0^0=1`$.

**Step 1 (weights).** For $`0\le i\le 2\varrho+1`$ put $`t_i=\Lambda(l)_{e(i)}-a\in\mathbb Z`$. By steepness, $`i\mapsto t_i`$ is strictly decreasing, and $`-3B-a\le t_i\le -B-a`$. Since $`B\ge1`$ and $`a\ge0`$, one gets $`t_0\le-1<0`$ and $`|t_i|\le 3B+a\le 2b^2`$. Also $`b\ge 8(\varrho+1)\ge8`$, so $`b\ge1`$ and

```math
t_i^2\le 4b^4\le b^5 .
```

**Claim 1 (Lagrange weights).** Let $`x_0>x_1>\dots>x_{N-1}`$ be integers and $`\pi_k=\prod_{j\ne k}(x_k-x_j)`$. Then $`(-1)^k\pi_k\ge1`$, so $`c_k=\sqrt{(-1)^k\pi_k}`$ satisfies $`c_k\ge1`$ and $`c_k^2=(-1)^k\pi_k`$. Moreover, for $`0\le m\le N-1`$,

```math
\sum_{k=0}^{N-1}(-1)^k\frac{x_k^m}{c_k^2}=[m=N-1].
```

*Proof of Claim 1.* The factor $`x_k-x_j`$ is negative exactly for the $`k`$ indices $`j<k`$, and every factor is a nonzero integer. Hence $`(-1)^k\pi_k=|\pi_k|\ge1`$. By Lagrange interpolation, every real polynomial $`P`$ of degree $`<N`$ equals $`\sum_kP(x_k)\prod_{j\ne k}(X-x_j)/\pi_k`$, since both sides have degree $`<N`$ and agree at the $`N`$ distinct points $`x_k`$. Comparing coefficients of $`X^{N-1}`$ with $`P=X^m`$ gives $`[m=N-1]=\sum_kx_k^m/\pi_k=\sum_k(-1)^kx_k^m/c_k^2`$.

Apply Claim 1 with $`N=2\varrho+3`$ to $`x_0=0`$ and $`x_{i+1}=t_i`$. This sequence is strictly decreasing by Step 1. One gets $`c_0,\dots,c_{2\varrho+2}\ge1`$ with

```math
\sum_{i=0}^{2\varrho+1}(-1)^i\frac{t_i^m}{c_{i+1}^2}=\frac{0^m}{c_0^2}-[m=2\varrho+2]\qquad(0\le m\le 2\varrho+2). \qquad\text{(L)}
```

**Step 2 (vectors and their Gram matrix).** For $`y\in X`$ put $`\gamma_y=\delta_{e(y)}`$. For $`h\in\mathbb N`$ put

```math
v_h=\sum_{i=0}^{2\varrho+1}\frac{c_0^{[h=0]}\,t_i^h}{c_{i+1}}\,\delta_{e(i)}\in\mathbb C^I .
```

Since $`p^*J_1p=D_\varepsilon`$, one has $`\langle pv,pw\rangle_J=v^*D_\varepsilon w`$. By steepness, $`\varepsilon(e(y))=1`$ and $`\varepsilon(e(i))=(-1)^i`$. Since $`\gamma_y`$ and $`v_h`$ have disjoint supports and $`D_\varepsilon`$ is diagonal,

```math
\langle p\gamma_y,p\gamma_{y'}\rangle_J=[y=y'],\qquad \langle p\gamma_y,pv_h\rangle_J=0,\qquad \langle pv_h,pv_m\rangle_J=c_0^{[h=0]+[m=0]}\sum_i(-1)^i\frac{t_i^{h+m}}{c_{i+1}^2}.
```

All these numbers are real. Applying (L) with $`m`$ replaced by $`h+m`$ gives the following identities.
- (A) $`\langle pv_0,pv_0\rangle_J=c_0^2\cdot c_0^{-2}=1`$.
- (B) If $`1\le m\le 2\varrho+1`$, then $`\langle pv_0,pv_m\rangle_J=\langle pv_m,pv_0\rangle_J=c_0(0-0)=0`$.
- (C) If $`h,m\ge1`$ and $`h+m\le2\varrho+2`$, then $`\langle pv_h,pv_m\rangle_J=-[h+m=2\varrho+2]`$.

**Step 3 (Witt).** Let $`\Sigma=(X\sqcup\{*\})\sqcup\{0,\dots,\varrho\}`$. Let $`C'`$ be the $`I\times\Sigma`$ matrix with columns $`\gamma_y`$ ($`y\in X`$), $`v_0`$ (at $`*`$) and $`v_{k+1}`$ (at $`k`$). Let $`Y`$ be the $`I\times\Sigma`$ matrix with columns $`\delta_{\tau(y)}`$ ($`y\in X`$), $`\delta_{\tau(*)}`$ (at $`*`$) and $`f_k`$ (at $`k`$), where $`\tau(\cdot)`$ is read as a middle index of $`I`$.

*Equal Gram matrices.* For $`Y`$, use that $`J_1`$ is the identity on $`\kappa`$ and has no entries between $`\kappa`$ and the indices $`e_k,z`$. Also $`J_1(e_k,e_{k'})=J_1(e_k,z)=0`$ and $`J_1(z,z)=-1`$. Hence $`Y^*J_1Y`$ is the identity on $`X\sqcup\{*\}`$, zero between $`X\sqcup\{*\}`$ and $`\{0,\dots,\varrho\}`$, and on $`\{0,\dots,\varrho\}`$ has the single entry $`-1`$ at $`(\varrho,\varrho)`$. For $`pC'`$, Step 2 gives the same matrix. The columns $`p\gamma_y`$ are orthonormal and $`J`$-orthogonal to everything else. Next, $`\langle pv_0,pv_0\rangle_J=1`$ by (A), and $`\langle pv_0,pv_{k+1}\rangle_J=0`$ by (B), since $`k+1\le\varrho+1\le2\varrho+1`$. Finally, $`\langle pv_{k+1},pv_{k'+1}\rangle_J=-[k+k'=2\varrho]=-[k=k'=\varrho]`$ by (C), since $`k+k'+2\le2\varrho+2`$.

*Left inverses.* $`\tau`$ is injective, and $`f`$ is injective with values outside $`\kappa`$. So the columns of $`Y`$ are distinct standard basis vectors and $`Y^*Y=1`$. For $`C'`$, the columns $`\gamma_y`$ are supported on $`e(X)`$ and the $`v_h`$ on $`e(\{0,\dots,2\varrho+1\})`$. So it suffices that $`v_0,\dots,v_{\varrho+1}`$ are linearly independent. Up to the nonzero row scalings $`c_{i+1}^{-1}`$ and column scalings $`c_0^{[h=0]}`$, their coefficient matrix is the Vandermonde matrix $`(t_i^h)_{0\le i\le2\varrho+1,\,0\le h\le\varrho+1}`$. It has distinct nodes $`t_i`$ and at least as many rows ($`2\varrho+2`$) as columns ($`\varrho+2`$), so it has full column rank [Horn and Johnson, *Matrix Analysis*, §0.9.11]. Since $`p`$ is invertible, $`pC'`$ has full column rank and hence a left inverse over $`\mathbb C`$.

Complex conjugation is an involution with $`i\ne\bar i`$, and $`J_1`$ is Hermitian and invertible. By Witt's theorem for Hermitian frames with equal Gram matrices there is $`g\in G_1=U(J_1)`$ with $`gpC'=Y`$. Put $`q=gp`$. Then $`q^*J_1q=p^*g^*J_1gp=p^*J_1p=D_\varepsilon`$, and

```math
q\gamma_y=\delta_{\tau(y)}\ (y\in X),\qquad qv_0=\delta_{\tau(*)},\qquad qv_{k+1}=f_k\ (0\le k\le\varrho). \qquad\text{(Q)}
```

By the definition of $`j_x`$ (Definition 8.21 of the paper), $`j_g(s)=(p^{-1}g^{-1}s_1gp,s_2)=(q^{-1}s_1q,s_2)`$. So $`g'-1=q^{-1}(s_1-1)q`$ and $`k'-1=s_2-1`$.

**Step 4 (size).** Put $`V_j=pv_{j+1}`$ ($`j\in\mathbb N`$) and $`M=b^{5\varrho+4}\ge1`$. The three hypotheses of the bessel size bound from a bounded isotropic dual chain of frame vectors hold as follows.
- For $`j\le\varrho`$, (Q) gives $`V_j=g^{-1}qv_{j+1}=g^{-1}f_j`$, the moved frame vector.
- For $`j\le2\varrho`$, $`p`$ is unitary, $`c_{i+1}\ge1`$ and $`t_i^2\le b^5`$. Since $`b\ge1`$ and $`2\varrho+2\le b`$,

  $`\displaystyle \lVert V_j\rVert^2=\sum_i\frac{(t_i^2)^{j+1}}{c_{i+1}^2}\le(2\varrho+2)\,b^{5(j+1)}\le(2\varrho+2)\,b^{10\varrho+5}\le b^{10\varrho+8}=M^2 .`$
- For $`j+b'\le2\varrho`$, (C) applies to $`(j+1,b'+1)`$ and gives $`\langle V_j,J_1V_{b'}\rangle=\langle pv_{j+1},pv_{b'+1}\rangle_J=-[j+b'=2\varrho]`$.

Hence the Bessel size (defined in Theorem 8.23 of the paper) satisfies $`\lVert g\rVert_{\mathsf S}\le8(\varrho+1)b^{5\varrho+4}\le b\cdot b^{5\varrho+4}=b^{5n}`$.

**Step 5 (the operator $`D`$).** Let $`D=q\Lambda_lq^{-1}`$. By steepness $`\Lambda(l)_{e(y)}=0`$, so $`\Lambda_l\gamma_y=0`$. Since $`\Lambda(l)_{e(i)}=t_i+a`$,

```math
\Lambda_lv_h=\sum_i\frac{(t_i+a)c_0^{[h=0]}t_i^h}{c_{i+1}}\delta_{e(i)}=a\,v_h+c_0^{[h=0]}v_{h+1}.
```

Applying $`q`$ and (Q) with $`Dqw=q\Lambda_lw`$ gives

```math
D\delta_{\tau(y)}=0\ (y\in X),\qquad D\delta_{\tau(*)}=a\,\delta_{\tau(*)}+c_0f_0,\qquad Df_k=a\,f_k+f_{k+1}\ (0\le k<\varrho). \qquad\text{(D)}
```

Moreover $`J_1D=D^*J_1`$. Indeed $`J_1=q^{-*}D_\varepsilon q^{-1}`$, so $`J_1D=q^{-*}D_\varepsilon\Lambda_lq^{-1}`$ and $`D^*J_1=q^{-*}\Lambda_lq^*q^{-*}D_\varepsilon q^{-1}=q^{-*}\Lambda_lD_\varepsilon q^{-1}`$. These agree because $`\Lambda_l`$ is real diagonal and commutes with $`D_\varepsilon`$. Now take the $`(e_r,j)`$ entry of this identity, $`r<\varrho`$. Row $`e_r`$ of $`J_1`$ is $`\delta_{e^*_r}^{\mathsf T}`$, and by (D) column $`e_r`$ of $`D`$ is $`a\delta_{e_r}+f_{r+1}`$ with real coefficients. So

```math
D_{e^*_r,j}=a\,[j=e^*_r]+(J_1)_{f(r+1),j}\qquad(j\in I). \qquad\text{(R)}
```

**Claim 2 (trace on the graph).** Let $`\mathrm{lev}`$ be the level function ([Definition A.57](../definitions/grh_fi_level.md)). Let $`M`$ be an $`I\times I`$ matrix with $`M_{ij}=0`$ whenever $`\mathrm{lev}(j)<\mathrm{lev}(i)`$. Then $`\mathrm{tr}(M(s_1-\iota(s_2)))=0`$ for every $`s\in\mathrm{Gr}_{\mathfrak s}`$.

*Proof of Claim 2.* Put $`v=\iota(s_2)^{-1}s_1\in\mathsf U`$, so $`s_1-\iota(s_2)=\iota(s_2)(v-1)`$. The matrix $`\iota(s_2)`$ has nonzero entries only on the diagonal or inside $`\kappa\times\kappa`$, that is, between indices of equal level. So $`N=M\iota(s_2)`$ also satisfies $`N_{ij}=0`$ whenever $`\mathrm{lev}(j)<\mathrm{lev}(i)`$. By the entrywise criterion for membership in the Bessel unipotent subgroup $`\mathsf U`$, $`(v-1)_{ji}=0`$ whenever $`\mathrm{lev}(i)\le\mathrm{lev}(j)`$. In $`\mathrm{tr}(N(v-1))=\sum_{i,j}N_{ij}(v-1)_{ji}`$, every term therefore has a vanishing factor.

**Claim 3.** Let $`K`$ be the chain matrix in the trace formula for the chain matrix against an isometry for $`A=\mathbb C`$ and the middle Gram matrix $`T=\mathrm{diag}(I_\kappa,-1)`$, so that $`J_T=J_1`$. Then $`(D-K)_{yx}=0`$ whenever $`\mathrm{lev}(x)<\mathrm{lev}(y)`$.

*Proof of Claim 3.* Recall $`K_{yx}=\sum_{0\le i<\varrho}\bigl([x=e_i][y=f(i+1)]+[y=e^*_i](J_1)_{f(i+1),x}\bigr)`$. For $`0\le i<\varrho`$, the frame index $`f(i+1)`$ is $`e_{i+1}`$ if $`i+1<\varrho`$ and $`z`$ if $`i+1=\varrho`$. All these indices pair trivially with every $`e_k`$, so column $`e_k`$ of $`K`$ is $`f_{k+1}`$. Since none of these frame indices equals an $`e^*_r`$, row $`e^*_r`$ of $`K`$ is $`\bigl((J_1)_{f(r+1),x}\bigr)_x`$. By (D) and (R), column $`e_k`$ of $`D-K`$ is $`a\delta_{e_k}`$, and row $`e^*_r`$ of $`D-K`$ is $`a\delta_{e^*_r}^{\mathsf T}`$.

Now let $`\mathrm{lev}(x)<\mathrm{lev}(y)`$. If $`x=e_k`$, then $`y\ne e_k`$, so $`(D-K)_{y,e_k}=0`$. If $`x`$ is a middle index, then $`\mathrm{lev}(y)>\varrho`$, so $`y=e^*_r`$ and $`(D-K)_{e^*_r,x}=a[x=e^*_r]=0`$. If $`x=e^*_k`$, then $`y=e^*_r`$ with $`r<k`$, and $`(D-K)_{e^*_r,e^*_k}=a[r=k]=0`$.

**Step 6 (condition 1).** Let $`s\in\mathrm{Gr}_{\mathfrak s}`$. By Definition 8.15 of the paper, applying the graph condition to $`s^{-1}\in\mathrm{Gr}_{\mathfrak s}`$ (Proposition 8.16 of the paper) gives $`s_1\iota(s_2)^{-1}\in\mathsf U`$. So $`s_1=(s_1\iota(s_2)^{-1})\,\iota(s_2)`$, with $`\iota(s_2)\in\mathsf H`$ since the middle unitary group maps into the Bessel subgroup $`\mathsf H`$. Since $`\mathbb C`$ has the trace-one element $`\tfrac12`$ ([Definition A.71](../definitions/grh_trace_one_2.md)), the factorization of the Bessel subgroup as unipotent times middle subgroup ($`\mathsf S=\mathsf U\mathsf H`$) gives $`s_1\in\mathsf S`$. Also $`\iota(s_2)^{\pm1}=\iota(s_2^{\pm1})\in\mathsf H`$.

By cyclicity of the trace, $`\mathrm{tr}(\Lambda_l(g'-1))=\mathrm{tr}(\Lambda_lq^{-1}(s_1-1)q)=\mathrm{tr}(D(s_1-1))`$. By Claims 2 and 3,

```math
\mathrm{tr}(D(s_1-1))=\mathrm{tr}(K(s_1-\iota(s_2)))+\mathrm{tr}(D(\iota(s_2)-1)).
```

The trace formula for the chain matrix against an isometry, together with negation of the simple-root sum under inversion on $`\mathsf S`$, gives $`\mathrm{tr}(Ks_1)=\sigma(s_1)+\overline{\sigma(s_1^{-1})}=\sigma(s_1)-\overline{\sigma(s_1)}=\phi(s)`$. Together with vanishing of the simple-root sum on $`\mathsf H`$, it gives $`\mathrm{tr}(K\iota(s_2))=\sigma(\iota(s_2))+\overline{\sigma(\iota(s_2)^{-1})}=0`$.

Finally, $`\iota(s_2)-1`$ is supported on $`\kappa\times\kappa`$, where it equals $`s_2-1`$. So $`\mathrm{tr}(D(\iota(s_2)-1))=\sum_{i,j\in\kappa}D_{ij}(s_2-1)_{ji}`$. Every $`j\in\kappa`$ is $`\tau(y)`$ or $`\tau(*)`$, and $`f_0\notin\mathbb C^\kappa`$. So (D) gives $`D_{ij}=a[i=j=\tau(*)]=\Lambda(u)_j[i=j]`$ for $`i,j\in\kappa`$. Hence this trace equals $`\mathrm{tr}(\Lambda_u(s_2-1))=\mathrm{tr}(\Lambda_u(k'-1))`$. Altogether

```math
\mathrm{tr}\bigl(\Lambda(l)(g'-1)\bigr)-\mathrm{tr}\bigl(\Lambda(u)(k'-1)\bigr)=\phi(s).
```

For the second identity of condition 1, Claim 2 with $`M=1`$ gives

```math
\mathrm{tr}(g'-1)=\mathrm{tr}(s_1-1)=\mathrm{tr}(s_1-\iota(s_2))+\mathrm{tr}(\iota(s_2)-1)=0+\mathrm{tr}(s_2-1)=\mathrm{tr}(k'-1).
```

**Step 7 (conditions 2 and 3).** For $`s,t\in\mathrm{Gr}_{\mathfrak s}`$ one has $`(st)_1=s_1t_1`$ with $`s_1,t_1\in\mathsf S`$ (Step 6). By additivity of the simple-root sum on the Bessel subgroup $`\mathsf S`$, $`\sigma(s_1t_1)=\sigma(s_1)+\sigma(t_1)`$. Since conjugation is additive, $`\phi(st)=\phi(s)+\phi(t)`$. Also $`\mathrm{Re}(w-\bar w)=0`$ for every $`w\in\mathbb C`$. For $`y\in X`$, $`\tau(y)\ne\tau(*)`$, so $`\Lambda(u)_{\tau(y)}=0`$. Every $`\Lambda(u)_i`$ is $`0`$ or $`a\ge0`$.

**Step 8 (condition 4).** Let $`w\in U(X)`$. Write $`P_\tau`$ for the $`\kappa\times X`$ inclusion matrix of $`\tau|_X`$, so that $`P_\tau^*P_\tau=1_X`$, and put $`k=1+P_\tau(w-1)P_\tau^*=P_\tau wP_\tau^*+(1-P_\tau P_\tau^*)`$. Since $`P_\tau^*(1-P_\tau P_\tau^*)=0`$,

```math
k^*k=P_\tau w^*wP_\tau^*+(1-P_\tau P_\tau^*)=1,
```

so $`k\in U(I_\kappa)`$. Then $`s=(\iota(k),k)\in\mathrm{Gr}_{\mathfrak s}`$, because $`\iota(k)^{-1}\iota(k)=1\in\mathsf U`$, and $`k'-1=k-1=P_\tau(w-1)P_\tau^*`$.

Let $`Q`$ be the $`I\times X`$ matrix with columns $`\delta_{\tau(y)}`$. Then $`\iota(k)-1=Q(w-1)Q^*`$, and $`qP_e=Q`$ by (Q), since column $`y`$ of $`P_e`$ is $`\gamma_y`$. Moreover row $`\tau(y)`$ of $`q`$ is $`\delta_{e(y)}^{\mathsf T}`$. To see this, take the $`(e(y),j)`$ entry of $`q^*J_1q=D_\varepsilon`$. Column $`e(y)`$ of $`q`$ is $`\delta_{\tau(y)}`$, and row $`\tau(y)`$ of $`J_1`$ is $`\delta_{\tau(y)}^{\mathsf T}`$, so the left side is $`q_{\tau(y),j}`$. The right side is $`\varepsilon(e(y))[j=e(y)]=[j=e(y)]`$. Thus $`Q^*q=P_e^*`$, and

```math
g'-1=q^{-1}(\iota(k)-1)q=q^{-1}Q(w-1)Q^*q=q^{-1}qP_e(w-1)P_e^*=P_e(w-1)P_e^*.
```

Steps 4 and 6–8 prove the statement with $`x=g`$.


## Formalization

```lean
lemma IsSteep.exists_isTwoFactor_besselPairHom {X} [Fintype X] {B} {l : HCParam ε} {e :
  X ⊕ Fin (2 * 𝔰.ϱ + 2) ≃ 𝔰.BesselIndex} (H : IsSteep l B e) (τ : X ⊕ Unit ≃ 𝔰.κ) {u : HCParam 1}
  {a : ℕ} (ha : ∀ i, u.lowestKType i = ite (i = τ (.inr ())) a 0) {b} (hB : 1 ≤ B) (hb : 3 * B + a ≤
  b ^ 2 * 2) (b1 : 8 * (𝔰.ϱ + 1) ≤ b) : ∃ x, besselSize x ≤ b ^ (5 * 𝔰.n) ∧ IsTwoFactor l u
  (besselPairHom x) (τ ∘ .inl) B e fun s ↦ simpleRootSum s.1.1 - conj (simpleRootSum s.1.1) :=
```
