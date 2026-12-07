---
type: lemma
title: "Crossing a square in the grid"
status: draft
source:
  kind: note
depends_on: [grh_gap_hermite, grh_card_matrix_le_tuple_bound]
uses_definitions: [grh_is_partner, grh_parameters_2, grh_data_2, grh_m_fold_twist, grh_grid_datum, grh_edge_tuple, grh_node_index, grh_grid_index, grh_square_law, grh_is_admissible_family, grh_is_mu_edge, grh_is_tidy, grh_edge_char, grh_is_short_sum, grh_tuple_action, grh_edge_char_prod, grh_left_inv_on_mu_edges, grh_tuple_bound, grh_grid_modulus, grh_modulus_2, grh_is_valuation_pair]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.IsTidy.exists_square_move"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "242-293"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md), $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$ with $`m`$ theta lifts, $`\vartheta`$ an $`m`$-fold [twist](../definitions/grh_m_fold_twist.md) with residue ring $`R_\vartheta`$, and let $`\Lambda\in(\mathbb C^{\mathcal S_\vartheta})^*`$ be a [grid datum](../definitions/grh_grid_datum.md), where $`\mathcal S_\vartheta`$ is the space of [edge tuples](../definitions/grh_edge_tuple.md). Let $`n\in\mathbb N`$, let $`w`$ be a finite set of ordered pairs of grid nodes, and let $`p,v,Q,U,R,r`$ be grid nodes with [index sets](../definitions/grh_node_index.md) $`I_p,\dots`$; let $`G`$ be the [index set](../definitions/grh_grid_index.md) of a grid node $`(z,a,b)`$, and let $`T`$ be a finite set. Let $`\tau\colon G\simeq I_U`$, $`\sigma\colon I_p\sqcup T\simeq I_Q`$, $`\rho\colon I_r\sqcup T\simeq I_R`$, and $`\varepsilon\colon I_p\sqcup I_r\simeq I_v\sqcup G`$ be bijections, $`\psi`$ an additive character of $`R_\vartheta`$, and $`(L_i,M_i)_{i\in J}`$ a family of pairs of functions $`L_i\colon\mathrm{Mat}_{I_r\times(I_v\sqcup G)}(R_\vartheta)\to\mathbb C`$ and $`M_i\colon\mathrm{Mat}_{(I_v\sqcup G)\times I_p}(R_\vartheta)\to\mathbb C`$ that all satisfy the [square law](../definitions/grh_square_law.md) with constant $`C\in\mathbb C`$ for $`(\chi,\varepsilon)`$. Assume:

1. for every [admissible family](../definitions/grh_is_admissible_family.md) $`g`$: $`g_R=\mathrm{diag}(g_r,1)`$ along $`\rho`$ (block embedding), and for every $`k\in\mathrm{GL}(I_p)`$ the family $`u`$ obtained from $`g`$ by setting $`u_p=k`$ and $`u_Q=\mathrm{diag}(k,1)`$ along $`\sigma`$ is admissible and has $`u_p=k`$;
2. $`U\ne v`$, and either $`(Q,U)`$ is a $`\mu`$-edge [↗](../definitions/grh_is_mu_edge.md) and $`(U,R)`$ is not, or $`(p,v)`$ is a $`\mu`$-edge and $`(v,r)`$ is not;
3. each of $`U,R,v,r`$ has coordinates at most $`(m,m)`$ and differs from $`p`$ and $`Q`$;
4. every edge $`(e_1,e_2)\in w`$ has $`e_1\notin\{p,Q\}`$ and $`e_2\notin\{p,Q,R,r\}`$;
5. $`\Lambda`$ is [tidy](../definitions/grh_is_tidy.md) of order $`n`$ on $`w\cup\{(p,v),(Q,U)\}`$;
6. with the [edge characters](../definitions/grh_edge_char.md), $`\chi=(\chi_{(p,v)}\chi_{(Q,U)})^{-1}`$, $`\chi_{(U,R)}=\chi_{(p,v)}`$ and $`\chi_{(v,r)}=\chi_{(Q,U)}`$.

Then there is a grid datum $`\Phi`$, tidy of order $`n+2`$ on $`w\cup\{(U,R),(v,r)\}`$, such that for every function $`f\colon\mathcal S_\vartheta\times\mathrm{Mat}_{T\times G}(R_\vartheta)\to J`$ that depends on $`S\in\mathcal S_\vartheta`$ only through the entries $`S_e`$, $`e\in w`$,

```math
\Lambda\Bigl(S\mapsto\sum_{k\in\mathrm{Mat}_{T\times G}(R_\vartheta)}\psi\bigl(\mathrm{tr}(kx_2)\bigr)\,M_{f(S,k)}\begin{pmatrix}S_{(p,v)}\\x_1\end{pmatrix}\Bigr)=C\,\Phi\Bigl(S\mapsto L_{f(S,y_2)}\bigl(S_{(v,r)}\mid y_1\bigr)\Bigr).
```

Here $`x\in\mathrm{Mat}_{G\times(I_p\sqcup T)}`$ is $`S_{(Q,U)}`$ with rows reindexed by $`\tau`$ and columns by $`\sigma`$, split into column blocks $`x_1`$ (indexed by $`I_p`$) and $`x_2`$ (indexed by $`T`$); $`y\in\mathrm{Mat}_{(I_r\sqcup T)\times G}`$ is $`S_{(U,R)}`$ with rows reindexed by $`\rho`$ and columns by $`\tau`$, split into row blocks $`y_1`$ and $`y_2`$; the left argument of $`M`$ stacks rows and the argument of $`L`$ joins columns.

## Proof

**Step 0 (notation and standing facts).** The residue ring $`R_\vartheta`$ of the [grid modulus](../definitions/grh_grid_modulus.md), a [modulus](../definitions/grh_modulus_2.md) of the CM field $`E`$ of $`D`$, is finite and commutative. For a matrix $`Z`$ over $`R_\vartheta`$, “has a left inverse” means $`LZ=1`$ for some matrix $`L`$ over $`R_\vartheta`$. Put

```math
A=w\cup\{(p,v),(Q,U)\},\qquad A'=w\cup\{(U,R),(v,r)\},
```

and for an admissible family $`g`$ write $`\chi_{A}(g)`$, $`\chi_{A'}(g)`$ for the [edge-character products](../definitions/grh_edge_char_prod.md) and $`T_g`$ for the [change of basis](../definitions/grh_tuple_action.md) $`(T_gS)_{(q,q')}=g_{q'}^{-1}S_{(q,q')}g_q`$. For a bijection $`\alpha\colon I\simeq I'`$ and a square matrix $`h`$ indexed by $`I'`$ write $`\alpha^*h`$ for the matrix $`(h_{\alpha(i),\alpha(j)})_{i,j}`$ indexed by $`I`$; $`\alpha^*`$ is a ring isomorphism, preserves determinants, and reindexing a product $`h_1Zh_2`$ of matrices reindexes each factor.

