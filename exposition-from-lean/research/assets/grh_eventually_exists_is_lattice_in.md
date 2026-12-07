---
type: lemma
title: "Eventual existence of an integral form for a continuous representation of a compact group"
status: draft
source:
  kind: note
depends_on: [lib_compact_rep_finite_extension_lattice, grh_norm_p_eq_inv]
uses_definitions: [grh_coeff_ring, grh_int_qp_bar, grh_is_lattice_in]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "eventually_exists_isLatticeIn"
  module: "Lib.General.NumberTheory.StableLattice"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/StableLattice.lean"
  lines: "88-110"
  statement_hash: "c161439fe5c8"
  proof_hash: "8a8d4249c3f9"
---

## Statement

Let $`\ell`$ be a prime, let $`n`$ be a finite indexing set, and let $`G`$ be a compact topological group. Put $`F=\overline{\mathbb Q_\ell}`$, equipped with its $`\ell`$-adic norm and topology. Let

```math
r:G\longrightarrow \mathrm{GL}_n(F)
```

be a continuous group homomorphism. Let $`\mathrm{Coef}_\ell`$ be the collection of subrings

```math
O_K=\{x\in K:\|x\|\leq 1\},
```

where $`K`$ ranges over the finite Galois intermediate extensions of $`F/\mathbb Q_\ell`$, ordered by inclusion.

For all sufficiently large $`O\in\mathrm{Coef}_\ell`$, there exists a monoid homomorphism $`u:G\to\mathrm{Mat}_{n\times n}(O)`$ for which there exists $`P\in\mathrm{GL}_n(F)`$ such that, for every $`g\in G`$,

```math
P^{-1}r(g)P=\iota_O(u(g)),
```

where $`\iota_O`$ applies the inclusion $`O\hookrightarrow F`$ entrywise. Explicitly, there exists $`O_0\in\mathrm{Coef}_\ell`$ such that for every $`O\supseteq O_0`$ there exist such $`u`$ and $`P`$. No continuity condition on $`u`$ is part of the conclusion, and $`n`$ may be empty.

## Proof

If $`n`$ is empty, the unique $`n\times n`$ matrix over any ring is the identity $`I_\varnothing`$. Take $`K_0=\mathbb Q_\ell`$, a finite Galois intermediate extension of $`F/\mathbb Q_\ell`$, and put $`O_0=\{x\in\mathbb Q_\ell:\|x\|\le 1\}\in\mathrm{Coef}_\ell`$. For every $`O\in\mathrm{Coef}_\ell`$ with $`O\supseteq O_0`$, take $`P=I_\varnothing\in\mathrm{GL}_n(F)`$ and the monoid homomorphism $`u:G\to\mathrm{Mat}_{n\times n}(O)`$ given by $`u(g)=I_\varnothing`$. Then $`P^{-1}r(g)P=I_\varnothing=\iota_O(u(g))`$ for every $`g\in G`$. Assume henceforth that $`n`$ is nonempty.

*The compact Hausdorff image.*
The field $`F=\overline{\mathbb Q_\ell}`$ carries the multiplicative ultrametric absolute value extending that of $`\mathbb Q_\ell`$, with $`\|\ell\|=\ell^{-1}`$ ([Definition A.225](../definitions/grh_int_qp_bar.md) and [Lemma A.13](grh_norm_p_eq_inv.md)). The field $`\mathbb Q_\ell`$ has characteristic zero, is complete for this absolute value, and contains $`\mathbb Q`$ as a dense subfield. For every $`q\in\mathbb Q^\times`$, we have $`\|q\|\in\ell^{\mathbb Z}`$. For $`x\in\mathbb Q_\ell^\times`$, choose $`q\in\mathbb Q`$ with $`\|x-q\|<\|x\|`$. The ultrametric inequality gives $`\|x\|=\|q\|\in\ell^{\mathbb Z}`$. The powers of $`\ell`$ realize every value in $`\ell^{\mathbb Z}`$, so $`\|\mathbb Q_\ell^\times\|=\ell^{\mathbb Z}`$.

