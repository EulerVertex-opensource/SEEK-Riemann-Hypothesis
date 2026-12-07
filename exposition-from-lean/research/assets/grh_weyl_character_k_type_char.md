---
type: lemma
title: "Weyl character formula for the compact diagonal torus"
status: draft
source:
  kind: note
depends_on: [grh_weyl_rep_coeff_eq_prod_weight_minors, grh_weight_minors_eq_det_zpow_mul_prod, grh_weight_minors_unitary_inv, grh_scalar_of_commute_schur, grh_schur_diagonal, grh_schur_map, grh_is_std_tableau_set_epsilon]
uses_definitions: [grh_k_type_char, grh_lower_count, grh_diagram_weight, grh_rank_at, grh_weyl_rep, grh_weight_minors, grh_weyl_eval, grh_haar_k, grh_k_type_norm_sq, grh_weyl_index_fam, grh_tableau_weight, grh_schur_2, grh_weyl_gram_over, grh_principal_minor, grh_perm_array, grh_std_tableau, grh_is_std_tableau_set, grh_tableau, grh_alternant, grh_is_k_dominant, grh_max_compact_u]
tags: [lean, lean-source-deps, grh-lean, native, filled-from-lean, bridge]
formal:
  system: lean4
  decl: "Orbital.weyl_character_kTypeChar"
  module: "Lib.DiscreteSeries.Character.KTypeMultiplicity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/KTypeMultiplicity.lean"
  lines: "43-85"
  statement_hash: "452fde4d10b9"
  proof_hash: "2e208ee4017d"
---

## Statement

Let $`I`$ be a finite set, let $`\varepsilon:I\to\mathbb Z^\times=\{1,-1\}`$, and let $`l,\nu:I\to\mathbb Z`$. Assume that $`l`$ is injective and that $`\nu_b\leq\nu_a`$ whenever $`\varepsilon_b=\varepsilon_a`$ and $`l_b< l_a`$. Put $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$, the diagonal sign matrix, and let $`K_\varepsilon=U(J_\varepsilon)\cap U(I)`$ be the maximal compact subgroup, where $`U(J_\varepsilon)=\{g\in\mathrm{GL}_I(\mathbb C):g^*J_\varepsilon g=J_\varepsilon\}`$ and $`U(I)`$ is the ordinary unitary group. Equip $`K_\varepsilon`$ with the [Haar probability measure](../definitions/grh_haar_k.md) $`dy`$.

For an invertible matrix $`A`$, put $`I_t=\{a\in I:\nu_a\geq t\}`$ and define the [weight minors](../definitions/grh_weight_minors.md)
```math
m_\nu(A)=\prod_{t\in\mathbb Z}\frac{\det A_{I_t,I_t}}{d_t(A)},\qquad d_t(A)=\begin{cases}\det A & t\leq 0,\\1 & t>0.\end{cases}
```
The empty principal minor is $`1`$, and only finitely many factors differ from $`1`$. Define the [normalized character](../definitions/grh_k_type_char.md), a class function on $`K_\varepsilon`$, by
```math
c_\nu=\int_{K_\varepsilon} |m_\nu(y)|^2\,dy,\qquad \chi_\nu(g)=\frac{\int_{K_\varepsilon} m_\nu(y^{-1}gy)\,dy}{c_\nu}.
```

There exists a Laurent polynomial $`P\in\mathbb C[X_a^{\pm1}:a\in I]`$ such that $`\chi_\nu(\mathrm{diag}(x))=P(x)`$ for every $`x\in\mathbb T^I`$, where $`\mathbb T=\{z\in\mathbb C:|z|=1\}`$. Moreover, put $`\delta_a=\#\{b\in I:\varepsilon_b=\varepsilon_a,\ l_b< l_a\}`$ and $`W_K=\{w\in\mathrm{Sym}(I):\varepsilon\circ w=\varepsilon\}`$. Then for every $`x\in\mathbb T^I`$,
```math
\left(\prod_{a\in I}\ \,\prod_{\substack{b\in I\\\varepsilon_b=\varepsilon_a,\ l_b< l_a}}(x_a-x_b)\right)\chi_\nu(\mathrm{diag}(x))
=\sum_{w\in W_K}\mathrm{sgn}(w)\prod_{a\in I}x_a^{\nu_{w(a)}+\delta_{w(a)}}.
```

## Proof