(a) *The four edges.* By hypothesis 4, no edge of $`w`$ starts at $`p`$ or $`Q`$, and none ends at $`R`$ or $`r`$. Hence $`(p,v),(Q,U),(U,R),(v,r)\notin w`$. Since $`U\ne v`$, also $`(p,v)\ne(Q,U)`$ and $`(U,R)\ne(v,r)`$. Consequently, for every family $`h`$,

```math
\chi_A(h)=\chi_{(p,v)}\Bigl(\tfrac{\det h_v}{\det h_p}\Bigr)\chi_{(Q,U)}\Bigl(\tfrac{\det h_U}{\det h_Q}\Bigr)\chi_w(h),\qquad
\chi_{A'}(h)=\chi_{(U,R)}\Bigl(\tfrac{\det h_R}{\det h_U}\Bigr)\chi_{(v,r)}\Bigl(\tfrac{\det h_r}{\det h_v}\Bigr)\chi_w(h).
```

(b) *The square-law indices.* The functions $`L_i`$ are defined on $`\mathrm{Mat}_{I_r\times(I_v\sqcup G)}(R_\vartheta)`$ and the $`M_i`$ on $`\mathrm{Mat}_{(I_v\sqcup G)\times I_p}(R_\vartheta)`$, so in the [square law](../definitions/grh_square_law.md) the index sets are $`a=I_r`$, $`b=I_p`$, $`n=I_v\sqcup G`$, and $`\varepsilon\colon I_p\sqcup I_r\simeq I_v\sqcup G`$. Let $`\delta=\delta_{\chi}`$ be the graph kernel on $`\mathrm{Mat}_{I_r\times(I_v\sqcup G)}(R_\vartheta)\times\mathrm{Mat}_{(I_v\sqcup G)\times I_p}(R_\vartheta)`$ defined in Claim 2 of Step 0′ below, and let $`d`$ be the function on $`\mathrm{Mat}_{(I_v\sqcup G)\times I_p}(R_\vartheta)`$ given by Claim 6 of Step 0′, with its properties (P1), (P2), (P3). For $`\xi\in\mathrm{Mat}_{I_r\times(I_v\sqcup G)}`$ the column blocks are $`\xi_1`$ (indexed by $`I_v`$) and $`\xi_2`$ (indexed by $`G`$); for $`y\in\mathrm{Mat}_{(I_v\sqcup G)\times I_p}`$ the row blocks are $`y_1`$ (indexed by $`I_v`$) and $`y_2`$ (indexed by $`G`$).

(c) *Matrices attached to a tuple.* For $`S\in\mathcal S_\vartheta`$ let $`x(S)\in\mathrm{Mat}_{G\times(I_p\sqcup T)}`$ be $`S_{(Q,U)}`$ with rows reindexed by $`\tau`$ and columns by $`\sigma`$, with column blocks $`x_1(S)`$, $`x_2(S)`$, and put $`y(S)=\binom{S_{(p,v)}}{x_1(S)}\in\mathrm{Mat}_{(I_v\sqcup G)\times I_p}`$. So $`y(S)_1=S_{(p,v)}`$ and $`y(S)_2=x_1(S)`$, and $`y(S)`$ is exactly the argument of $`M`$ in the statement.

(d) *Left inverses.* Write $`\iota`$ for the canonical inclusion of the indicated summand into the disjoint union that is the domain of $`\sigma`$ or $`\rho`$. (i) If $`S_{(Q,U)}`$ has a left inverse $`K`$, then $`x_1(S)`$ has one: the matrix $`L'=(K_{\sigma(\iota i),\tau(\gamma)})_{i\in I_p,\gamma\in G}`$ satisfies $`(L'x_1(S))_{i,j}=\sum_{u\in I_U}K_{\sigma(\iota i),u}(S_{(Q,U)})_{u,\sigma(\iota j)}=(KS_{(Q,U)})_{\sigma(\iota i),\sigma(\iota j)}=[i=j]`$, by reindexing the sum over $`I_U`$ along $`\tau`$ and injectivity of $`\sigma\circ\iota`$. (ii) If $`Z=\binom{Z_1}{Z_2}`$ has row blocks and $`L_1Z_1=1`$, then $`(L_1\mid 0)Z=1`$. (iii) A matrix has a left inverse if and only if any reindexing of its rows and columns by bijections has one (reindex the left inverse correspondingly).

(e) *Roots of unity.* For every $`s\in R_\vartheta`$, $`\psi(s)^{|R_\vartheta|}=\psi(|R_\vartheta|\,s)=\psi(0)=1`$, so every value of $`\psi`$ is a root of unity. A product of two roots of unity in $`\mathbb C^\times`$ is a root of unity, since $`\mathbb C^\times`$ is commutative.

(f) *Characters on units.* On units, each multiplicative character is a homomorphism $`R_\vartheta^\times\to\mathbb C^\times`$, and the inverse character satisfies $`\chi^{-1}(s)=\chi(s)^{-1}`$; the product of characters is pointwise. Thus hypothesis 6 gives, for units $`s`$, $`\chi(s)=\bigl(\chi_{(p,v)}(s)\chi_{(Q,U)}(s)\bigr)^{-1}`$, $`\chi_{(U,R)}(s)=\chi_{(p,v)}(s)`$ and $`\chi_{(v,r)}(s)=\chi_{(Q,U)}(s)`$. Determinants of invertible matrices are units.

**Step 0′ (the graph kernel and the weight $`d`$).** Put $`\mathcal N=I_v\sqcup G`$, and let $`\iota_1\colon I_p\to I_p\sqcup I_r`$ and $`\iota_2\colon I_r\to I_p\sqcup I_r`$ be the two inclusions. Write $`\mathrm{GL}_I=\mathrm{GL}_I(R_\vartheta)`$. For $`h\in\mathrm{GL}_{\mathcal N}`$ define

```math
(X_h)_{i,j}=(h^{-1})_{\varepsilon(\iota_2 i),j},\quad (W_h)_{t,j}=(h^{-1})_{\varepsilon(\iota_1 t),j},\quad (Y_h)_{j,t}=h_{j,\varepsilon(\iota_1 t)},\quad (V_h)_{j,i}=h_{j,\varepsilon(\iota_2 i)}
```

for $`i\in I_r`$, $`t\in I_p`$, $`j\in\mathcal N`$; so $`X_h\in\mathrm{Mat}_{I_r\times\mathcal N}`$, $`W_h\in\mathrm{Mat}_{I_p\times\mathcal N}`$, $`Y_h\in\mathrm{Mat}_{\mathcal N\times I_p}`$, $`V_h\in\mathrm{Mat}_{\mathcal N\times I_r}`$ ($`X_h`$, $`Y_h`$ are the matrices of the [partner](../definitions/grh_is_partner.md) definition for $`O=R_\vartheta`$ and $`e=\varepsilon`$). Since $`h^{-1}h=1`$ and $`\varepsilon`$ is a bijection,