Give $`F`$ the metric topology from $`d(x,y)=\|x-y\|`$ and $`\mathrm{Mat}_{n\times n}(F)\cong F^{n\times n}`$ the product topology, which is Hausdorff. On $`\mathrm{GL}_n(F)`$ the matrix subspace topology and the group-of-units topology from $`A\mapsto(A,A^{-1})\in\mathrm{Mat}_{n\times n}(F)^2`$ agree. Indeed, the determinant is polynomial and therefore continuous, and $`A\mapsto(\det A)^{-1}\mathrm{adj}(A)`$ is continuous on $`\{\det\ne 0\}`$. Thus $`\mathrm{GL}_n(F)`$ is a Hausdorff topological group and its entry maps $`A\mapsto A_{ij}`$ are continuous. Since $`G`$ is compact and $`r`$ is a continuous group homomorphism, $`H:=r(G)`$ with the subspace topology is a compact Hausdorff topological group. It is nonempty because $`I_n=r(1_G)\in H`$.

*Norm equivalence on finite-dimensional subspaces.*
Let $`V\subseteq F`$ have $`\mathbb Q_\ell`$-basis $`v_1,\dots,v_d`$ with $`d\ge 1`$. Let $`\|\cdot\|':V\to\mathbb R_{\ge 0}`$ satisfy $`\|x\|'=0`$ exactly when $`x=0`$, $`\|cx\|'=\|c\|\|x\|'`$ for $`c\in\mathbb Q_\ell`$ and $`x\in V`$, and $`\|x+y\|'\le\|x\|'+\|y\|'`$ for $`x,y\in V`$. We show that $`(V,\|\cdot\|')`$ is complete and that there are $`c_1,c_2>0`$ such that

```math
c_1\max_{1\le i\le d}\|a_i\|
\le \left\|\sum_{i=1}^d a_i v_i\right\|'
\le c_2\max_{1\le i\le d}\|a_i\|
\qquad(a_1,\dots,a_d\in\mathbb Q_\ell).
```

For the upper bound, take $`c_2=\sum_{i=1}^d\|v_i\|'>0`$. The triangle inequality gives

```math
\left\|\sum_{i=1}^d a_i v_i\right\|'
\le\sum_{i=1}^d\|a_i\|\|v_i\|'
\le c_2\max_{1\le i\le d}\|a_i\|.
```

For the lower bound and completeness, induct on $`d`$. If $`d=1`$, the identity $`\|a_1v_1\|'=\|a_1\|\|v_1\|'`$ gives $`c_1=\|v_1\|'>0`$ and completeness follows from that of $`\mathbb Q_\ell`$. For $`d\ge 2`$, let $`W=\mathrm{span}_{\mathbb Q_\ell}(v_1,\dots,v_{d-1})`$. By induction, $`(W,\|\cdot\|')`$ is complete and there is $`c_W>0`$ such that $`c_W\max_{1\le i<d}\|a_i\|\le\|\sum_{i=1}^{d-1}a_i v_i\|'`$. Put $`\delta=\inf_{w\in W}\|v_d-w\|'`$. If $`\delta=0`$, there is a sequence $`(w_m)_{m\ge 1}`$ in $`W`$ with $`\|v_d-w_m\|'\to 0`$. The triangle inequality makes $`(w_m)`$ Cauchy in $`W`$, so it converges to some $`w\in W`$. Then $`\|v_d-w\|'\le\|v_d-w_m\|'+\|w_m-w\|'\to 0`$, hence $`v_d=w\in W`$, contradicting linear independence. Therefore $`\delta>0`$.

For $`w=\sum_{i=1}^{d-1}a_i v_i\in W`$ and $`a_d\ne 0`$, we have

```math
\|w+a_d v_d\|'=\|a_d\|\,\|v_d-(-a_d^{-1}w)\|'\ge\delta\|a_d\|.
```

It follows that $`\|a_d\|\le\delta^{-1}\|w+a_d v_d\|'`$, which holds also for $`a_d=0`$. Moreover,

```math
\|w\|'\le \|w+a_d v_d\|'+\|a_d\|\|v_d\|'
\le (1+\delta^{-1}\|v_d\|')\|w+a_d v_d\|'.
```

Using the lower bound on $`W`$, we obtain

```math
\max_{1\le i\le d}\|a_i\|
\le \max\bigl(\delta^{-1},c_W^{-1}(1+\delta^{-1}\|v_d\|')\bigr)
 \|w+a_d v_d\|'.
```