The idea: $`m_\nu`$ is a matrix coefficient $`u^{\mathsf T}R(k)v`$ of a representation $`R`$ of $`K_\varepsilon`$ in the Weyl model, and $`R`$ is irreducible. Averaging the rank-one matrix $`vu^{\mathsf T}`$ over $`K_\varepsilon`$ gives a scalar, so $`\chi_\nu=\mathrm{tr}R`$. On the torus this trace is a sum of monomials, and the Weyl identity holds block by block, because the chosen tableau sets are [standard tableau sets](../definitions/grh_is_std_tableau_set.md).

For an invertible matrix $`A`$ and a weight $`\eta`$ on its index set, write $`D_\eta(A)=m_\eta(A)`$ for the weight-minor function.

**Step 1: blocks and the shape of $`\nu`$.** For $`\tau\in\{1,-1\}`$ put $`m_\tau=\{a\in I:\varepsilon_a=\tau\}`$ and $`N_\tau=|m_\tau|`$. Since $`l`$ is injective, it is injective on $`m_\tau`$. Listing $`m_\tau`$ in increasing order of $`l`$ gives a bijection $`q_\tau\colon\{0,\dots,N_\tau-1\}\to m_\tau`$ with $`l_{q_\tau(i)}< l_{q_\tau(j)}`$ if and only if $`i< j`$. Consequently

```math
\{b\in m_\tau:l_b< l_{q_\tau(j)}\}=q_\tau(\{0,\dots,j-1\}),\qquad\text{so}\qquad \delta_{q_\tau(j)}=j. \qquad\text{(1)}
```

Put $`p_\tau(a)=N_\tau-1-q_\tau^{-1}(a)`$, a bijection $`m_\tau\to\{0,\dots,N_\tau-1\}`$. For $`k\in\mathbb N`$ let $`g_\tau(k)=\nu_{q_\tau(N_\tau-1-k)}`$ if $`k< N_\tau`$ and $`g_\tau(k)=0`$ otherwise. Let $`\kappa_\tau(k)=\max(g_\tau(k-1)-g_\tau(k),0)`$ for $`k\ge1`$ and $`\kappa_\tau(0)=0`$. Write $`\Lambda_\tau(r)=\sum_{r< h< N_\tau}\kappa_\tau(h)`$ for the [diagram weight](../definitions/grh_diagram_weight.md) $`\lambda_{N,\kappa}(\tau,r)`$ with $`N(\tau)=N_\tau`$ the [row count](../definitions/grh_rank_at.md), and put $`e_\tau=g_\tau(0)-\Lambda_\tau(0)`$.

*Claim 1.* For every $`a\in m_\tau`$, $`\nu_a=e_\tau+\Lambda_\tau(p_\tau(a))`$.

*Proof.* For $`1\le h< N_\tau`$ the indices $`q_\tau(N_\tau-h)`$ and $`q_\tau(N_\tau-1-h)`$ have sign $`\tau`$, and the second has the smaller $`l`$. By dominance, $`g_\tau(h)\le g_\tau(h-1)`$, so $`\kappa_\tau(h)=g_\tau(h-1)-g_\tau(h)`$. Telescoping, $`\Lambda_\tau(r)=g_\tau(r)-g_\tau(N_\tau-1)`$ for $`r< N_\tau`$. Hence $`e_\tau=g_\tau(N_\tau-1)`$ and $`e_\tau+\Lambda_\tau(r)=g_\tau(r)`$. With $`r=p_\tau(a)`$ we have $`N_\tau-1-r=q_\tau^{-1}(a)`$, so $`g_\tau(r)=\nu_a`$. $`\square`$

**Step 2: the block homomorphism and the representation.** For a matrix $`A`$ indexed by $`I`$, write $`A_\tau=A_{m_\tau,m_\tau}`$.

*Claim 2.* Every $`k\in K_\varepsilon`$ satisfies $`k_{ab}=0`$ whenever $`\varepsilon_a\ne\varepsilon_b`$. The map $`b(k)=(k_\tau)_\tau`$ is a group homomorphism $`K_\varepsilon\to\prod_\tau U(m_\tau)`$ with $`\det k=\prod_\tau\det k_\tau`$. Conversely, for every tuple $`(h_\tau)_\tau`$ with $`h_\tau^*h_\tau=\mathbf 1`$ there is $`y\in K_\varepsilon`$ with $`b(y)=(h_\tau)_\tau`$.