```math
W_hY_h=1,\qquad W_hV_h=0,\qquad X_hY_h=0,\qquad X_hV_h=1,
```

and since $`hh^{-1}=1`$, splitting the sum over $`\mathcal N`$ along $`\varepsilon`$ gives $`Y_hW_h+V_hX_h=1`$. For a square matrix $`Z`$ indexed by $`\mathcal N`$ write $`\varepsilon^*Z`$ for its reindexing along $`\varepsilon`$, a matrix indexed by $`I_p\sqcup I_r`$ with the same determinant. For $`D_1\in\mathrm{GL}_{I_p}`$, $`D_2\in\mathrm{GL}_{I_r}`$ write $`\widehat{(D_1,D_2)}\in\mathrm{GL}_{\mathcal N}`$ for the matrix with $`\varepsilon^*\widehat{(D_1,D_2)}=\mathrm{diag}(D_1,D_2)`$. Throughout, $`\phi`$ denotes a multiplicative character of $`R_\vartheta`$; on units $`\phi(st)=\phi(s)\phi(t)`$, $`\phi(s)\ne0`$, and $`\phi^{-1}(s)=\phi(s)^{-1}`$. We use $`\phi=\chi`$ and $`\phi=\chi^{-1}`$.

*Claim 1 ([valuation pair](../definitions/grh_is_valuation_pair.md)).* $`R_\vartheta\subseteq R_\vartheta`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md): for $`a,b\in R_\vartheta`$ there is an idempotent $`e\in R_\vartheta`$ with $`R_\vartheta a+R_\vartheta b\subseteq R_\vartheta\,(a-e(a-b))`$.

*Proof.* $`R_\vartheta=\mathcal O_E/\mathfrak m`$ for the nonzero ideal $`\mathfrak m`$ of the grid modulus. The ring $`\mathcal O_E`$ is a Dedekind domain (Atiyah–Macdonald, *Introduction to Commutative Algebra*, Theorem 9.5), so $`\mathfrak m=\mathfrak p_1^{k_1}\cdots\mathfrak p_s^{k_s}`$ with distinct maximal ideals $`\mathfrak p_i`$ (ibid., Corollary 9.4); the $`\mathfrak p_i^{k_i}`$ are pairwise coprime (ibid., Proposition 1.16), so $`R_\vartheta\cong\prod_iR_i`$ with $`R_i=\mathcal O_E/\mathfrak p_i^{k_i}`$ (ibid., Proposition 1.10). Every ideal of $`R_i`$ is $`J/\mathfrak p_i^{k_i}`$ for an ideal $`J\supseteq\mathfrak p_i^{k_i}`$ of $`\mathcal O_E`$. Since nonzero ideals of a Dedekind domain are invertible (ibid., Theorem 9.8), $`J'=J^{-1}\mathfrak p_i^{k_i}\subseteq J^{-1}J=\mathcal O_E`$ is an ideal with $`JJ'=\mathfrak p_i^{k_i}`$, so $`J=\mathfrak p_i^{j}`$ with $`0\le j\le k_i`$ by unique factorization. Hence the ideals of $`R_i`$ are totally ordered by inclusion. Given $`a=(a_i)`$, $`b=(b_i)`$, put $`e_i=1`$ if $`R_ia_i\subseteq R_ib_i`$ and $`e_i=0`$ otherwise (then $`R_ib_i\subseteq R_ia_i`$). Then $`e=(e_i)`$ is idempotent, and $`c=a-e(a-b)`$ has $`c_i=b_i`$ if $`e_i=1`$ and $`c_i=a_i`$ if $`e_i=0`$; in both cases $`a_i,b_i\in R_ic_i`$. Choosing $`a_i=r_ic_i`$, $`b_i=r'_ic_i`$ gives $`a=rc`$, $`b=r'c`$ with $`r=(r_i)`$, $`r'=(r'_i)`$, so $`R_\vartheta a+R_\vartheta b\subseteq R_\vartheta c`$. (If $`\mathfrak m=\mathcal O_E`$ then $`R_\vartheta=0`$ and the claim is trivial.)

*Claim 2 (the graph kernel is well defined).* If $`h,l\in\mathrm{GL}_{\mathcal N}`$ satisfy $`X_h=X_l`$ and $`Y_h=Y_l`$, then $`\det h=\det l`$. Consequently

```math
\delta_\phi(\xi,\eta)=\begin{cases}\phi(\det h)/|\mathrm{GL}_{I_p}|&\text{if }(\xi,\eta)=(X_h,Y_h)\text{ for some }h\in\mathrm{GL}_{\mathcal N},\\ 0&\text{otherwise},\end{cases}
```

for $`\xi\in\mathrm{Mat}_{I_r\times\mathcal N}`$, $`\eta\in\mathrm{Mat}_{\mathcal N\times I_p}`$, does not depend on the choice of $`h`$, and $`\delta_\phi(X_h,Y_h)=\phi(\det h)/|\mathrm{GL}_{I_p}|`$ for every $`h`$. The kernel $`\delta=\delta_\chi`$ is the graph kernel for $`(\chi,\varepsilon)`$ (defined with one chosen $`h`$ per pair).

*Proof.* Put $`z=l^{-1}h`$. Its entries in rows $`\varepsilon(\iota_1t)`$ and columns $`\varepsilon(\iota_1t')`$ are $`(W_lY_h)_{t,t'}=(W_lY_l)_{t,t'}=[t=t']`$; in rows $`\varepsilon(\iota_2i)`$ and columns $`\varepsilon(\iota_1t)`$ they are $`(X_lY_h)_{i,t}=(X_hY_h)_{i,t}=0`$; in rows $`\varepsilon(\iota_2i)`$ and columns $`\varepsilon(\iota_2i')`$ they are $`(X_lV_h)_{i,i'}=(X_hV_h)_{i,i'}=[i=i']`$. So $`\varepsilon^*z`$ is block upper triangular with identity diagonal blocks, $`\det z=1`$, and $`\det h=\det l`$.

*Claim 3 (equivariance).* For $`g\in\mathrm{GL}_{\mathcal N}`$, $`f\in\mathrm{GL}_{I_r}`$, $`q\in\mathrm{GL}_{I_p}`$ and all $`\xi,\eta`$,

```math
\delta_\phi(\xi,\eta)=\frac{\phi(\det g)}{\phi(\det f)\,\phi(\det q)}\,\delta_\phi\bigl(f^{-1}\xi g,\;g^{-1}\eta q\bigr).
```

