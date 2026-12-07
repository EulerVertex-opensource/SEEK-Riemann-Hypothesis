---
type: lemma
title: "Root bounds and orthogonality for spherical Hecke root strings"
status: draft
source:
  kind: note
depends_on: [grh_partial_hecke_mem_level_space, grh_partial_hecke_dual, grh_partial_hecke_hyperplane_count, grh_partial_hecke_zero_eq_hecke_gl, grh_coeff_hecke_poly]
uses_definitions: [grh_has_root_string, grh_partial_hecke, grh_compact_mean, grh_hecke_poly_2, grh_kw, grh_level_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "chain_lemma"
  module: "Lib.LocalGL.Tadic.ChainLemma"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Tadic/ChainLemma.lean"
  lines: "79-159"
  statement_hash: "d31a9c763e3c"
  proof_hash: "733b371cb047"
---

## Statement

Let $`E`$ be a number field, $`w`$ a finite place of $`E`$, $`F=E_w`$ its completion, and $`q=q_w`$ the cardinality of its residue field. Let $`N\ge 1`$ be a natural number, $`K=K_w=\mathrm{GL}_N(\mathcal O_F)`$ the integral general linear subgroup, and $`I_1\subseteq K`$ the subgroup whose reduction modulo the maximal ideal is upper unitriangular. Let $`(\rho,V)`$ be a smooth complex representation of $`\mathrm{GL}_N(F)`$ with a positive-definite invariant sesquilinear form $`B`$, conjugate-linear in its first variable and linear in its second. Suppose $`0\ne x\in V^K`$ and $`t\colon\mathbb N\to\mathbb C`$ satisfy $`T_jx=t(j)x`$ for every $`j\in\mathbb N`$. Here $`T_j`$ is the unnormalized spherical Hecke operator given by the indicator of the set of $`g`$ for which $`\varpi\mathcal O_F^N\subseteq g\mathcal O_F^N\subseteq\mathcal O_F^N`$ and $`\mathrm{ord}_w(\det g)=j`$, with $`K`$ of volume one. This set is independent of the uniformizer used to describe it. Suppose $`P\in\mathbb C[X]`$ is the [Hecke polynomial](../definitions/grh_hecke_poly_2.md) $`P_{q,N,t}`$,

```math
P(X)=\sum_{j=0}^{N}(-1)^j q^{\binom j2}t(j)X^{N-j}.
```

Let $`\varpi\in F^\times`$ have multiplicative valuation $`\exp(-1)`$ and let $`U`$ be the unnormalized Hecke operator for $`I_1\mathrm{diag}(\varpi,1,\ldots,1)I_1`$, acting on $`V^{I_1}`$ with $`I_1`$ of volume one.

For every $`c\in\mathbb C`$, if $`P(c)=0`$ and $`P(qc)\ne 0`$, then

```math
\frac{q^N}{q^2}\le |c|^2.
```

Moreover, for every $`d\in\mathbb C`$ with $`d\ne 0`$, every $`k\in\mathbb N`$, and every $`R\in\mathbb C[X]`$, suppose there is an $`S\in\mathbb C[X]`$ such that $`S\mid R`$ and

```math
P(d^{-1}X)=\left(\prod_{i=0}^{k}(X-q^i)\right)S(X).
```

Then for every $`y\in V^{I_1}`$, with $`G(X)=(dX-q^k)R(dX)`$, one has $`B(x,G(U)y)=0`$.

## Proof

Write $`n=N-1`$, $`L=q^n`$, $`Q=q^N=qL`$, $`b=L/q`$, and $`t_j=t(j)`$. In particular $`q>1`$ since the norm of a finite place exceeds $`1`$, and $`L^2=bQ`$. Put $`\beta=\mathrm{diag}(\varpi,1,\ldots,1)`$, $`\gamma=\varpi\,1_N`$, and $`\eta=\gamma^{-1}\beta=\mathrm{diag}(1,\varpi^{-1},\ldots,\varpi^{-1})`$. Let $`M=e_{I_1}`$ be the [compact averaging operator](../definitions/grh_compact_mean.md) for $`I_1`$. Here $`I_1`$ is compact: $`\mathcal O_F`$ is compact, so $`K=\mathrm{GL}_N(\mathcal O_F)`$ is compact, and $`I_1`$ is an open (hence closed) subgroup of $`K`$ because it contains the open principal congruence subgroup of matrices in $`K`$ reducing to $`1_N`$ modulo the maximal ideal $`\mathfrak m=\varpi\mathcal O_F`$.

For any $`v\in V`$, smoothness of $`\rho`$ implies that the stabilizer in $`I_1`$ of each vector is open, so by compactness of $`I_1`$ the orbit $`I_1 v`$ is finite. The subgroup $`J_v=\{h\in I_1\mid \rho(h)w=w\text{ for all }w\in I_1 v\}`$ is therefore an open normal subgroup of $`I_1`$, and $`I_1/J_v`$ is a finite group. In the defining average for $`e_{I_1}v`$ of $`f_v(a,b)=\rho(a^{-1}b)v`$ over $`D=I_1\times I_1`$ modulo the right stabilizer $`S_v`$ of $`f_v`$, we have $`J_v\times J_v\le S_v`$, since $`\rho(u_1^{-1})\rho(a^{-1}b)\rho(u_2)v=\rho(a^{-1}b)v`$ for all $`u_1,u_2\in J_v`$. Partitioning each coset of $`S_v`$ in $`D`$ into $`[S_v:J_v\times J_v]`$ cosets of $`J_v\times J_v`$ gives

```math
Mv=\frac{1}{|I_1/J_v|^2}\sum_{(aJ_v,bJ_v)\in (I_1/J_v)^2}\rho(a^{-1}b)v=\frac{1}{|I_1/J_v|}\sum_{hJ_v\in I_1/J_v}\rho(h)v,
```

where the second equality holds because $`bJ_v\mapsto a^{-1}bJ_v`$ permutes the finite group $`I_1/J_v`$ for each fixed $`aJ_v`$. The same average holds over $`I_1/J'`$ for any open normal subgroup $`J'\le J_v`$ of $`I_1`$, by partitioning each coset of $`J_v`$ into $`[J_v:J']`$ cosets of $`J'`$. For any $`k\in I_1`$, left multiplication by $`kJ_v`$ permutes $`I_1/J_v`$, giving $`\rho(k)Mv=Mv`$, so $`M`$ maps $`V`$ into $`V^{I_1}`$. Since $`I_1(\rho(k)v)=I_1 v`$, the same subgroup $`J_v`$ applies to $`\rho(k)v`$ and right multiplication by $`kJ_v`$ permutes $`I_1/J_v`$, giving $`M\rho(k)v=Mv`$. If $`v\in V^{I_1}`$, every summand equals $`v`$, so $`Mv=v`$. Define operators on $`V`$ by

```math
A=L M\rho(\beta)M,\qquad A^*=L M\rho(\beta^{-1})M.
```

For any $`g\in\mathrm{GL}_N(F)`$ and $`u,v\in V`$, invariance of $`B`$ gives $`B(\rho(g)u,v)=B(\rho(g)u,\rho(g)\rho(g^{-1})v)=B(u,\rho(g^{-1})v)`$. For any $`u,v\in V`$, taking the common open normal subgroup $`J'=J_u\cap J_v`$ of $`I_1`$ and using sesquilinearity (with the rational weight $`|I_1/J'|^{-1}`$ real), invariance of $`B`$, and the inversion bijection $`hJ'\mapsto h^{-1}J'`$ on $`I_1/J'`$ gives

```math
B(Mu,v)=\frac{1}{|I_1/J'|}\sum_{hJ'\in I_1/J'}B(\rho(h)u,v)=\frac{1}{|I_1/J'|}\sum_{hJ'\in I_1/J'}B(u,\rho(h^{-1})v)=B(u,Mv),
```

so $`M`$ is self-adjoint for $`B`$. Since $`L=q^n`$ is real, it follows that $`B(A^*u,v)=B(u,Av)`$ and $`B(Au,v)=B(u,A^*v)`$ for all $`u,v\in V`$.

We next show that $`U`$ agrees with $`A`$ on $`V^{I_1}`$. Put $`H=I_1\cap\beta I_1\beta^{-1}`$. Every left coset of $`I_1`$ inside $`I_1\beta I_1`$ has the form $`h\beta I_1`$ with $`h\in I_1`$, and $`h_1\beta I_1=h_2\beta I_1`$ if and only if $`\beta^{-1}h_2^{-1}h_1\beta\in I_1`$, i.e., $`h_2^{-1}h_1\in H`$; hence $`hH\mapsto h\beta I_1`$ is a bijection from $`I_1/H`$ onto the set of cosets $`gI_1\subseteq I_1\beta I_1`$. Take $`g\in I_1`$ with matrix indices $`0,1,\ldots,n`$. Conjugation by $`\beta^{-1}=\mathrm{diag}(\varpi^{-1},1,\ldots,1)`$ preserves the diagonal entries and the entries $`(i,j)`$ with $`i,j\ge 1`$, multiplies $`g_{i0}`$ ($`i\ge 1`$) by $`\varpi`$ (leaving them in $`\mathfrak m`$), and divides $`g_{0j}`$ ($`1\le j\le n`$) by $`\varpi`$. Since $`\det(\beta^{-1}g\beta)=\det g\in\mathcal O_F^\times`$, the matrix $`\beta^{-1}g\beta`$ has integral inverse whenever all its entries lie in $`\mathcal O_F`$; thus $`\beta^{-1}g\beta\in I_1`$ if and only if $`\varpi^{-1}g_{0j}\in\mathcal O_F`$, equivalently $`g_{0j}\in\mathfrak m`$, for all $`1\le j\le n`$. Let $`k_w=\mathcal O_F/\mathfrak m`$ be the residue field of cardinality $`q`$, and let $`\mathcal U\subseteq\mathrm{GL}_N(k_w)`$ be the group of upper unitriangular matrices. Entrywise reduction modulo $`\mathfrak m`$ is a surjective group homomorphism $`I_1\to\mathcal U`$, since any element of $`\mathcal U`$ lifts to an upper unitriangular matrix over $`\mathcal O_F`$ (which has determinant $`1`$ and hence lies in $`I_1`$). By the characterization above, $`H`$ is the preimage of the subgroup $`\mathcal U'\le\mathcal U`$ defined by the vanishing of the $`n`$ off-diagonal entries in row $`0`$, so

```math
[I_1:H]=[\mathcal U:\mathcal U']=\frac{|\mathcal U|}{|\mathcal U'|}=\frac{q^{\binom N2}}{q^{\binom N2-n}}=q^n=L.
```

In particular, $`I_1\beta I_1`$ decomposes into $`L`$ distinct cosets $`h\beta I_1`$. For $`v\in V^{I_1}`$, the vector $`\rho(g)v`$ depends only on $`gI_1`$, so $`Uv=\sum_{hH\in I_1/H}\rho(h\beta)v`$. For any $`k\in I_1`$, left multiplication by $`k`$ permutes $`I_1/H`$: if $`khH=h'H`$, then $`\beta^{-1}h'^{-1}kh\beta\in I_1`$ fixes $`v`$, giving $`\rho(k)\rho(h\beta)v=\rho(h'\beta)v`$. Reindexing the finite sum yields $`\rho(k)Uv=Uv`$, so $`Uv\in V^{I_1}`$ and hence $`M(Uv)=Uv`$. Applying $`M`$ term-by-term and using $`M\rho(h)=M`$ for $`h\in I_1`$ together with $`Mv=v`$ gives

```math
Uv=M(Uv)=\sum_{hH\in I_1/H}M\rho(h)\rho(\beta)v=[I_1:H]\,M\rho(\beta)v=LM\rho(\beta)Mv=Av.
```

Thus $`U`$ agrees with $`A`$ on $`V^{I_1}`$ and preserves $`V^{I_1}`$, so polynomials in $`U`$ agree there with the corresponding polynomials in $`A`$.

Set $`x_j=T^1_jx`$, using the [partial Hecke operator](../definitions/grh_partial_hecke.md) $`T^1_j`$. This partial Hecke sum restricts the spherical sum to lattices containing the first standard basis vector. The [parahoric invariance of the partial Hecke operator](grh_partial_hecke_mem_level_space.md), the inclusion of $`I_1`$ into the block parahoric, and the reversal of inclusions for fixed spaces give $`Mx_j=x_j`$. Also $`x_0=x`$, and $`t_0=1`$ because the zeroth Hecke operator fixes every spherical vector and $`x\ne 0`$. The spherical set for $`j=N`$ consists of the single coset $`\gamma K`$. Indeed, $`\varpi g^{-1}`$ is integral by the lattice condition, and its determinant has valuation $`N-\mathrm{ord}_w(\det g)=0`$. It is thus invertible over $`\mathcal O_F`$, which gives $`g\mathcal O_F^N=\varpi\mathcal O_F^N`$. This lattice does not contain the first standard basis vector, so $`x_N=0`$. It also follows that $`\rho(\gamma)x=t_Nx`$, with $`t_N\ne 0`$ since $`\rho(\gamma)`$ is invertible.

Apply the [hyperplane count identity for partial Hecke operators](grh_partial_hecke_hyperplane_count.md) at coordinate $`0`$ with output map $`M`$. Its invariance condition follows from $`M\rho(h)=M`$ for $`h\in I_1`$. The exponent from the reversed coordinate is $`n`$, and [the partial Hecke operator at zero equals the full Hecke operator](grh_partial_hecke_zero_eq_hecke_gl.md), which identifies the terms at level $`0`$ with the spherical operators. Since $`Mx_j=x_j`$ and $`Mx=x`$, the count gives

```math
A x_j=q^j(t_{j+1}x-x_{j+1})\qquad(0\le j\le n).
\qquad\text{(1)}
```

For the count giving $`A^*`$, use the representation $`\rho'(g)=\rho(g^{-\mathsf T})`$. Inverse transpose preserves $`K`$, so $`x`$ is fixed by $`K`$ for this representation. Write $`x'_j`$ for the vector $`T^1_jx`$ computed with $`\rho'`$ in place of $`\rho`$, and let $`T'_j`$ be the spherical operators for $`\rho'`$. The cases of the [inverse-transpose duality for partial Hecke operators](grh_partial_hecke_dual.md) with first index $`1`$ and $`0`$, respectively, give

```math
x'_j=\rho(\eta)x_{n-j}\quad(0\le j\le n),\qquad
T'_j x=\rho(\gamma^{-1})T_{N-j}x=\frac{t_{N-j}}{t_N}x\quad(0\le j\le N).
```

Taking $`j=0`$ in the first identity and using $`x'_0=x`$ gives $`x_n=\rho(\eta^{-1})x=t_N\rho(\beta^{-1})x`$. Consequently, if $`z=A^*x`$, then

```math
z=\frac{L}{t_N}x_n,\qquad Az=L^2x,
\qquad\text{(2)}
```

where the second identity uses (1) at $`j=n`$ and $`x_N=0`$.

Apply the [hyperplane count identity](grh_partial_hecke_hyperplane_count.md) at coordinate $`0`$ for $`\rho'`$ with output map $`\psi=M\rho(\eta^{-1})`$. To verify its invariance condition, take a matrix $`g`$ whose off-diagonal entries are confined to row $`0`$ and for which $`g^{-1}\in I_1`$. Then $`g\in I_1`$ and $`\rho'(g^{-1})=\rho(g^{\mathsf T})`$. The matrix $`\eta^{-1}g^{\mathsf T}\eta`$ has the same diagonal as $`g`$, which reduces to ones. Its only possible off-diagonal entries are below the diagonal in column $`0`$, and conjugation multiplies those entries by $`\varpi`$. Thus it is integral, has unit determinant, and reduces to the identity. It belongs to $`I_1`$, so $`\psi\rho'(g^{-1})=\psi`$. In the resulting count, the left side at index $`j`$ is $`A^*x_{n-j}`$, since $`\beta`$ commutes with $`\eta`$ and $`x_{n-j}`$ is fixed by $`I_1`$. On the right side, $`\psi x=t_Nz/L`$ and $`\psi x'_{j+1}=x_{n-j-1}`$ for $`0\le j< n`$. With $`i=n-j`$ the count becomes

```math
A^*x_i=\frac{t_i}{q^i}z-q^{n-i}x_{i-1}\qquad(1\le i\le n).
\qquad\text{(3)}
```

For $`0\le m\le N`$, let $`p_m=P_{q,m,t}`$ be the Hecke polynomial with degree parameter $`m`$ and the same $`q`$ and $`t`$. Put $`\alpha_m=(-1)^m q^{\binom m2}`$ and $`s_m=p_m(A)x`$. The [coefficient formula](grh_coeff_hecke_poly.md) gives $`p_0=1`$ and $`p_{m+1}=Xp_m+\alpha_{m+1}t_{m+1}`$. Using (1) and $`\alpha_{m+1}=-q^m\alpha_m`$ in this recurrence gives $`s_m=\alpha_m x_m`$ by induction. In particular $`P(A)x=0`$. Equation (3) now gives

```math
A^*s_{m+1}=\frac{\alpha_{m+1}t_{m+1}}{q^{m+1}}z+b s_m\qquad(0\le m< N).
\qquad\text{(4)}
```

For $`m< n`$, the coefficient of $`x_m`$ in (4) is $`-\alpha_{m+1}q^{n-m-1}=b\alpha_m`$. For $`m=n`$, the left side is zero because $`s_N=0`$, and the right side is zero by (2) and $`\alpha_N=-L\alpha_n`$.

Fix $`c\in\mathbb C`$. Let $`D_m`$ be the polynomial defined by $`(X-c)D_m=p_m(X)-p_m(c)`$ and put $`v_m=D_m(A)x`$. The polynomial recurrence gives $`D_0=0`$ and $`D_{m+1}=p_m+cD_m`$, hence $`v_{m+1}=s_m+cv_m`$. We claim that

```math
c A^*v_m=\frac{p_m(qc)}{q^m}z+bv_m-A^*s_m\qquad(0\le m\le N).
\qquad\text{(5)}
```

At $`m=0`$ the right side is $`z-A^*x=0`$. If (5) holds at $`m`$, then $`c A^*v_{m+1}=c A^*s_m+c(c A^*v_m)=c p_m(qc)z/q^m+bcv_m`$. Substituting $`p_{m+1}(qc)=qc\,p_m(qc)+\alpha_{m+1}t_{m+1}`$ and $`v_{m+1}=s_m+cv_m`$ into the right side of (5) at $`m+1`$ gives this same expression by (4).

Write $`v_c=v_N`$. Evaluating the divided-difference identity at $`A`$ and using (5) at $`m=N`$ gives

```math
Av_c=cv_c-P(c)x,\qquad c A^*v_c=\frac{P(qc)}{Q}z+bv_c.
\qquad\text{(6)}
```

Suppose $`P(c)=0`$. Apply $`A`$ to the second equality in (6), then pair with $`x`$ in the first slot of $`B`$. The adjoint identities and (2) give $`B(x,AA^*v_c)=B(Az,v_c)=L^2B(x,v_c)`$. Using $`Av_c=cv_c`$, $`Az=L^2x`$, and $`L^2=bQ`$ yields

```math
c(Q-1)B(x,v_c)=P(qc)B(x,x).
\qquad\text{(7)}
```

Pair the same equality in (6) with $`v_c`$ in the second slot. Its left side is $`\bar c B(v_c,Av_c)=|c|^2 B(v_c,v_c)`$. The first term on the right is $`\overline{P(qc)}B(z,v_c)/Q`$, with $`B(z,v_c)=B(x,Av_c)=cB(x,v_c)`$. By (7), this gives

```math
(|c|^2-b)B(v_c,v_c)=\frac{|P(qc)|^2}{Q(Q-1)}B(x,x).
```

If $`P(qc)\ne 0`$, the right side is strictly positive. Since $`B(v_c,v_c)`$ is nonnegative, $`|c|^2>b=q^N/q^2`$, which implies the asserted weak inequality.

Suppose instead that $`P(c)=P(qc)=0`$ and $`c\ne 0`$. Equations (6) and (7) give $`A^*v_c=(b/c)v_c`$ and $`B(x,v_c)=0`$. For every $`j\in\mathbb N`$, the adjoint identity gives $`B(A^jx,v_c)=B(x,(A^*)^jv_c)=(b/c)^jB(x,v_c)=0`$. By sesquilinearity this implies $`B(D_N(A)x,v_c)=B(v_c,v_c)=0`$, so $`v_c=0`$. Thus, whenever such a pair of roots occurs, the polynomial quotient of $`P`$ by $`X-c`$ annihilates $`x`$ under evaluation at $`A`$.

Now assume the factorization in the second assertion and put $`a_i=d^{-1}q^i`$ for $`0\le i\le k`$. These numbers are nonzero and pairwise distinct since $`d\ne 0`$ and $`q>1`$. Substituting $`dX`$ for $`X`$ in the factorization shows that each $`a_i`$ is a root of $`P`$ and that $`qa_i=a_{i+1}`$ is also a root for $`i< k`$. For $`0\le\ell\le k`$, define $`H_\ell`$ by $`P=\bigl(\prod_{i<\ell}(X-a_i)\bigr)H_\ell`$. We prove $`H_\ell(A)x=0`$ by induction, starting with $`H_0=P`$. If $`\ell< k`$ and $`H_\ell(A)x=0`$, then $`u=H_{\ell+1}(A)x`$ satisfies $`(A-a_\ell)u=0`$. The quotient of $`P`$ by $`X-a_\ell`$ annihilates $`x`$ by the preceding paragraph. Evaluating that quotient as $`\bigl(\prod_{i<\ell}(X-a_i)\bigr)H_{\ell+1}`$ gives $`\bigl(\prod_{i<\ell}(a_\ell-a_i)\bigr)u=0`$. The scalar is nonzero, including the empty product at $`\ell=0`$, so $`u=0`$. At the end $`H_k(X)=d^k(dX-q^k)S(dX)`$. Since $`S\mid R`$ and $`d^k\ne 0`$, the polynomial $`G(X)=(dX-q^k)R(dX)`$ is a multiple of $`H_k`$ and satisfies $`G(A)x=0`$.

The cyclic subspace $`\mathcal C=\{F(A)x:F\in\mathbb C[X]\}`$ is the span of $`x_0,\ldots,x_n`$. Indeed, $`x_j=\alpha_j^{-1}p_j(A)x`$ for $`0\le j\le n`$, and (1) shows that this span contains $`x`$ and is stable under $`A`$. Equations (2) and (3) show it is also stable under $`A^*`$. Since $`G(A)`$ commutes with all polynomials in $`A`$ and kills $`x`$, it kills $`\mathcal C`$. Let $`\overline G`$ denote coefficientwise conjugation. Repeated application of the adjoint identity gives $`B(\overline G(A^*)u,v)=B(u,G(A)v)`$ for all $`u,v\in V`$. The vector $`u_0=\overline G(A^*)x`$ belongs to $`\mathcal C`$, so $`B(u_0,u_0)=B(x,G(A)u_0)=0`$. Positive definiteness gives $`u_0=0`$. Finally, for $`y\in V^{I_1}`$, the agreement of $`U`$ and $`A`$ on that space gives $`B(x,G(U)y)=B(x,G(A)y)=B(u_0,y)=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Tadic/ChainLemma.lean#L79-L159)

```lean
/-- Chain lemma. Let x ≠ 0 be a spherical eigenvector with Hecke polynomial P in a smooth
unitary representation of GL_N(E_w), U the operator of diag(ϖ,1,…,1). A root c with P(qc) ≠
0 has |c|² ≥ q^(N−2); if P = ∏_{i≤k}(X − cq^i)·R, c ≠ 0, then x ⊥ (U − cq^k)R(U)y for
pro-p-Iwahori-fixed y.

Known result: Satake parameters of unitary unramified representations of GL_n come in strings. -/
lemma chain_lemma {ϖ} (hϖ : v ϖ.1 = .exp (-1)) : (∀ c, P.IsRoot c → ¬P.IsRoot (w.q * c) →
  w.q ^ N / w.q ^ 2 ≤ ‖c‖ ^ 2) ∧ ∀ d ≠ 0, ∀ k R, HasRootString P R w.q d⁻¹ (k + 1) →
  ∀ y ∈ levelSpace ρ.ρ proIwahori, B x (aeval (heckeCoset ρ.ρ proIwahori (diagGL (mulSingle 0 ϖ)))
  (((X - C (w.q ^ k : ℂ)) * R).comp (C d * X)) y) = 0 := by
  cases' N with n; nomatch ‹NeZero 0›
  -- the adjoint of `G(U)`
  have A {U U' : End ℂ ρ} (S : Set ρ) (a : ∀ y ∈ S, U y ∈ S ∧ ∀ x, B (U' x) y = B x (U y)) ⦃G
      x⦄ : ∀ y ∈ S, B (aeval U' (.map (starRingEnd ℂ) G) x) y = B x (aeval U G y) := by
    induction G using recOnHorner <;> simp_all [mul_comm]
  have S j := compactMean_eq_self (partialHecke ρ.ρ 1 j x)
    (levelSpace_anti proIwahori_le_blockParahoric (partialHecke_mem_levelSpace hx))
  -- the dual count is the same count for the dual lattices
  let y (a : Fin n.succ) := ite (a = 0) 1 ϖ⁻¹
  have h : x ∈ levelSpace (ρ.ρ.comp invTransposeGL.toMonoidHom) (Kw ..) := by simp_all
  have R i (e : i < n) := by simpa (disch := omega) only [Fin.val_zero, partialHecke_dual hϖ hx
                               i.succ, partialHecke_dual hϖ hx i] using
    partialHecke_hyperplane_count hϖ h 0 (ψ := compactMean ρ.ρ _ * ρ (diagGL y⁻¹)) (fun k o hk z ↦
    .trans (by simp) (compactMean_apply (mem_proIwahori_iff_blockParahoric.2
    (conj_monomial_mem_blockParahoric y 1 _ (d := 0) ⟨⟨(invTransposeGL_mem_intGL _).2 hk.1, nofun⟩,
    (inv_mem hk).2.2⟩ (by simp [y, invTransposeGL, transposeGL, Fin.forall_fin_succ, hϖ]; clear * -
                            o; grind))) _)) (n - i.succ)
  -- `U` and its adjoint `U'`, with the count and its dual read on them
  let u g := (w.q : ℂ) ^ n • (compactMean ρ.ρ proIwahori * ρ g * compactMean ρ.ρ proIwahori)
  have G g {y} (h : _ = y) : u g y = _ := congr((_ : ℂ) • compactMean _ _ (ρ _ $h))
  have I g x y : B (u g⁻¹ x) y =
    B x (u g y) := by simp [u, hB.adjoint_eq_inv, hB.compactMean_adjoint]
  obtain ⟨t0, s, hq, h1, D⟩ := ht 0 ▸ heckeGL_zero hx, S 0, (by simp : (1 : ℂ) < w.q),
    partialHecke_hyperplane_count hϖ hx 0 fun _ _ ↦ compactMean_apply,
    partialHecke_zero_right h ▸ partialHecke_dual hϖ hx _ n.succ.zero_add
  have L := congr(ρ (diagGL y⁻¹) $(D.symm.trans
    (partialHecke_zero_right h ▸ partialHecke_dual hϖ hx n (add_comm ..))))
  set β := diagGL (mulSingle (0 : Fin n.succ) ϖ)
  simp [partialHecke_zero_right hx, ht, S, partialHecke_zero_eq_heckeGL, y,
    (by simp [β, y, Units.ext_iff, diagGL, invTransposeGL, transposeGL,
    -Matrix.coe_units_inv, Fin.forall_fin_succ] : diagGL (fun _ ↦ ϖ⁻¹) = diagGL y * β⁻¹ ∧
    invTransposeGL β = diagGL y * β⁻¹ * diagGL y⁻¹)] at s L D h1 R
  obtain ⟨tn, adj, J, Q, Z, L', K⟩ := left_ne_zero_of_smul (h0 ∘ D.trans), I β, I β⁻¹, one_lt_pow₀
    hq n.succ_ne_zero, by simpa [← L] using (h1 n).symm, G β⁻¹ s,
    @A (heckeCoset ρ.ρ proIwahori β) (u β⁻¹)
    (levelSpace ρ.ρ proIwahori) (by simp +contextual [↓I, u, β, heckeCoset_mulSingle_zero_eq hϖ])
  simp [← G, S, (eq_inv_smul_iff₀ tn).2 L] at R h1 L'
  generalize u β = U, u β⁻¹ = U' at *; clear! u h D; let p := (heckePoly w.q · t)
  have a m : (p m).aeval U x = ((-1) ^ m * w.q ^ m.choose 2 : ℂ) • partialHecke ρ.ρ 1 m x ∧ ∀ c,
    m - 1 ≤ n → ∃ D, (X - C c) * D = p m - C ((p m).eval c) ∧ c • U' (aeval U D x) = ((p m).eval
    (w.q * c) / w.q ^ m) • U' x + (w.q ^ n / w.q : ℂ) • aeval U D x - U' (aeval U (p m) x) := by
    induction' m with m a; simpa [p, heckePoly, partialHecke_zero_right hx]
    rw [(by ext ⟨⟩ <;> simp [p, coeff_one] : p m.succ = X * p m + coeff (p m.succ) 0 • 1),
      coeff_heckePoly]
    use by simp [*, Nat.choose]; module, fun c (h : m ≤ n) ↦ (a.2 c (by omega)).elim fun D b ↦
      ⟨c • D + p m, by simp [smul_eq_C_mul]; linear_combination C c * b.1, ?_⟩
    obtain ⟨⟨⟩⟩ := h.eq_or_lt <;> simp [*, Nat.choose, pow_sub₀] <;> match_scalars <;> field
  choose hP D f d using by simpa [p, ← e, Z] using a n.succ
  -- a polynomial in `U` that kills `x` kills its cyclic module, which `U'` keeps
  have M {y} {V F : ℂ[X]} (N : V.aeval U x = 0) : ∀ j ≤ n, B y (V.aeval U (F.aeval U' (partialHecke
    ρ.ρ 1 j x))) = 0 := have m j := by simpa [*] using congr(aeval U $(mul_comm V (p j)) x)
    by induction F using recOnHorner <;> rintro ⟨⟩ <;> simp +contextual [*, le_of_lt,
                congr(U' $(partialHecke_zero_right hx)).trans L']
  have u c := congr(aeval U $(f c) x); simp [hP, sub_eq_iff_eq_add] at d u
  have k c := by simpa [← adj, L', Z, h1, field, u, ← J, tn] using congr(B x (U $(d c)))
  use fun c h o ↦ have g := congr(B $(d c) (aeval U (D c) x)); real_le_real.1 (sub_pos.1
    (pos_of_mul_pos_left ((hB.1 _ (smul_ne_zero o h0)).trans_eq (by
      simp [adj, u, ← mul_conj', field] at g h ⊢; clear * - g h k s Q;
      grind)) (mul_nonneg (sub_pos.2
      (lt_mul_self Q)).le ((em' _).elim (hB.1 (aeval U (D c) x) · |>.le) (by simp [·]))))).le
  -- if `c` and `q c` are roots, `(P / (X - c))(U) x` is zero, so these roots cancel
  have Y c F (E : (X - C c) * F = P) (r : P.IsRoot (w.q * c)) (o : c ≠ 0) : aeval U F x = 0 := by
    cases (by simpa [← E, X_ne_C] using f c); simp [f] at E r
    refine by_contra (hB.1 _ · |>.ne' ((recOnHorner · ?_ ?_ ?_ : ∀ G, B (aeval U G x) _ = 0)
      _)) <;> simp +contextual [J, r, ← X_mul, (eq_inv_smul_iff₀ o).2 (d c)]
    clear * - k E r s o Q; grind [Q.ne']
  rintro c hc l _ ⟨W, h, F, rfl⟩ y m
  replace h := (funext (by simp [hc]) : P = _).trans (congrArg (Polynomial.comp · (C c * X)) h)
  rw [← mul_assoc, mul_comm, ← partialHecke_zero_right hx, ← K y m,
    Not.imp_symm (hB.1 _) ((A ⊤ (by tauto) _ ⟨⟩).trans (M ?_ 0 bot_le)).not_gt, B.map_zero₂]
  induction' l with l ih generalizing W F; simp [by simpa [h] using hP]
  rw [prod_range_succ, mul_assoc] at h; set V := _ * W
  specialize Y (w.q ^ l / c) (c • (_ * V).comp (C c * X)) (.symm (funext (by
    simp [h, field, prod_range_succ]))) (by simp [h, V, field, pow_succ])
  simp [by simpa [hc, eval_prod, prod_eq_zero_iff, End.aeval_apply_of_mem_apply_eq_smul (by
    simpa [← eq_inv_smul_iff₀ hc, smul_smul, -map_pow] using ih _ 1 h),
    (pow_right_strictMono₀ hq).injective.eq_iff] using Y]
```