Therefore every Cauchy sequence in $`(V,\|\cdot\|')`$ is Cauchy in each coordinate over $`\mathbb Q_\ell`$. Those coordinates converge in $`\mathbb Q_\ell`$, and the upper bound gives convergence in $`(V,\|\cdot\|')`$.

We use two consequences.
- *Closedness.* If $`K'/\mathbb Q_\ell`$ is a finite extension in $`F`$, the norm equivalence with $`V=K'`$ and $`\|\cdot\|'=\|\cdot\|`$ gives completeness of $`K'`$. Every point of the closure of $`K'`$ in the metric space $`F`$ is the limit of a sequence in $`K'`$. That sequence is Cauchy in $`K'`$ and has a limit there, so uniqueness of limits gives closedness of $`K'`$ in $`F`$. It follows from entrywise continuity that

  $`\displaystyle \mathrm{Mat}_{n\times n}(K') =\bigcap_{i,j\in n}\{A\in\mathrm{Mat}_{n\times n}(F):A_{ij}\in K'\}`$

  is closed in $`\mathrm{Mat}_{n\times n}(F)`$. For $`A\in\mathrm{GL}_n(F)\cap\mathrm{Mat}_{n\times n}(K')`$, we have $`\det A\in(K')^\times`$ and $`A^{-1}=(\det A)^{-1}\mathrm{adj}(A)\in\mathrm{Mat}_{n\times n}(K')`$. Thus $`\mathrm{GL}_n(K')=\mathrm{GL}_n(F)\cap\mathrm{Mat}_{n\times n}(K')`$, and $`H_{K'}:=H\cap\mathrm{GL}_n(K')=H\cap\mathrm{Mat}_{n\times n}(K')`$ is a closed subgroup of $`H`$.
- *Isometry of automorphisms.* If $`M/\mathbb Q_\ell`$ is finite in $`F`$ and $`\sigma\in\mathrm{Aut}(M/\mathbb Q_\ell)`$, both $`\|\cdot\|`$ and $`\|\sigma(\cdot)\|`$ satisfy the norm conditions on $`M`$. They are equivalent to the maximum of the coordinate norms and hence to each other. Thus for some $`C_1,C_2>0`$, we have $`C_1\|y\|\le\|\sigma(y)\|\le C_2\|y\|`$ for all $`y\in M`$. Apply this with $`y=x^k`$ for $`x\in M`$ and $`k\ge 1`$. By multiplicativity,

  $`\displaystyle C_1^{1/k}\|x\|\le\|\sigma(x)\|\le C_2^{1/k}\|x\|.`$

  Letting $`k\to\infty`$ gives $`\|\sigma(x)\|=\|x\|`$ for all $`x\in M`$.

*A countable closed cover.*
Let $`K'/\mathbb Q_\ell`$ be finite in $`F`$, of degree $`d=[K':\mathbb Q_\ell]`$. For $`d=1`$, we have $`K'=\mathbb Q_\ell(0)`$ with $`0\in\mathbb Q`$. Suppose $`d\ge 2`$. Since $`\mathbb Q_\ell`$ has characteristic zero, $`K'/\mathbb Q_\ell`$ is separable. The primitive element theorem (Milne, *Fields and Galois Theory*, Theorem 5.1) gives $`\alpha\in F`$ with $`K'=\mathbb Q_\ell(\alpha)`$. Let $`f(T)=T^d+\sum_{k=0}^{d-1}a_k T^k\in\mathbb Q_\ell[T]`$ be its minimal polynomial. Irreducibility in characteristic zero gives $`d`$ distinct roots $`\alpha=\alpha_1,\alpha_2,\dots,\alpha_d`$ in $`F`$. Put $`\delta=\min_{2\le j\le d}\|\alpha-\alpha_j\|>0`$.

By density, choose $`b_k\in\mathbb Q`$ with $`\|b_k-a_k\|<\delta^d/(1+\|\alpha\|^k)`$ for $`0\le k<d`$, and set $`g(T)=T^d+\sum_{k=0}^{d-1}b_k T^k\in\mathbb Q[T]`$. Since $`f(\alpha)=0`$, the ultrametric inequality gives