In particular ($`g=1`$, $`f=1`$) $`\delta_\phi(\xi,\eta q)=\phi(\det q)\,\delta_\phi(\xi,\eta)`$.

*Proof.* First let $`(\xi,\eta)=(X_h,Y_h)`$. Put $`h'=g^{-1}h\,\widehat{(q,f)}`$, so $`h'^{-1}=\widehat{(q^{-1},f^{-1})}\,h^{-1}g`$. The rows of $`\widehat{(q^{-1},f^{-1})}`$ at $`\varepsilon(\iota_2i)`$ are the rows of $`f^{-1}`$ placed in the columns $`\varepsilon(\iota_2(\cdot))`$, so $`X_{h'}=f^{-1}X_hg`$; likewise the columns of $`\widehat{(q,f)}`$ at $`\varepsilon(\iota_1t)`$ are the columns of $`q`$ placed in the rows $`\varepsilon(\iota_1(\cdot))`$, so $`Y_{h'}=g^{-1}Y_hq`$. Since $`\det h'=(\det g)^{-1}\det h\det q\det f`$, Claim 2 gives $`\delta_\phi(f^{-1}\xi g,g^{-1}\eta q)=\phi(\det h)\phi(\det q)\phi(\det f)/(\phi(\det g)|\mathrm{GL}_{I_p}|)`$, which is the identity. By Claim 2 this covers every pair with $`\delta_\phi(\xi,\eta)\ne0`$. If $`\delta_\phi(\xi,\eta)=0`$ but $`\delta_\phi(\xi',\eta')\ne0`$ for $`(\xi',\eta')=(f^{-1}\xi g,g^{-1}\eta q)`$, the case just proved, applied to $`(\xi',\eta')`$ and $`(g^{-1},f^{-1},q^{-1})`$, gives $`\delta_\phi(\xi',\eta')=c\,\delta_\phi(\xi,\eta)=0`$ for a constant $`c`$, a contradiction; so both sides vanish.

*Claim 4 (summing against the kernel).* Let $`\Psi\colon\mathrm{Mat}_{\mathcal N\times I_p}\to\mathbb C`$ satisfy $`\Psi(\eta q)=\phi(\det q)^{-1}\Psi(\eta)`$ for all $`\eta`$ and $`q\in\mathrm{GL}_{I_p}`$. Then for every $`h\in\mathrm{GL}_{\mathcal N}`$,

```math
\sum_{\eta}\delta_\phi(X_h,\eta)\,\Psi(\eta)=\phi(\det h)\,\Psi(Y_h).
```

*Proof.* The map $`q\mapsto Y_hq`$ from $`\mathrm{GL}_{I_p}`$ to matrices is injective, since $`W_hY_h=1`$. Every $`\eta`$ with $`\delta_\phi(X_h,\eta)\ne0`$ lies in its image: then $`(X_h,\eta)=(X_l,Y_l)`$ for some $`l`$, so $`X_h\eta=X_lY_l=0`$ and $`\eta=(Y_hW_h+V_hX_h)\eta=Y_h(W_h\eta)`$; and $`W_h\eta=W_hY_l`$ is invertible with inverse $`W_lY_h`$, because $`(W_hY_l)(W_lY_h)=W_h(1-V_lX_l)Y_h=W_hY_h-W_hV_lX_hY_h=1`$. So the sum equals $`\sum_{q\in\mathrm{GL}_{I_p}}\delta_\phi(X_h,Y_hq)\Psi(Y_hq)=\sum_q\phi(\det q)\delta_\phi(X_h,Y_h)\phi(\det q)^{-1}\Psi(Y_h)=|\mathrm{GL}_{I_p}|\cdot\frac{\phi(\det h)}{|\mathrm{GL}_{I_p}|}\Psi(Y_h)`$, by Claims 3 and 2.

*Claim 5 (completing columns).* If $`\eta\in\mathrm{Mat}_{\mathcal N\times I_p}`$ has a left inverse, then $`\eta=Y_j`$ for some $`j\in\mathrm{GL}_{\mathcal N}`$.

*Proof.* By Claim 1, [the Hermite normal form over a valuation pair](grh_gap_hermite.md), applied with $`A=R_\vartheta`$, the subring $`R_\vartheta`$, the injection $`\varepsilon\circ\iota_1\colon I_p\hookrightarrow\mathcal N`$ and weight $`0`$, gives $`U\in\mathrm{GL}_{\mathcal N}`$ and $`D\in\mathrm{Mat}_{I_p\times I_p}`$ with $`\eta=Y_UD`$. If $`L\eta=1`$ then $`(LY_U)D=1`$, so $`\det D`$ is a unit and $`D\in\mathrm{GL}_{I_p}`$. Then $`j=U\,\widehat{(D,1)}`$ has $`Y_j=Y_UD=\eta`$.

*Claim 6 (the weight $`d`$).* For $`\eta\in\mathrm{Mat}_{\mathcal N\times I_p}`$ let $`\mathcal O(\eta)=\{\eta q:q\in\mathrm{GL}_{I_p}\}`$, choose once for each such set an element $`\eta^\star_{\mathcal O}\in\mathcal O`$, and put $`d(\eta)=|\mathrm{GL}_{I_p}|`$ if $`\eta=\eta^\star_{\mathcal O(\eta)}`$ and $`d(\eta)=0`$ otherwise. Then, with $`\xi=(\xi_1\mid\xi_2)`$ and $`\eta=\binom{\eta_1}{\eta_2}`$ split as in (b):

- (P1) if $`d(\eta)\delta(\xi,\eta)\ne0`$, then $`d(\eta)\delta(\xi,\eta)`$ is a root of unity; if $`\eta_1`$ has a left inverse, so does $`\xi_2`$; if $`\eta_2`$ has a left inverse, so does $`\xi_1`$;
- (P2) $`\frac1{|\mathrm{GL}_{I_p}|}\sum_{q\in\mathrm{GL}_{I_p}}d(\eta q)\,\delta(\xi,\eta)=\delta(\xi,\eta)`$ for all $`\xi,\eta`$;
- (P3) if $`(L^\circ,M^\circ)`$ satisfies the [square law](../definitions/grh_square_law.md) with constant $`c`$ for $`(\chi,\varepsilon)`$ ($`L^\circ`$ on $`\mathrm{Mat}_{I_r\times\mathcal N}`$, $`M^\circ`$ on $`\mathrm{Mat}_{\mathcal N\times I_p}`$), and $`\eta_1`$ or $`\eta_2`$ has a left inverse, then $`M^\circ(\eta)=c\sum_{\xi}\delta(\xi,\eta)L^\circ(\xi)`$.