*Proof.* From $`k^*k=\mathbf 1`$ we get $`k^*=k^{-1}`$. Then $`k^*J_\varepsilon k=J_\varepsilon`$ gives $`J_\varepsilon k=kJ_\varepsilon`$, that is $`\varepsilon_ak_{ab}=k_{ab}\varepsilon_b`$, so $`k_{ab}=0`$ if $`\varepsilon_a\ne\varepsilon_b`$. Products and inverses of matrices that are block diagonal for the partition $`I=m_1\sqcup m_{-1}`$ are computed blockwise. So $`b`$ is a homomorphism, $`k_\tau^*k_\tau=(k^*k)_\tau=\mathbf 1`$, and the determinant of a block-diagonal matrix is the product of the block determinants. Conversely, let $`y`$ be the block-diagonal matrix with blocks $`h_\tau`$. Then $`y^*y=\mathbf 1`$, and $`J_\varepsilon`$ is the scalar $`\tau`$ on block $`\tau`$, so it commutes with $`y`$. Hence $`y^*J_\varepsilon y=J_\varepsilon y^*y=J_\varepsilon`$, so $`y\in U(J_\varepsilon)\cap U(\mathbf 1)=K_\varepsilon`$ and $`b(y)=(h_\tau)_\tau`$. $`\square`$

Let $`\mathcal I=I_{m,\kappa}`$ be the set of [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md) for the row sets $`m_\tau`$ and multiplicities $`\kappa_\tau`$. Let $`\rho_{\kappa,e}\colon\prod_\tau\mathrm{GL}(m_\tau,\mathbb C)\to\mathrm{Mat}_{\mathcal I}(\mathbb C)`$ be the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md), $`\rho_{\kappa,e}(h)=\prod_\tau\det(h_\tau)^{e_\tau}S_\kappa(h)`$, where $`S_\kappa`$ is the [Schur matrix](../definitions/grh_schur_2.md). Put $`R=\rho_{\kappa,e}\circ b`$.

*Claim 3.* $`R\colon K_\varepsilon\to\mathrm{Mat}_{\mathcal I}(\mathbb C)`$ is a continuous monoid homomorphism. In particular $`R(1)=\mathbf 1`$ and $`R(y^{-1})=R(y)^{-1}`$.

*Proof.* It is a composition of monoid homomorphisms (Claim 2 and the definition of $`\rho_{\kappa,e}`$), and $`K_\varepsilon`$ is a group. For continuity, let $`A=\mathbb C[X_{\tau,cd}]`$ be the polynomial ring in the entries of a generic tuple $`X=(X_\tau)`$ of square matrices indexed by $`m_\tau`$. Let $`\varphi_h\colon A\to\mathbb C`$ be evaluation at a complex tuple $`h`$. Since the row sets coincide, the hypotheses of [Schur matrices commute with extension of coefficients](grh_schur_map.md) hold trivially, and it gives $`S_\kappa(h)=\varphi_h(S^A_\kappa(X))`$ entrywise. So each entry of $`S_\kappa(h)`$ is a polynomial in the entries of $`h`$. Also $`h\mapsto\det(h_\tau)^{e_\tau}`$ is continuous on invertible tuples, and $`k\mapsto b(k)`$ is continuous. $`\square`$

**Step 3: $`D_\nu`$ as a matrix coefficient.**

*Claim 4.* For every $`k\in K_\varepsilon`$, $`D_\nu(k)=\prod_\tau D_{\nu|_{m_\tau}}(k_\tau)`$.

*Proof.* Put $`\beta=\sum_{j\in I}|\nu_j|`$, so that $`-\beta\le\nu_i\le\beta`$ for all $`i`$, and the same bounds hold for each restriction $`\nu|_{m_\tau}`$. The matrices $`k`$ and $`k_\tau`$ are invertible. By [the finite product formula for weighted principal minors](grh_weight_minors_eq_det_zpow_mul_prod.md) with $`(a,b)=(-\beta,\beta)`$,

```math
D_\nu(k)=(\det k)^{-\beta}\prod_{-\beta< t\le\beta}\det k_{I_t,I_t},\qquad D_{\nu|_{m_\tau}}(k_\tau)=(\det k_\tau)^{-\beta}\prod_{-\beta< t\le\beta}\det (k_\tau)_{I_t\cap m_\tau,I_t\cap m_\tau}.
```