```math
\|g(\alpha)\|=\|g(\alpha)-f(\alpha)\|
=\left\|\sum_{k=0}^{d-1}(b_k-a_k)\alpha^k\right\|
\le\max_{0\le k<d}\bigl(\|b_k-a_k\|\,\|\alpha\|^k\bigr)<\delta^d.
```

Factor $`g(T)=\prod_{i=1}^d(T-\beta_i)`$ in $`F[T]`$. Then $`\prod_{i=1}^d\|\alpha-\beta_i\|=\|g(\alpha)\|<\delta^d`$, so some root $`\beta`$ of $`g`$ satisfies $`\|\alpha-\beta\|<\delta`$. Put $`E=\mathbb Q_\ell(\beta)`$ and $`M=E(\alpha_1,\dots,\alpha_d)`$ inside $`F`$. The bound on the degree of the splitting field of $`f`$ over $`E`$ and the tower law (Milne, Propositions 2.7 and 1.20) give

```math
[M:\mathbb Q_\ell]=[M:E][E:\mathbb Q_\ell]\le d!\,d<\infty.
```

Let $`h\in E[T]`$ be the minimal polynomial of $`\alpha`$ over $`E`$. Since $`h\mid f`$ in $`E[T]`$, every root $`\alpha'`$ of $`h`$ in $`F`$ lies in $`\{\alpha_1,\dots,\alpha_d\}`$. For each such root there is a unique $`E`$-isomorphism $`\tau_0:E(\alpha)\xrightarrow{\sim}E(\alpha')`$ taking $`\alpha`$ to $`\alpha'`$. View $`M`$ as an extension of $`E(\alpha)`$ via $`E(\alpha)\xrightarrow{\tau_0}E(\alpha')\hookrightarrow M`$. The polynomial $`f`$ splits in $`M`$, and $`M`$ is generated over $`E(\alpha)`$ by the roots of $`f`$. The extension theorem for embeddings into a splitting field (Milne, Proposition 2.12) therefore extends $`\tau_0`$ to a field homomorphism $`\sigma:M\to M`$. As an injective $`E`$-linear endomorphism of a finite-dimensional $`E`$-vector space, $`\sigma`$ is an automorphism over $`E`$, hence over $`\mathbb Q_\ell`$. It takes $`\alpha`$ to $`\alpha'`$ and fixes $`\beta`$.

By the isometry of automorphisms proved above, $`\|\alpha'-\beta\|=\|\sigma(\alpha-\beta)\|=\|\alpha-\beta\|<\delta`$. Thus

```math
\|\alpha'-\alpha\|\le\max\bigl(\|\alpha'-\beta\|,\|\beta-\alpha\|\bigr)<\delta.
```

The definition of $`\delta`$ forces $`\alpha'=\alpha`$. Since $`h\mid f`$ has simple roots, $`h(T)=T-\alpha`$ lies in $`E[T]`$, so $`\alpha\in E=\mathbb Q_\ell(\beta)`$. This gives $`K'=\mathbb Q_\ell(\alpha)\subseteq\mathbb Q_\ell(\beta)`$. Comparing degrees, $`[\mathbb Q_\ell(\beta):\mathbb Q_\ell]\le\deg g=d=[K':\mathbb Q_\ell]`$, so $`K'=\mathbb Q_\ell(\beta)`$.

The set $`\mathcal R`$ of elements of $`F`$ algebraic over $`\mathbb Q`$ is countable because $`\mathbb Q[T]`$ is countable and each nonzero polynomial has finitely many roots (as in Milne, Proposition 1.33). Every finite extension of $`\mathbb Q_\ell`$ in $`F`$ is $`\mathbb Q_\ell(\beta)`$ for some $`\beta\in\mathcal R`$, so the collection $`\mathcal K`$ of these extensions is countable. For each $`A\in H`$, its finitely many entries are algebraic over $`\mathbb Q_\ell`$. Thus $`K_A=\mathbb Q_\ell(\{A_{ij}:i,j\in n\})\in\mathcal K`$ and $`A\in H_{K_A}`$. Consequently

```math
H=\bigcup_{K'\in\mathcal K} H_{K'}
```

is a countable union of closed subgroups.