*Proof of (P1).* If $`d(\eta)\delta(\xi,\eta)\ne0`$ then $`d(\eta)=|\mathrm{GL}_{I_p}|`$ and $`(\xi,\eta)=(X_h,Y_h)`$ for some $`h`$ (Claim 2), so $`d(\eta)\delta(\xi,\eta)=\chi(\det h)`$. As $`\det h`$ lies in the finite group $`R_\vartheta^\times`$, $`(\det h)^N=1`$ for $`N=|R_\vartheta^\times|`$, so $`\chi(\det h)^N=\chi(1)=1`$. For the left inverses, let $`s\in\mathrm{Mat}_{I_p\times\mathcal N}`$ with $`sY_h=1`$, and let $`Q\in\mathrm{Mat}_{(I_p\sqcup I_r)\times\mathcal N}`$ have rows $`s`$ (block $`I_p`$) and $`X_h`$ (block $`I_r`$). Let $`\tilde Q`$ be $`Q`$ with rows reindexed along $`\varepsilon`$, a square matrix indexed by $`\mathcal N`$. The entries of $`\tilde Qh`$ in rows and columns reindexed along $`\varepsilon`$ form the block matrix $`\begin{pmatrix}sY_h&sV_h\\X_hY_h&X_hV_h\end{pmatrix}=\begin{pmatrix}1&sV_h\\0&1\end{pmatrix}`$, so $`\det\tilde Q\det h=1`$ and $`\tilde Q`$ is invertible; hence there is $`P\in\mathrm{Mat}_{\mathcal N\times(I_p\sqcup I_r)}`$ with $`PQ=1_{\mathcal N}`$. If $`L\eta_1=1`$, take $`s=(L\mid0)`$ (column blocks $`I_v`$, $`G`$); then $`sY_h=L\eta_1=1`$ and $`Q=\begin{pmatrix}L&0\\\xi_1&\xi_2\end{pmatrix}`$, and the $`G\times G`$ block of $`PQ=1`$ reads $`P_{G,I_r}\xi_2=1`$. If $`L\eta_2=1`$, take $`s=(0\mid L)`$; then $`Q=\begin{pmatrix}0&L\\\xi_1&\xi_2\end{pmatrix}`$ and the $`I_v\times I_v`$ block of $`PQ=1`$ reads $`P_{I_v,I_r}\xi_1=1`$.

*Proof of (P2).* If $`\delta(\xi,\eta)=0`$ both sides vanish. Otherwise $`\eta=Y_h`$ for some $`h`$, and $`q\mapsto\eta q`$ is injective since $`W_h\eta=1`$. As $`\mathcal O(\eta q)=\mathcal O(\eta)`$, $`d(\eta q)\ne0`$ exactly when $`\eta q=\eta^\star_{\mathcal O(\eta)}`$, which holds for exactly one $`q`$ because $`\eta^\star_{\mathcal O(\eta)}\in\mathcal O(\eta)`$. So $`\sum_qd(\eta q)=|\mathrm{GL}_{I_p}|`$.

*Proof of (P3).* If $`L_1\eta_1=1`$ then $`(L_1\mid0)\eta=1`$, and if $`L_2\eta_2=1`$ then $`(0\mid L_2)\eta=1`$; so by Claim 5, $`\eta=Y_j`$ for some $`j`$. Put $`\Psi_0(\eta')=\delta_{\chi^{-1}}(X_j,\eta')`$ and $`\Phi_0(\xi')=\sum_{\eta'}\delta_\chi(\xi',\eta')\Psi_0(\eta')`$. By Claim 3 (for $`\chi^{-1}`$), $`\Psi_0(\eta'q)=\chi(\det q)^{-1}\Psi_0(\eta')`$. These are [partners](../definitions/grh_is_partner.md) for $`(R_\vartheta,\varepsilon,\chi)`$: if $`\Phi_0(\xi')\ne0`$ then $`\delta_\chi(\xi',\eta')\ne0`$ for some $`\eta'`$, so $`\xi'=X_h`$ for some $`h`$; if $`\Psi_0(\eta')\ne0`$ then $`(X_j,\eta')=(X_l,Y_l)`$ for some $`l`$, so $`\eta'=Y_l`$; and $`\Phi_0(X_h)=\chi(\det h)\Psi_0(Y_h)`$ for every $`h`$ by Claim 4 (for $`\chi`$). The square law gives $`\sum_{\eta'}\Psi_0(\eta')M^\circ(\eta')=c\sum_{\xi'}\Phi_0(\xi')L^\circ(\xi')=c\sum_{\eta'}\Psi_0(\eta')\Psi_2(\eta')`$ with $`\Psi_2(\eta')=\sum_{\xi'}\delta_\chi(\xi',\eta')L^\circ(\xi')`$. Both $`M^\circ`$ (square law) and $`\Psi_2`$ (Claim 3) satisfy $`F(\eta'q)=\chi(\det q)F(\eta')=\chi^{-1}(\det q)^{-1}F(\eta')`$, so Claim 4 for $`\chi^{-1}`$ turns this into $`\chi^{-1}(\det j)M^\circ(Y_j)=c\,\chi^{-1}(\det j)\Psi_2(Y_j)`$. Dividing by $`\chi^{-1}(\det j)\ne0`$ gives $`M^\circ(\eta)=c\sum_{\xi}\delta(\xi,\eta)L^\circ(\xi)`$.

**Step 1 (construction).** Let $`X=\mathrm{Mat}_{I_R\times I_U}(R_\vartheta)\times\mathrm{Mat}_{I_r\times I_v}(R_\vartheta)`$, a finite set. For $`M=(M_1,M_2)\in X`$ let $`Z(M)\in\mathrm{Mat}_{(I_r\sqcup T)\times G}`$ be $`M_1`$ with rows reindexed by $`\rho`$ and columns by $`\tau`$, with row blocks $`Z_1(M)`$ (indexed by $`I_r`$) and $`Z_2(M)`$ (indexed by $`T`$), and put

```math
\xi(M)=\bigl(M_2\mid Z_1(M)\bigr)\in\mathrm{Mat}_{I_r\times(I_v\sqcup G)},\qquad
\theta(S,M)=\sum_{t\in T}\bigl(M_1S_{(Q,U)}\bigr)_{\rho(\iota t),\,\sigma(\iota t)}.
```

Let $`t(S,M)\in\mathcal S_\vartheta`$ be the tuple equal to $`S_e`$ for $`e\in w`$, to $`M_1`$ at $`(U,R)`$, to $`M_2`$ at $`(v,r)`$, and to $`0`$ at every other pair; this is well defined by Step 0(a). For a function $`d'`$ on $`\mathrm{Mat}_{(I_v\sqcup G)\times I_p}(R_\vartheta)`$ put $`\kappa_{d'}(S,M)=d'(y(S))\,\delta(\xi(M),y(S))\,\psi(\theta(S,M))`$ and let $`G_{d'}`$ be the grid datum

```math
G_{d'}(f)=\Lambda\Bigl(S\mapsto\sum_{M\in X}\kappa_{d'}(S,M)\,f\bigl(t(S,M)\bigr)\Bigr),
```