The threshold sets of $`\nu|_{m_\tau}`$ are the $`I_t\cap m_\tau`$. By Claim 2, $`k_{I_t,I_t}`$ is block diagonal with blocks $`(k_\tau)_{I_t\cap m_\tau,I_t\cap m_\tau}`$, an empty block contributing $`1`$. So $`\det k_{I_t,I_t}=\prod_\tau\det(k_\tau)_{I_t\cap m_\tau,I_t\cap m_\tau}`$ and $`\det k=\prod_\tau\det k_\tau`$. Multiplying the right-hand formulas over $`\tau`$ gives the left-hand one. $`\square`$

Let $`\delta_p`$ be the [indicator array](../definitions/grh_perm_array.md) of the family $`p=(p_\tau)`$, let $`v\in\mathbb C^{\mathcal I}`$ be the [Weyl evaluation vector](../definitions/grh_weyl_eval.md) obtained by evaluating the chosen tableau basis polynomials at $`\delta_p`$, let $`G`$ be the [Weyl Gram matrix](../definitions/grh_weyl_gram_over.md) over $`\mathbb C`$, and put $`u=G^{\mathsf T}v`$. By [the Weyl representation coefficient at permutation arrays](grh_weyl_rep_coeff_eq_prod_weight_minors.md), applied to $`b(k)\in\prod_\tau\mathrm{GL}(m_\tau,\mathbb C)`$,

```math
u^{\mathsf T}R(k)v=v^{\mathsf T}G\rho_{\kappa,e}(b(k))v=\prod_\tau D_{w_\tau}(k_\tau),\qquad w_\tau(a)=e_\tau+\Lambda_\tau(p_\tau(a)).
```

By Claim 1, $`w_\tau=\nu|_{m_\tau}`$, and Claim 4 gives

```math
u^{\mathsf T}R(k)v=D_\nu(k)\qquad(k\in K_\varepsilon). \qquad\text{(2)}
```

At $`k=1`$ every principal minor of $`\mathbf 1`$ is $`1`$, so $`D_\nu(\mathbf 1)=1`$; with $`R(1)=\mathbf 1`$ this gives $`u^{\mathsf T}v=1`$.

**Step 4: averaging and Schur's lemma.** Let $`E=vu^{\mathsf T}`$, and let $`dy`$ be the Haar probability measure on $`K_\varepsilon`$. By Claim 3, $`y\mapsto R(y)ER(y^{-1})`$ is continuous on the compact group $`K_\varepsilon`$. Define the entrywise integral

```math
B=\int_{K_\varepsilon}R(y)\,E\,R(y^{-1})\,dy .
```

*Claim 5.* (a) For every linear functional $`L`$ on $`\mathrm{Mat}_{\mathcal I}(\mathbb C)`$, $`L(B)=\int L(R(y)ER(y^{-1}))\,dy`$. (b) $`BR(k)=R(k)B`$ for every $`k\in K_\varepsilon`$.

*Proof.* (a) $`L`$ is a finite linear combination of entries, and integration is linear. (b) By Claim 3, $`R(k)BR(k)^{-1}=\int R(ky)ER((ky)^{-1})\,dy`$, and left invariance of Haar measure ($`y\mapsto ky`$) turns this into $`B`$. $`\square`$