*A common finite field of definition.*
Since $`\mathcal K`$ is countable and contains $`\mathbb Q_\ell`$, choose a surjection $`m\mapsto K_m`$ from $`\mathbb N_{\ge 1}`$ onto $`\mathcal K`$. Suppose all the $`H_{K_m}`$ have empty interior in $`H`$. Each $`U_m:=H\setminus H_{K_m}`$ is then open and dense in $`H`$. Put $`V_0=H`$. Given a nonempty open set $`V_{m-1}\subseteq H`$, the intersection $`V_{m-1}\cap U_m`$ is nonempty and open. Choose $`x_m`$ in it and let $`Z_m=H\setminus(V_{m-1}\cap U_m)`$, a closed and hence compact subset of $`H`$ with $`x_m\notin Z_m`$. If $`Z_m=\varnothing`$, put $`V_m=H`$ and $`W_m=\varnothing`$. Otherwise, for each $`y\in Z_m`$, choose disjoint open neighborhoods $`A_y`$ of $`x_m`$ and $`B_y`$ of $`y`$ in $`H`$, using Hausdorffness. Extract a finite subcover $`B_{y_1},\dots,B_{y_s}`$ of $`Z_m`$ and take $`V_m=\bigcap_{j=1}^s A_{y_j}`$ and $`W_m=\bigcup_{j=1}^s B_{y_j}`$. In either case $`V_m`$ is a nonempty open neighborhood of $`x_m`$ disjoint from the open set $`W_m\supseteq Z_m`$, so

```math
\overline{V_m}\subseteq H\setminus W_m\subseteq H\setminus Z_m
=V_{m-1}\cap U_m.
```

The sets $`\overline{V_m}`$ for $`m\ge 1`$ are nonempty, closed, and decreasing. Compactness of $`H`$ gives a point in their intersection. That point lies in every $`U_m`$, contradicting $`H=\bigcup_{m\ge 1}H_{K_m}`$.

Choose $`m_0\ge 1`$ such that $`H_{K_{m_0}}`$ contains a nonempty open subset $`U`$ of $`H`$, and fix $`w_0\in U`$. For $`h\in H_{K_{m_0}}`$, left multiplication by $`hw_0^{-1}`$ is a homeomorphism of $`H`$. Hence $`hw_0^{-1}U`$ is an open neighborhood of $`h`$ contained in the subgroup $`H_{K_{m_0}}`$. Thus $`H_{K_{m_0}}`$ is open. Its left cosets form a pairwise disjoint open cover of $`H`$, so by compactness there are finitely many representatives $`h_1,\dots,h_t\in H`$ with

```math
H=\bigsqcup_{q=1}^t h_q H_{K_{m_0}}.
```

Let $`K\subseteq F`$ be generated over $`K_{m_0}`$ by the finitely many entries $`(h_q)_{ij}`$ for $`1\le q\le t`$ and $`i,j\in n`$. These entries are algebraic over $`\mathbb Q_\ell`$, and $`K_{m_0}/\mathbb Q_\ell`$ is finite, so by repeated application of the tower law (Milne, Proposition 1.20), $`K/\mathbb Q_\ell`$ is finite. Since $`H_{K_{m_0}}\subseteq\mathrm{GL}_n(K_{m_0})\subseteq\mathrm{GL}_n(K)`$ and each $`h_q`$ belongs to $`\mathrm{GL}_n(K)`$, the coset decomposition gives $`H\subseteq\mathrm{GL}_n(K)`$. Thus $`r(g)\in\mathrm{GL}_n(K)`$ for every $`g\in G`$.