which is linear in $`f`$ because $`\Lambda`$ is. Define $`\Phi=G_{\mathbf 1}`$, where $`\mathbf 1`$ is the constant function $`1`$.

**Step 2 (the key equivariance).** *Claim.* Let $`g`$ be an admissible family, $`k\in\mathrm{GL}(I_p)`$, $`d'`$ any function and $`f\colon\mathcal S_\vartheta\to\mathbb C`$. Let $`B=\mathrm{diag}(g_v,\tau^*g_U)\in\mathrm{GL}(I_v\sqcup G)`$ and $`d''(y)=d'(B^{-1}yk)`$. Then

```math
G_{d''}(f\circ T_g)=\chi_{A'}(g)\,G_{d'}(f).
```

(2a) Let $`u`$ be the family from hypothesis 1: $`u`$ is admissible, $`u_p=k`$, and $`u_Q=\sigma_*\mathrm{diag}(k,1)`$ (the last update), meaning $`\sigma^*u_Q=\mathrm{diag}(k,1)`$. For every node $`q\notin\{p,Q\}`$, $`u_q=g_q`$. By hypothesis 3 this applies to $`q\in\{U,R,v,r\}`$, and by hypothesis 4 to both endpoints of every edge of $`w`$. Also by hypothesis 1, $`\rho^*g_R=\mathrm{diag}(g_r,1)`$.

(2b) *The tuple $`T_uS`$.* We have $`(T_uS)_{(p,v)}=g_v^{-1}S_{(p,v)}k`$ and $`(T_uS)_{(Q,U)}=g_U^{-1}S_{(Q,U)}u_Q`$, so $`x(T_uS)=(\tau^*g_U)^{-1}x(S)\mathrm{diag}(k,1)`$, whence $`x_1(T_uS)=(\tau^*g_U)^{-1}x_1(S)k`$. Therefore

```math
y(T_uS)=B^{-1}y(S)\,k .
```

The column of $`u_Q`$ at $`\sigma(\iota t)`$, $`t\in T`$, is the standard basis vector at $`\sigma(\iota t)`$, because $`\sigma^*u_Q=\mathrm{diag}(k,1)`$. Hence, for every $`M`$, $`\theta(T_uS,M)=\sum_t(M_1g_U^{-1}S_{(Q,U)})_{\rho(\iota t),\sigma(\iota t)}`$. Finally $`(T_uS)_e=(T_gS)_e`$ for $`e\in w`$, by (2a).

(2c) *Moving the new tuple.* For $`M\in X`$ put $`M^g=(g_R^{-1}M_1g_U,\;g_r^{-1}M_2g_v)`$. Then $`T_g(t(S,M))=t(T_uS,M^g)`$: on $`e\in w`$ both equal $`(T_gS)_e=(T_uS)_e`$; at $`(U,R)`$ and $`(v,r)`$ both equal the components of $`M^g`$; elsewhere $`g_{q'}^{-1}0\,g_q=0`$. The map $`M\mapsto M^g`$ is a bijection of $`X`$, with inverse $`M'\mapsto(g_RM'_1g_U^{-1},g_rM'_2g_v^{-1})`$.

(2d) *Transport of the weight.* Fix $`M'\in X`$ and let $`M`$ be the element with $`M^g=M'`$, so $`M_1=g_RM'_1g_U^{-1}`$ and $`M_2=g_rM'_2g_v^{-1}`$. The row of $`g_R`$ at $`\rho(\iota t)`$, $`t\in T`$, is the standard basis row there, because $`\rho^*g_R=\mathrm{diag}(g_r,1)`$. Hence

```math
\theta(S,M)=\sum_{t\in T}\bigl(M'_1g_U^{-1}S_{(Q,U)}\bigr)_{\rho(\iota t),\sigma(\iota t)}=\theta(T_uS,M')
```

by (2b). Next, $`Z(M)=\mathrm{diag}(g_r,1)\,Z(M')\,(\tau^*g_U)^{-1}`$, so $`Z_1(M)=g_rZ_1(M')(\tau^*g_U)^{-1}`$; together with $`M_2=g_rM'_2g_v^{-1}`$ this gives $`\xi(M)=g_r\,\xi(M')\,B^{-1}`$. By Claim 3 of Step 0′ (for $`\phi=\chi`$) with $`(g,f,q)=(B,g_r,k)`$, applied at the pair $`(g_r\xi(M')B^{-1},\,y(S))`$,

```math
\delta(\xi(M),y(S))=\frac{\chi(\det B)}{\chi(\det g_r)\chi(\det k)}\,\delta\bigl(\xi(M'),B^{-1}y(S)k\bigr)=c_g\,\delta\bigl(\xi(M'),y(T_uS)\bigr),
```

with $`c_g=\chi(\det g_v)\chi(\det g_U)/(\chi(\det g_r)\chi(\det k))`$, since $`\det B=\det g_v\det g_U`$. Also $`d''(y(S))=d'(B^{-1}y(S)k)=d'(y(T_uS))`$. So $`\kappa_{d''}(S,M)=c_g\,\kappa_{d'}(T_uS,M')`$.

(2e) *Summation.* Put $`F(S)=\sum_{M}\kappa_{d'}(S,M)f(t(S,M))`$, so $`G_{d'}(f)=\Lambda(F)`$. By (2c), (2d) and the change of summation variable $`M'=M^g`$,

```math
\sum_{M\in X}\kappa_{d''}(S,M)\,f\bigl(T_g(t(S,M))\bigr)=c_g\sum_{M'\in X}\kappa_{d'}(T_uS,M')\,f\bigl(t(T_uS,M')\bigr)=c_g\,F(T_uS).
```

Since $`\Lambda`$ is [tidy](../definitions/grh_is_tidy.md) of order $`n`$ on $`A`$ (hypothesis 5) and $`u`$ is admissible, $`G_{d''}(f\circ T_g)=c_g\Lambda(F\circ T_u)=c_g\chi_A(u)\Lambda(F)=c_g\chi_A(u)\,G_{d'}(f)`$.

(2f) *The constant.* By Step 0(a) and (2a), with $`\det u_Q=\det k`$, $`\det g_R=\det g_r`$, and writing $`\alpha=\chi_{(p,v)}`$, $`\beta=\chi_{(Q,U)}`$ on units and abbreviating $`h`$ for $`\det h`$,

```math
c_g\chi_A(u)=\frac{\alpha(g_r)\beta(g_r)\alpha(k)\beta(k)}{\alpha(g_v)\beta(g_v)\alpha(g_U)\beta(g_U)}\cdot\frac{\alpha(g_v)\beta(g_U)}{\alpha(k)\beta(k)}\,\chi_w(g)=\frac{\alpha(g_r)}{\alpha(g_U)}\cdot\frac{\beta(g_r)}{\beta(g_v)}\,\chi_w(g),
```