Let $`(h_\tau)_\tau`$ be any tuple with $`h_\tau^*h_\tau=\mathbf 1`$. By Claim 2 there is $`y\in K_\varepsilon`$ with $`b(y)=(h_\tau)`$. Then $`R(y)=c\,S_\kappa(h)`$ with $`c=\prod_\tau\det(h_\tau)^{e_\tau}`$, and $`c\ne0`$ because $`|\det h_\tau|=1`$. Claim 5(b) gives $`cBS_\kappa(h)=cS_\kappa(h)B`$, so $`BS_\kappa(h)=S_\kappa(h)B`$. By [Schur's lemma for tuples of unitary matrices](grh_scalar_of_commute_schur.md), $`B=z\mathbf 1`$ for some $`z\in\mathbb C`$.

**Step 5: $`\chi_\nu=\mathrm{tr}R`$.** We apply Claim 5(a) to three functionals.

- *Trace.* $`\mathrm{tr}(R(y)ER(y)^{-1})=\mathrm{tr}E=u^{\mathsf T}v=1`$, and $`dy`$ has mass $`1`$. So $`z|\mathcal I|=\mathrm{tr}B=1`$; in particular $`\mathcal I\ne\varnothing`$ and $`z=|\mathcal I|^{-1}\ne0`$.
- *Numerator.* Fix $`g\in K_\varepsilon`$ and take $`L(X)=\mathrm{tr}(R(g)X)`$. By (2) and Claim 3,

```math
D_\nu(y^{-1}gy)=u^{\mathsf T}R(y^{-1})R(g)R(y)v=\mathrm{tr}\bigl(R(g)\,R(y)vu^{\mathsf T}R(y^{-1})\bigr),
```

so $`\int D_\nu(y^{-1}gy)\,dy=\mathrm{tr}(R(g)B)=z\mathrm{tr}R(g)`$.
- *Norm.* Elements $`y\in K_\varepsilon`$ satisfy $`y^*J_\varepsilon y=J_\varepsilon`$, so [weighted principal minors of a sign-unitary inverse](grh_weight_minors_unitary_inv.md) give $`\overline{D_\nu(y)}=D_\nu(y^{-1})`$. Hence, by (2),

```math
|D_\nu(y)|^2=D_\nu(y)\,D_\nu(y^{-1})=\bigl(u^{\mathsf T}R(y)v\bigr)\bigl(u^{\mathsf T}R(y^{-1})v\bigr)=u^{\mathsf T}\bigl(R(y)ER(y^{-1})\bigr)v .
```

The integrand is continuous, so the real integral $`c_\nu`$, viewed in $`\mathbb C`$, equals the complex integral. With $`L(X)=u^{\mathsf T}Xv`$ this gives $`c_\nu=u^{\mathsf T}Bv=z\,u^{\mathsf T}v=z`$.

Therefore $`c_\nu=z\ne0`$ and

```math
\chi_\nu(g)=\frac{z\mathrm{tr}R(g)}{z}=\mathrm{tr}R(g)\qquad(g\in K_\varepsilon). \qquad\text{(3)}
```

**Step 6: the torus and polynomiality.** Let $`x\in\mathbb T^I`$. Then $`\mathrm{diag}(x)`$ is unitary and diagonal, hence commutes with $`J_\varepsilon`$, so it lies in $`K_\varepsilon`$, and $`b(\mathrm{diag}x)=(\mathrm{diag}(x|_{m_\tau}))_\tau`$. By [Schur matrices of diagonal inputs](grh_schur_diagonal.md), $`S_\kappa`$ of this tuple is diagonal, with entry $`\prod_\tau\prod_{a\in m_\tau}x_a^{\mathrm{wt}_i(\tau,a)}`$ at $`i\in\mathcal I`$. Here $`\mathrm{wt}_i`$ is the [tableau weight](../definitions/grh_tableau_weight.md). Since $`\det\mathrm{diag}(x|_{m_\tau})=\prod_{a\in m_\tau}x_a`$, (3) gives

```math
\chi_\nu(\mathrm{diag}x)=\sum_{i\in\mathcal I}\prod_\tau\prod_{a\in m_\tau}x_a^{e_\tau+\mathrm{wt}_i(\tau,a)} .
```

This is $`P(x)`$ for the Laurent polynomial $`P=\sum_{i\in\mathcal I}\prod_{a\in I}X_a^{e_{\varepsilon_a}+\mathrm{wt}_i(\varepsilon_a,a)}`$, which proves the first assertion.

**Step 7: the Weyl identity.** Fix $`x\in\mathbb T^I`$ and write $`y^\tau_j=x_{q_\tau(j)}`$ for $`j< N_\tau`$.

*Root product.* Grouping the factors by $`\tau=\varepsilon_a`$ and using (1) with $`a=q_\tau(j)`$ and $`b=q_\tau(i)`$,

```math
\prod_{a\in I}\prod_{\substack{b:\ \varepsilon_b=\varepsilon_a\\ l_b< l_a}}(x_a-x_b)=\prod_\tau\prod_{0\le i< j< N_\tau}(y^\tau_j-y^\tau_i)=\prod_\tau\det\bigl((y^\tau_i)^j\bigr)_{0\le i,j< N_\tau},
```

by the classical Vandermonde determinant formula.

*Trace factorization.* $`\mathcal I`$ is the product over $`\tau`$ of the chosen sets $`s_\tau=\mathcal T^{\mathrm{std}}(m_\tau,N_\tau,\kappa_\tau)`$ of [standard tableaux](../definitions/grh_std_tableau.md). Moreover $`\prod_{a\in m_\tau}x_a^{\mathrm{wt}_i(\tau,a)}=\prod_{h< N_\tau}\prod_{j<\kappa_\tau(h)}\prod_{c< h}x_{i_\tau(h,j,c)}=:x^{i_\tau}`$, counting each entry once. So by Step 6,

```math
\chi_\nu(\mathrm{diag}x)=\prod_\tau\Bigl(\prod_{a\in m_\tau}x_a\Bigr)^{e_\tau}\sum_{T\in s_\tau}x^T .
```

*Block identity.* The row set $`m_\tau`$ is finite. By [the chosen standard tableaux form a standard tableau set](grh_is_std_tableau_set_epsilon.md), applied to $`(m_\tau,N_\tau,\kappa_\tau)`$, the set $`s_\tau`$ selected by the [standard tableau choice](../definitions/grh_std_tableau.md) is a [standard tableau set](../definitions/grh_is_std_tableau_set.md) for $`(m_\tau,N_\tau,\kappa_\tau)`$. Apply its condition 2 with $`M=N_\tau`$, the bijection $`q_\tau`$ and $`x|_{m_\tau}`$. Here $`\ell(q)=\sum_{q< h< N_\tau}\kappa_\tau(h)=\Lambda_\tau(q)`$ and $`\ell(N_\tau)=0`$, so both [alternants](../definitions/grh_alternant.md) are given by the determinant case:

```math
\Bigl(\sum_{T\in s_\tau}x^T\Bigr)\det\bigl((y^\tau_i)^j\bigr)_{i,j< N_\tau}=\det\bigl((y^\tau_i)^{\Lambda_\tau(N_\tau-1-j)+j}\bigr)_{i,j< N_\tau}.
```

*Assembly.* Multiplying over $`\tau`$ and absorbing $`(\prod_{a\in m_\tau}x_a)^{e_\tau}=\prod_i(y^\tau_i)^{e_\tau}`$ into the rows, the left side of the asserted identity equals

```math
\prod_\tau\det\bigl((y^\tau_i)^{e_\tau+\Lambda_\tau(N_\tau-1-j)+j}\bigr)_{i,j< N_\tau}.
```

Since $`p_\tau(q_\tau(j))=N_\tau-1-j`$, Claim 1 and (1) give $`e_\tau+\Lambda_\tau(N_\tau-1-j)+j=\nu_{q_\tau(j)}+\delta_{q_\tau(j)}`$. Put $`\mu=\nu+\delta`$. Reindexing rows and columns simultaneously by $`q_\tau`$ does not change the determinant, so the $`\tau`$-factor is $`\det(x_a^{\mu_b})_{a,b\in m_\tau}`$. The product over $`\tau`$ is the determinant of the block-diagonal matrix $`C`$ on $`I`$ with $`C_{ab}=x_a^{\mu_b}`$ if $`\varepsilon_a=\varepsilon_b`$ and $`C_{ab}=0`$ otherwise. By the Leibniz formula, $`\det C=\sum_{w\in\mathrm{Sym}(I)}\mathrm{sgn}(w)\prod_aC_{a,w(a)}`$. A term is nonzero only if $`\varepsilon_{w(a)}=\varepsilon_a`$ for all $`a`$, that is $`w\in W_K`$, and then it equals $`\mathrm{sgn}(w)\prod_ax_a^{\nu_{w(a)}+\delta_{w(a)}}`$. This is the asserted identity. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/KTypeMultiplicity.lean#L43-L85)

```lean
/-- Weyl's character formula for K. For l injective, ν K-dominant for the order −l, χ_ν =
`HCParam.kTypeChar` on the diagonal torus is a Laurent polynomial and ∏(x_a−x_b)·χ_ν(x) = Σ_{w∈W_K}
sgn(w) x^{(ν+δ)∘w}; product over ε_a = ε_b, l_b < l_a, δ_a counting such b.

Known result: Weyl character and dimension formulas for U(n) and products of unitary groups. -/
lemma Orbital.weyl_character_kTypeChar (hl : l.Injective) (hν : IsKDominant ε (-l) ν) :
  (∃ P, ∀ x, ν.kTypeChar (diagTorusK x) = torusEval x P) ∧ ∀ x, torusEval x (l.rootProd Eq) *
  ν.kTypeChar (diagTorusK x) = torusEval x (alternant ε (ν + l.lowerCount Eq)) := by
  let := Classical.decEq ℤˣ; let m τ := {i // ε i = τ}
  choose q hq using (exists_equiv_fin_lt_iff (n := m ·) hl.injOn.injective)
  let p τ := (q τ).symm.trans Fin.revPerm
  let g τ := ((List.ofFn (ν <| q τ ·.rev)).getD · 0)
  let κ τ k := (g τ (k - 1) - g τ k).toNat; let e τ := g τ 0 - diagramWeight (rankAt m) κ (τ, 0)
  have h τ : ∀ i, ν i.1 = e τ + diagramWeight (rankAt m) κ (τ, p τ i) :=
    (reindex_equiv (p τ).symm).1.2 fun ⟨k, o⟩ ↦ by
    simp [p, IsKDominant] at *
    induction k with grind [hq τ (.rev ⟨_, o⟩) (.rev ⟨_ - 1, tsub_lt_of_lt o⟩)]
  let b : maxCompactU ε →* ∀ τ, GL (m τ) ℂ := .pi (blockHom ε · |>.comp (.mk' (⟨·,
    fun _ ↦ by aesop⟩) (by tauto))); let R := (weylRep κ e).comp b
  have ⟨v, w, M⟩ : ∃ v w, ∀ k, w ⬝ᵥ R k *ᵥ v = weightMinors ν k := ⟨_, _, fun k ↦ by
    erw [← dotProduct_mulVec (weylEval m κ _), weylRep_coeff_eq_prod_weightMinors p,
      weightMinors_eq_det_zpow_mul_prod (by simp) _ _ (neg_sum_abs_le_and_le_sum_abs _)]
    simp_rw [← h, weightMinors_eq_det_zpow_mul_prod (b k _).det_ne_zero _ _
      (neg_sum_abs_le_and_le_sum_abs ν ·), principalMinor_eq_det]
    rw [prod_mul_distrib, prod_zpow, prod_comm]; clear * -
    congr! <;> rw [BlockTriangular.det_fintype (b := ε)] <;> aesop (add 1% congr)⟩
  have : Continuous (R ·) := by
    simp [R, b]; fun_prop (disch := try exact (.inl <| b · _ |>.det_ne_zero))
  have ⟨B, hB, hL⟩ := exists_intertwining_mean (haarK ε) R R (vecMulVec v w)
  obtain ⟨a, d, z, ⟨⟩⟩ := fun k ↦ hL (traceLinearMap .. ∘ₗ .mulRight ℂ (R k)), hL ((toBilin'.1.flip
    w).flip v), scalar_of_commute_schur
    (exists_maxCompactU_of_blocks · · |>.elim fun y e ↦ by simpa [R, ← e] using! hB y)
  simp [mul_vecMulVec, vecMulVec_mul, vecMulVec_mulVec, ← dotProduct_mulVec, ← map_mul,
    weightMinors_unitary_inv, M, dotProduct_comm (_ *ᵥ _), conj_mul',
    ← smul_one_eq_diagonal, by simpa using M 1, -mem_maxCompactU] at a d
  simp [a, ← (mod_cast d : ν.kTypeNormSq = z), ne_of_gt, R, b, diagonal_apply, Subtype.val_inj,
    ← diagonal.eq_1, ← prod_zpow, -UnitsInt.univ, rootProd, ↓torusEval_alternant]
  use ⟨∑ i : WeylIndexFam m κ, ∏ τ, ∏ a, .single (Pi.single a.1
    (e τ + tableauWeight i τ a)) 1, by simp [mul_sum, schur_diagonal, -UnitsInt.univ]⟩, fun x ↦ ?_
  have F τ j : ({b | τ = _ ∧ l b < l (q τ j)} : Finset n) = (Iio j).map (q τ).asEmbedding :=
    ext (by simp [← hq, reindex_equiv (q τ).symm, m]; tauto)
  rw [← Fintype.prod_fiberwise ε, Fintype.prod_congr, mul_rotate', weyl_character q,
    ← prod_mul_distrib, BlockTriangular.det_fintype (by simp; order)]; simp_rw
    [det_classical, ← fun τ ↦ det_submatrix_equiv_self (R := ℂ) (q τ), reindex_equiv (q _),
    ← det_mul_column]
  rcongr; simp [(q _ _).2, lowerCount, F, h, pow_add, p, field]
  simpa [reindex_equiv (q _), (q _ _).2, F, m, (det_classical _).symm.trans (det_vandermonde _)]
    using fun _ ↦ prod_comm' (by simp)
```