*An invariant lattice.*
Put $`\mathcal O_K=\{x\in K:\|x\|\le 1\}`$. It is a subring of $`K`$ since $`\|0\|=0`$, $`\|1\|=1`$, and the absolute value is multiplicative and ultrametric. To show that $`\mathcal O_K`$ is a principal ideal domain, let $`d_K=[K:\mathbb Q_\ell]`$ and take $`x\in K^\times`$. Its minimal polynomial $`p(T)=T^s+c_{s-1}T^{s-1}+\dots+c_0`$ over $`\mathbb Q_\ell`$ has $`c_0\in\mathbb Q_\ell^\times`$ and degree $`s=[\mathbb Q_\ell(x):\mathbb Q_\ell]`$ dividing $`d_K`$ by the tower law (Milne, Proposition 1.20). Its splitting field $`N\subseteq F`$ is finite over $`\mathbb Q_\ell`$ (Milne, Proposition 2.7). Write $`x=x_1,\dots,x_s`$ for the roots in $`N`$. For each $`j`$, the $`\mathbb Q_\ell`$-isomorphism $`\mathbb Q_\ell(x)\xrightarrow{\sim}\mathbb Q_\ell(x_j)`$ taking $`x`$ to $`x_j`$ extends to $`\sigma_j\in\mathrm{Aut}(N/\mathbb Q_\ell)`$ by the splitting field extension theorem (Milne, Proposition 2.12 and Corollary 2.13), viewing $`N`$ over $`\mathbb Q_\ell(x)`$ via this isomorphism followed by the inclusion in $`N`$. By the isometry of automorphisms, $`\|x_j\|=\|\sigma_j(x)\|=\|x\|`$. Taking norms of $`(-1)^s c_0=\prod_{j=1}^s x_j`$ gives $`\|x\|^s=\|c_0\|\in\ell^{\mathbb Z}`$. Thus

```math
\|x\|\in\ell^{\frac{1}{s}\mathbb Z}\subseteq\ell^{\frac{1}{d_K}\mathbb Z}.
```

The group $`\|K^\times\|`$ is a subgroup of the cyclic group $`\ell^{\frac{1}{d_K}\mathbb Z}`$ and contains $`\|\ell\|=\ell^{-1}<1`$. Hence $`\|K^\times\|=q^{\mathbb Z}`$ for a unique $`q\in(0,1)`$. For a nonzero ideal $`I\subseteq\mathcal O_K`$, the nonempty set of norms of its nonzero elements is contained in $`\{q^k:k\in\mathbb N\}`$ and attains its maximum at some $`a\in I\setminus\{0\}`$. For each $`b\in I`$ we then have $`\|b/a\|\le 1`$, so $`b=(b/a)a\in a\mathcal O_K`$. The reverse inclusion follows from $`a\in I`$. Hence $`I=a\mathcal O_K`$, and $`\mathcal O_K`$ is a principal ideal domain.

Let $`(e_i)_{i\in n}`$ be the standard basis of $`K^n`$. Put $`\Lambda_0=\bigoplus_{i\in n}\mathcal O_K e_i=\mathcal O_K^n`$, and let $`\Lambda`$ be the $`\mathcal O_K`$-submodule of $`K^n`$ spanned by $`\{r(g)e_i:g\in G,\ i\in n\}`$. We have $`\Lambda_0=r(1_G)(\Lambda_0)\subseteq\Lambda`$. For $`g_0\in G`$, the $`K`$-linear map $`r(g_0)`$ sends each generator $`r(g)e_i`$ to $`r(g_0g)e_i\in\Lambda`$. Thus $`r(g_0)(\Lambda)\subseteq\Lambda`$.

For each $`i,j\in n`$, the function $`g\mapsto\|r(g)_{ij}\|`$ is continuous, so compactness of $`G`$ gives boundedness. Since $`n`$ is finite, there is $`C>0`$ such that $`\|r(g)_{ij}\|\le C`$ for every $`g\in G`$ and $`i,j\in n`$. Choose $`N_0\in\mathbb N`$ with $`\ell^{N_0}\ge C`$. For $`g\in G`$ and $`v=\sum_{j\in n}c_j e_j\in\Lambda_0`$, the coefficients satisfy $`\|c_j\|\le 1`$. For every $`i\in n`$, the ultrametric inequality gives

```math
\|(r(g)v)_i\|
=\left\|\sum_{j\in n}r(g)_{ij}c_j\right\|
\le\max_{j\in n}\bigl(\|r(g)_{ij}\|\,\|c_j\|\bigr)
\le C\le\ell^{N_0}.
```

Since $`\|\ell\|=\ell^{-1}`$, we have $`\|\ell^{N_0}(r(g)v)_i\|=\ell^{-N_0}\|(r(g)v)_i\|\le 1`$ for every $`i`$. Therefore $`\ell^{N_0}(r(g)v)_i\in\mathcal O_K`$ and $`r(g)v\in\ell^{-N_0}\Lambda_0`$. As $`\ell^{-N_0}\Lambda_0`$ is an $`\mathcal O_K`$-submodule, this gives $`\Lambda_0\subseteq\Lambda\subseteq\ell^{-N_0}\Lambda_0`$.