using Step 0(f) for $`c_g`$. By Step 0(f) again, $`\chi_{(U,R)}=\alpha`$ and $`\chi_{(v,r)}=\beta`$ on units, so the right side is $`\chi_{A'}(g)`$ by Step 0(a). This proves the claim.

**Step 3 ($`\Phi`$ is equivariant).** For admissible $`g`$, apply Step 2 with $`d'=\mathbf 1`$ and $`k=1`$; then $`d''=\mathbf 1`$, so $`\Phi(f\circ T_g)=\chi_{A'}(g)\Phi(f)`$ for every $`f`$.

**Step 4 ($`\Phi=G_d`$).** The identity family $`g=1`$ is [admissible](../definitions/grh_is_admissible_family.md): $`1`$ lies in each node level (a subgroup), and $`1`$ is the block extension of $`1`$ by $`1`$. For it, $`B=1`$, $`T_1`$ is the identity and $`\chi_{A'}(1)=1`$. So Step 2 with $`d'=d`$ gives $`G_{d(\cdot\,k)}(f)=G_d(f)`$ for every $`k\in\mathrm{GL}(I_p)`$ and every $`f`$, where $`d(\cdot\,k)`$ is $`y\mapsto d(yk)`$. Averaging over $`k`$ and using linearity of $`\Lambda`$,

```math
G_d(f)=\frac1{|\mathrm{GL}(I_p)|}\sum_{k}G_{d(\cdot k)}(f)=\Lambda\Bigl(S\mapsto\sum_{M}\Bigl[\frac1{|\mathrm{GL}(I_p)|}\sum_kd(y(S)k)\,\delta(\xi(M),y(S))\Bigr]\psi(\theta(S,M))\,f(t(S,M))\Bigr)=\Phi(f)
```

by (P2).

**Step 5 ($`\Phi`$ is a short sum of order $`n+2`$ on $`A'`$).** By hypothesis 5, $`\Lambda`$ is a [short sum](../definitions/grh_is_short_sum.md) of order $`n`$ on $`A`$: there are an index set $`\Xi`$, a finite $`W\subseteq\Xi`$ with $`|W|\le N_\vartheta^n`$, coefficients $`c\colon\Xi\to\mathbb C`$ and tuples $`s\colon\Xi\to\mathcal S_\vartheta`$ such that every $`c_i\ne0`$ is a root of unity with $`s_i`$ [left invertible](../definitions/grh_left_inv_on_mu_edges.md) on the $`\mu`$-edges of $`A`$, and $`\Lambda(h)=\sum_{i\in W}c_ih(s_i)`$ for all $`h`$.

*Claim 7 (binding).* Suppose (i) $`|X|\le N_\vartheta^2`$, and (ii) for all $`S\in\mathcal S_\vartheta`$, $`M\in X`$ with $`\kappa_d(S,M)\ne0`$ and $`S`$ left invertible on the $`\mu`$-edges of $`A`$, the number $`\kappa_d(S,M)`$ is a root of unity and $`t(S,M)`$ is left invertible on the $`\mu`$-edges of $`A'`$. Then $`G_d`$ is a short sum of order $`n+2`$ on $`A'`$.

*Proof.* For every $`f`$, by linearity, $`G_d(f)=\sum_{i\in W}c_i\sum_{M\in X}\kappa_d(s_i,M)f(t(s_i,M))=\sum_{(i,M)\in W\times X}c'_{(i,M)}f(s'_{(i,M)})`$ with index set $`\Xi\times X`$, coefficients $`c'_{(i,M)}=c_i\kappa_d(s_i,M)`$ and tuples $`s'_{(i,M)}=t(s_i,M)`$. Here $`|W\times X|\le N_\vartheta^nN_\vartheta^2=N_\vartheta^{n+2}`$. If $`c'_{(i,M)}\ne0`$ then $`c_i\ne0`$ and $`\kappa_d(s_i,M)\ne0`$; so $`c_i`$ is a root of unity and $`s_i`$ is left invertible on the $`\mu`$-edges of $`A`$, whence by (ii) $`\kappa_d(s_i,M)`$ is a root of unity and $`s'_{(i,M)}`$ is left invertible on the $`\mu`$-edges of $`A'`$; and $`c'_{(i,M)}`$ is a root of unity by Step 0(e).

We apply Claim 7; the resulting datum is $`G_d=\Phi`$ (Step 4). Its hypotheses hold.

- *Size.* By hypothesis 3 the nodes $`U,R,v,r`$ have both coordinates at most $`m`$, so [the matrix count](grh_card_matrix_le_tuple_bound.md) gives $`|\mathrm{Mat}_{I_R\times I_U}(R_\vartheta)|\le N_\vartheta`$ and $`|\mathrm{Mat}_{I_r\times I_v}(R_\vartheta)|\le N_\vartheta`$, whence $`|X|\le N_\vartheta^2`$, with $`N_\vartheta`$ the [cardinality bound](../definitions/grh_tuple_bound.md).
- *Weights and left inverses.* Let $`S,M`$ with $`\kappa_d(S,M)\ne0`$, and suppose $`S`$ is [left invertible](../definitions/grh_left_inv_on_mu_edges.md) on the $`\mu`$-edges of $`A`$. Then $`d(y(S))\delta(\xi(M),y(S))\ne0`$, so by (P1) it is a root of unity, and $`\psi(\theta(S,M))`$ is a root of unity by Step 0(e); hence $`\kappa_d(S,M)`$ has finite order. For left invertibility of $`t(S,M)`$ on the $`\mu`$-edges of $`A'`$: if $`e\in w`$ is a $`\mu`$-edge, $`t(S,M)_e=S_e`$ has a left inverse since $`e\in A`$. If $`(U,R)`$ is a $`\mu`$-edge [↗](../definitions/grh_is_mu_edge.md), the first alternative of hypothesis 2 fails, so $`(p,v)`$ is a $`\mu`$-edge and $`y(S)_1=S_{(p,v)}`$ has a left inverse; by (P1), $`\xi(M)_2=Z_1(M)`$ has a left inverse, hence so does $`Z(M)`$ by Step 0(d)(ii), hence so does $`M_1=t(S,M)_{(U,R)}`$ by Step 0(d)(iii). If $`(v,r)`$ is a $`\mu`$-edge, the second alternative fails, so $`(Q,U)`$ is a $`\mu`$-edge, $`S_{(Q,U)}`$ has a left inverse, so $`y(S)_2=x_1(S)`$ has one by Step 0(d)(i), and by (P1) so does $`\xi(M)_1=M_2=t(S,M)_{(v,r)}`$.

Together with Step 3, $`\Phi`$ is tidy of order $`n+2`$ on $`A'=w\cup\{(U,R),(v,r)\}`$.

**Step 6 (the identity).** Let $`f`$ depend on $`S`$ only through $`S_e`$, $`e\in w`$. Let $`\ell(S)=\sum_{k}\psi(\mathrm{tr}(kx_2(S)))M_{f(S,k)}(y(S))`$ be the function inside $`\Lambda`$ on the left, and $`F_L(S)=L_{f(S,y'_2(S))}(S_{(v,r)}\mid y'_1(S))`$ the function inside $`\Phi`$ on the right, where $`y'(S)`$ is $`S_{(U,R)}`$ reindexed by $`(\rho,\tau)`$. The short-sum property of $`\Lambda`$ on $`A`$ gives a finite set $`W`$, coefficients $`c_i`$ and tuples $`s_i`$ with $`\Lambda(h)=\sum_{i\in W}c_ih(s_i)`$ for every $`h`$, and with $`s_i`$ left invertible on the $`\mu`$-edges of $`A`$ whenever $`c_i\ne0`$. Then

```math
\Lambda(\ell)=\sum_{i\in W}c_i\,\ell(s_i),\qquad C\,\Phi(F_L)=\sum_{i\in W}c_i\,C\sum_{M\in X}\kappa_{\mathbf 1}(s_i,M)\,F_L\bigl(t(s_i,M)\bigr).
```

It suffices to show $`\ell(S)=C\sum_M\kappa_{\mathbf 1}(S,M)F_L(t(S,M))`$ for $`S=s_i`$ with $`c_i\ne0`$. By hypothesis 2, either $`(Q,U)`$ is a $`\mu`$-edge, so $`S_{(Q,U)}`$ and hence $`y(S)_2`$ have left inverses (Step 0(d)(i)), or $`(p,v)`$ is a $`\mu`$-edge, so $`y(S)_1=S_{(p,v)}`$ has one. Since each $`(L_j,M_j)`$ satisfies the square law with constant $`C`$ for $`(\chi,\varepsilon)`$, (P3) gives $`M_j(y(S))=C\sum_{\xi}\delta(\xi,y(S))L_j(\xi)`$ for every $`j\in J`$. Hence

```math
\ell(S)=C\sum_{k\in\mathrm{Mat}_{T\times G}}\ \sum_{\xi\in\mathrm{Mat}_{I_r\times(I_v\sqcup G)}}\psi\bigl(\mathrm{tr}(kx_2(S))\bigr)\,\delta(\xi,y(S))\,L_{f(S,k)}(\xi).
```

On the other side, $`t(S,M)_{(v,r)}=M_2`$ and $`t(S,M)_{(U,R)}=M_1`$, so $`y'(t(S,M))=Z(M)`$ and $`(t(S,M)_{(v,r)}\mid y'_1(t(S,M)))=\xi(M)`$. Since $`t(S,M)`$ agrees with $`S`$ on $`w`$, $`f(t(S,M),\cdot)=f(S,\cdot)`$. Moreover, reindexing the sum over $`I_U`$ along $`\tau`$,

```math
\theta(S,M)=\sum_{t\in T}\sum_{\gamma\in G}Z_2(M)_{t,\gamma}\,(S_{(Q,U)})_{\tau(\gamma),\sigma(\iota t)}=\sum_{t\in T}\sum_{\gamma\in G}Z_2(M)_{t,\gamma}\,x_2(S)_{\gamma,t}=\mathrm{tr}\bigl(Z_2(M)x_2(S)\bigr).
```

Therefore

```math
C\sum_M\kappa_{\mathbf 1}(S,M)F_L(t(S,M))=C\sum_{M\in X}\delta(\xi(M),y(S))\,\psi\bigl(\mathrm{tr}(Z_2(M)x_2(S))\bigr)\,L_{f(S,Z_2(M))}(\xi(M)).
```

The map $`M\mapsto(Z_2(M),\xi(M))`$ is a bijection from $`X`$ onto $`\mathrm{Mat}_{T\times G}\times\mathrm{Mat}_{I_r\times(I_v\sqcup G)}`$: $`M_1\mapsto Z(M)=\binom{Z_1(M)}{Z_2(M)}`$ is a bijection (reindexing by bijections), and $`(M_2,Z_1)\mapsto(M_2\mid Z_1)`$ is a bijection onto $`\mathrm{Mat}_{I_r\times(I_v\sqcup G)}`$. Substituting $`k=Z_2(M)`$ and $`\xi=\xi(M)`$ turns the last sum into the expression for $`\ell(S)`$. This proves the identity, and with Step 5 the lemma.

## Formalization

```lean
lemma IsTidy.exists_square_move {P} {D : Data P} {ϑ z a b n w} {Λ : GridDatum ϑ} {p v Q U R} r {T J}
  [Fintype T] (τ : D.GridIndex z a b ≃ D.NodeIndex U) (σ : D.NodeIndex p ⊕ T ≃ D.NodeIndex Q) (ρ :
  D.NodeIndex r ⊕ T ≃ D.NodeIndex R) (ψ : AddChar _ ℂ) {χ ε C} {L M : J → _} (q : ∀ i,
  SquareLaw χ ε C (L i) (M i)) (hQ : ∀ g, @IsAdmissibleFamily _ D ϑ g →
  g R = blockInlGL ρ (g r) ∧ ∀ k, let u := update (update g p k) Q (blockInlGL σ k)
  IsAdmissibleFamily u ∧ u p = k) (h : U ≠ v ∧ (IsMuEdge Q U ∧ ¬IsMuEdge U R ∨ IsMuEdge p v ∧
  ¬IsMuEdge v r) ∧ (∀ q ∈ [U, R, v, r], q.2 ≤ (D.m, D.m) ∧ q ∉ [p, Q]) ∧ ∀ e ∈ w, e.1 ∉ [p, Q] ∧ e.2
  ∉ [p, Q, R, r]) (H : IsTidy n (insert (p, v) (insert (Q, U) w)) Λ) (X : χ = (edgeChar ϑ (p, v) *
  edgeChar ϑ (Q, U))⁻¹ ∧ edgeChar ϑ (U, R) = edgeChar ϑ (p, v) ∧ edgeChar ϑ (v, r) = edgeChar ϑ (Q,
  U) := by simp [edgeChar]) : ∃ Φ, IsTidy (n + 2) (insert (U, R) (insert (v, r) w)) Φ ∧ ∀ f : _ →
  _ → J, DependsOn f w → Λ (fun S ↦ let x := (S (Q, U)).submatrix τ σ; ∑ k, ψ (k * x.toCols₂).trace
    * M (f S k) (fromRows (S (p, v)) x.toCols₁)) = C * Φ fun S ↦ let x := (S (U, R)).submatrix ρ τ
  L (f S x.toRows₂) (fromCols (S (v, r)) x.toRows₁) :=
```