The module $`\ell^{-N_0}\Lambda_0=\bigoplus_{i\in n}\mathcal O_K(\ell^{-N_0}e_i)`$ is free of rank $`|n|`$. Every submodule $`\Lambda'`$ of $`Q_d=\bigoplus_{j=1}^d\mathcal O_K b_j`$ is free of rank at most $`d`$, by induction on $`d`$. For $`d=0`$, the zero submodule is free of rank zero. For $`d\ge 1`$, write $`Q_d=Q_{d-1}\oplus\mathcal O_K b_d`$ and let $`\pi:Q_d\to\mathcal O_K`$ be the $`b_d`$-coordinate projection. Since $`\mathcal O_K`$ is a principal ideal domain, $`\pi(\Lambda')=a\mathcal O_K`$ for some $`a\in\mathcal O_K`$. If $`a=0`$, then $`\Lambda'\subseteq Q_{d-1}`$ and induction applies. If $`a\ne 0`$, choose $`w\in\Lambda'`$ with $`\pi(w)=a`$. Then $`\Lambda'=(\Lambda'\cap Q_{d-1})\oplus\mathcal O_K w`$, and induction on the first summand gives the claim.

Applying this to $`\Lambda\subseteq\ell^{-N_0}\Lambda_0`$ gives an $`\mathcal O_K`$-basis $`z_1,\dots,z_k`$ of $`\Lambda`$ with $`k\le |n|`$. If $`\sum_{s=1}^k c_s z_s=0`$ with $`c_s\in K`$, choose $`m\in\mathbb N`$ such that $`\ell^m\ge\|c_s\|`$ for all $`s`$. Then $`\ell^m c_s\in\mathcal O_K`$ for every $`s`$ and $`\sum_{s=1}^k(\ell^m c_s)z_s=0`$. Independence over $`\mathcal O_K`$ forces $`\ell^m c_s=0`$, hence $`c_s=0`$ for every $`s`$. Thus the $`z_s`$ are $`K`$-linearly independent. Since $`\Lambda_0\subseteq\Lambda\subseteq\mathrm{span}_K(z_1,\dots,z_k)`$ and $`\Lambda_0`$ contains the standard basis, the $`z_s`$ also span $`K^n`$. They form a $`K`$-basis, so $`k=|n|`$. Reindexing by a bijection with $`n`$ gives an $`\mathcal O_K`$-basis $`(z_j)_{j\in n}`$ of $`\Lambda`$ that is also a $`K`$-basis of $`K^n`$.

Let $`P`$ be the matrix over $`K`$ whose $`j`$-th column is $`z_j`$. Then $`Pe_j=z_j`$ and $`P\in\mathrm{GL}_n(K)\subseteq\mathrm{GL}_n(F)`$. For $`g\in G`$ and $`j\in n`$, we have $`r(g)z_j\in\Lambda=\bigoplus_{i\in n}\mathcal O_K z_i`$, so there are coefficients $`c_{ij}(g)\in\mathcal O_K`$ with

```math
r(g)Pe_j=r(g)z_j=\sum_{i\in n}c_{ij}(g)z_i
=P\left(\sum_{i\in n}c_{ij}(g)e_i\right).
```

Thus $`P^{-1}r(g)P\in\mathrm{Mat}_{n\times n}(\mathcal O_K)`$ for every $`g\in G`$. Applying the same argument to $`g^{-1}`$ gives $`(P^{-1}r(g)P)^{-1}=P^{-1}r(g^{-1})P\in\mathrm{Mat}_{n\times n}(\mathcal O_K)`$, so $`P^{-1}r(g)P\in\mathrm{GL}_n(\mathcal O_K)`$.

*Passage to larger coefficient rings.*
Since $`K/\mathbb Q_\ell`$ is finite and $`\mathbb Q_\ell`$ has characteristic zero, the primitive element theorem (Milne, Theorem 5.1) gives $`K=\mathbb Q_\ell(\gamma)`$. Let $`K_0\subseteq F`$ be the splitting field over $`\mathbb Q_\ell`$ of the minimal polynomial of $`\gamma`$. It is a finite Galois intermediate extension containing $`K`$ (Milne, Proposition 2.7 and Theorem 3.10), namely the Galois closure of $`K`$ over $`\mathbb Q_\ell`$. Put $`O_0=\{x\in K_0:\|x\|\le 1\}\in\mathrm{Coef}_\ell`$. For $`O\in\mathrm{Coef}_\ell`$ with $`O\supseteq O_0`$, we have $`\mathcal O_K\subseteq O_0\subseteq O`$. Hence

```math
u(g)=P^{-1}r(g)P\in\mathrm{Mat}_{n\times n}(O)
```

defines a map $`u:G\to\mathrm{Mat}_{n\times n}(O)`$ with $`\iota_O(u(g))=P^{-1}r(g)P`$ for every $`g\in G`$. Conjugation by $`P`$ is multiplicative and fixes the identity on $`\mathrm{GL}_n(F)\subseteq\mathrm{Mat}_{n\times n}(F)`$. Since $`\iota_O:\mathrm{Mat}_{n\times n}(O)\to\mathrm{Mat}_{n\times n}(F)`$ is an injective monoid homomorphism, $`u`$ is a monoid homomorphism.

*Results from the literature on which this result depends:* A continuous l-adic representation of a compact group is defined over a finite extension and preserves a lattice [Skinner, *A note on the $`p`$-adic Galois representations attached to Hilbert modular forms*, §2, p. 244].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/StableLattice.lean#L88-L110)

```lean
lemma eventually_exists_isLatticeIn {r :
  G →* GL n (PadicAlgCl ℓ)} [TopologicalSpace G] [IsTopologicalGroup G]
  [CompactSpace G] (hr : Continuous r) : ∀ᶠ O in atTop, ∃ u, IsLatticeIn (O := O) r u := by
  choose c z e hm using exists_auerbach (Pi.basisFun ..) (fun x : Σ _, G ↦ .proj x.1 ∘ₗ
    (r x.2).1.toLin') (fun _ h ↦ funext (by simpa using h ⟨·, 1⟩)) (.id _) (by simp; fun_prop)
  let s := (MulAut.conj (mkOfMulEqOne _ (of z)ᵀ (.trans (Matrix.ext (congr($(e ·) <| z ·).symm))
    z.toMatrix_self))).toMonoidHom.comp r
  have hn g p : ‖s g (fst p) p.2‖ ≤ 1 := by simpa using! hm ⟨_, _ * g⟩ _
  have hs p : Continuous (s · (fst p) p.2) := by simp [s]; fun_prop
  choose D hD hc using (hs · |> isCompact_range |>.isSeparable)
  choose O _ using CoeffRing.exists_mem_of_mem_adjoin
  choose _ _ _ using fun g p ↦ exists_finset_of_mem_adjoin ((fixedField_fixingSubgroup _).le fun σ
    ↦ EqOn.closure (σ.2 ⟨·, subset_adjoin ℚ_[ℓ] _ ·⟩) (by fun_prop) continuous_id (hc p ⟨g, rfl⟩))
  choose m u using @nonempty_interior_of_iUnion_of_closed _ _ _ _ _ (countable_pi (hD · |>
    countable_ofPred_finite_subset |>.preimage Finset.coe_injective)) _
      (fun m ↦ isClosed_iInter fun p
    ↦ (isCompact_range (f := (O (m.1 p)).1.val) (by fun_prop)).isClosed.preimage (hs p)) (by aesop)
  choose t g a b using by
    simpa [subset_def] using compact_covered_by_mul_left_translates isCompact_univ u
  filter_upwards [Eventually.all (mem_atTop ∘' O ∘ m.1), t.eventually_all.2 fun g _ ↦
    .all (CoeffRing.eventually_mem ∘' hn g⁻¹)] with O' h h' using by refine ⟨⟨⟨fun x ↦
    of (⟨_, by simpa using O'.1.matrix.mul_mem (h' _ (a x) ⟨·, ·⟩) (h _ <| b x · ·) · ·⟩), ?_⟩, ?_⟩,
         _, by tauto⟩ <;> simp [entrywise, Subtype.ext_iff, apply_ite]
```
