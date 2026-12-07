---
type: lemma
title: "Identification of the Schur matrix from row expansions"
status: draft
source:
  kind: note
depends_on: [grh_is_std_tableau_set_epsilon]
uses_definitions: [grh_nabla_basis, grh_det_pow_2, grh_schur_det_exp, grh_row_subst, grh_schur_2, grh_weyl_index_fam, grh_is_std_tableau_set, grh_tableau_poly, grh_row_pos]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.schur_eq_of_expansion"
  module: "Lib.GLn.SchurModule.SchurMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurMatrix.lean"
  lines: "112-115"
  statement_hash: "d6eea9bd6973"
  proof_hash: "22150ec95650"
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite index set, and let $`n=(n_\tau)_{\tau\in\Phi}`$ and $`n'=(n'_\tau)_{\tau\in\Phi}`$ be families of finite sets. Fix $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$. For $`m=n,n'`$, write $`I_m=I_{m,\kappa}`$ for the [index set of families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md). An element of $`I_m`$ chooses, for each $`\tau`$, a filling from the finite set chosen for the condition of being a [standard tableau set](../definitions/grh_is_std_tableau_set.md) for row set $`m_\tau`$, height bound $`|m_\tau|`$, and multiplicities $`\kappa_\tau`$. Such a filling has $`\kappa_\tau(h)`$ columns of height $`h`$ for each $`0\le h<|m_\tau|`$, with each column an $`h`$-tuple of rows. Write $`B_{m,j}=b_j^{R,m,\kappa}`$ for the [blockwise product of tableau minors](../definitions/grh_nabla_basis.md) indexed by $`j\in I_m`$, in the variables $`y^{(m)}_{(\tau,a),\ell}`$ with $`a\in m_\tau`$ and $`\ell\in\mathbb N`$. It is the product over all places and filling columns of the minors formed from the ordered rows of the filling column and the first $`h`$ variable columns for a filling column of height $`h`$.

Let $`M\in R^{I_{n'}\times I_n}`$ and let $`z=(z_\tau)_{\tau\in\Phi}`$ with $`z_\tau\in R^{n'_\tau\times n_\tau}`$. Let $`D=\Delta_n^{e^{\mathrm{sch}}}`$ be the [product of powers of block determinants](../definitions/grh_det_pow_2.md) with the [Schur determinant exponents](../definitions/grh_schur_det_exp.md) $`e^{\mathrm{sch}}_\tau`$. Thus $`D=\prod_{\tau\in\Phi}\Delta_\tau^{d_\tau}`$, where $`\Delta_\tau`$ uses all rows of block $`n_\tau`$ in the chosen enumeration and the first $`|n_\tau|`$ columns, and $`d_\tau=e^{\mathrm{sch}}_\tau=\kappa_\tau(|n_\tau|)`$ if $`|n_\tau|<|n'_\tau|`$ and $`d_\tau=0`$ otherwise. Let $`f\mapsto f(zy)`$ be the [row substitution](../definitions/grh_row_subst.md), the $`R`$-algebra homomorphism that sends $`y^{(n')}_{(\tau,b),\ell}`$ to $`\sum_{a\in n_\tau}z_\tau(b,a)y^{(n)}_{(\tau,a),\ell}`$. Put $`L(c)=\sum_{j\in I_n}c(j)B_{n,j}D`$ for $`c\in R^{I_n}`$. By definition, row $`i`$ of the [Schur matrix](../definitions/grh_schur_2.md) $`S_\kappa(z)`$ is obtained by applying a chosen section $`\sigma_L`$ of $`L`$ to $`B_{n',i}(zy)`$: $`\sigma_L`$ selects a preimage on the image of $`L`$ (so $`L(\sigma_L(p))=p`$ there) and an arbitrary coefficient vector elsewhere.

Suppose that for every $`i\in I_{n'}`$,
```math
\sum_{j\in I_n} M_{ij}B_{n,j}D=B_{n',i}(zy).
```
Then $`S_\kappa(z)=M`$.

## Proof

By hypothesis, for every $`i\in I_{n'}`$ the polynomial $`B_{n',i}(zy)`$ equals $`L(M_{i,\cdot})`$ (where $`M_{i,\cdot}`$ denotes row $`i`$ of $`M`$) and therefore lies in the image of $`L`$. By the defining property of the chosen section $`\sigma_L`$, row $`i`$ of $`S_\kappa(z)`$, namely $`\sigma_L(B_{n',i}(zy))`$, and row $`i`$ of $`M`$ are both preimages of $`B_{n',i}(zy)`$ under $`L`$. To deduce that $`S_\kappa(z)=M`$, it suffices to show that $`L`$ is injective, i.e., that the family $`(B_{n,j}D)_{j\in I_n}`$ is linearly independent over $`R`$.

**Step 1 (unweighted linear independence).** We prove by induction on $`|\Psi|`$ that for every commutative ring $`A`$, every finite index set $`\Psi`$, every family $`u=(u_\sigma)_{\sigma\in\Psi}`$ of finite sets, and every $`\mu\colon\Psi\to(\mathbb N\to\mathbb N)`$, the family $`(b_j^{A,u,\mu})_{j\in I_{u,\mu}}`$ is $`A`$-linearly independent in the polynomial ring $`P_{A,u}=A[y_{(\sigma,a),\ell}\mid \sigma\in\Psi,\,a\in u_\sigma,\,\ell\in\mathbb N]`$.

If $`|\Psi|=0`$, then $`\Psi=\varnothing`$, $`I_{u,\mu}`$ consists of the unique empty family $`j_0`$, and $`b_{j_0}^{A,u,\mu}=1`$ (an empty product). If $`c\cdot 1=0`$ in $`P_{A,u}`$ for $`c\in A`$, taking the constant coefficient gives $`c=0`$.

Now suppose $`|\Psi|=k+1`$ and fix $`\tau\in\Psi`$. Put $`\Psi'=\Psi\setminus\{\tau\}`$, $`u'=u|_{\Psi'}`$, and $`\mu'=\mu|_{\Psi'}`$. Write $`A_\tau=A[y_{a,\ell}\mid a\in u_\tau,\,\ell\in\mathbb N]`$ and $`P'_{A_\tau}=A_\tau[y_{(\sigma,a),\ell}\mid \sigma\in\Psi',\,a\in u_\sigma,\,\ell\in\mathbb N]`$, and let $`\psi\colon P_{A,u}\to P'_{A_\tau}`$ be the $`A`$-algebra homomorphism sending $`y_{(\tau,a),\ell}`$ to the constant $`y_{a,\ell}\in A_\tau`$ and $`y_{(\sigma,a),\ell}`$ to $`y_{(\sigma,a),\ell}`$ for $`\sigma\in\Psi'`$. Let $`\mathcal T_\tau`$ denote the finite set of tableaux chosen for $`(u_\tau,|u_\tau|,\mu_\tau)`$. Since the factor sets at each $`\sigma\in\Psi'`$ are unchanged, $`j\mapsto (j_\tau,j|_{\Psi'})`$ is a bijection $`I_{u,\mu}\xrightarrow{\sim}\mathcal T_\tau\times I_{u',\mu'}`$. Because $`\psi`$ is an $`A`$-algebra homomorphism and hence preserves products and determinants, for every $`j\in I_{u,\mu}`$ with $`T=j_\tau`$ and $`j'=j|_{\Psi'}`$ we have

```math
\psi\bigl(b_j^{A,u,\mu}\bigr)=\Delta_T\cdot b_{j'}^{A_\tau,u',\mu'},
```

where $`\Delta_T\in A_\tau`$ is the [tableau polynomial](../definitions/grh_tableau_poly.md) of $`T`$ over $`A`$ (with the identity row map) and $`b_{j'}^{A_\tau,u',\mu'}\in P'_{A_\tau}`$ is the blockwise product over $`A_\tau`$ for $`(\Psi',u',\mu')`$. Suppose $`\sum_{j\in I_{u,\mu}} c_j b_j^{A,u,\mu}=0`$ in $`P_{A,u}`$ with $`c_j\in A`$. Writing $`c_{(T,j')}`$ for the coefficient at the unique $`j`$ with $`j_\tau=T`$ and $`j|_{\Psi'}=j'`$, applying $`\psi`$ gives

```math
\sum_{j'\in I_{u',\mu'}}\Bigl(\sum_{T\in\mathcal T_\tau} c_{(T,j')}\,\Delta_T\Bigr)b_{j'}^{A_\tau,u',\mu'}=0\quad\text{in }P'_{A_\tau}.
```

By the induction hypothesis applied to $`\Psi'`$ (which has cardinality $`k`$) over the commutative ring $`A_\tau`$, the family $`(b_{j'}^{A_\tau,u',\mu'})_{j'\in I_{u',\mu'}}`$ is $`A_\tau`$-linearly independent, so $`\sum_{T\in\mathcal T_\tau} c_{(T,j')}\,\Delta_T=0`$ in $`A_\tau`$ for every $`j'\in I_{u',\mu'}`$. Since $`u_\tau`$ is finite, [the chosen standard tableaux form a standard tableau set](grh_is_std_tableau_set_epsilon.md) applies to $`(u_\tau,|u_\tau|,\mu_\tau)`$ and guarantees that $`\mathcal T_\tau`$ is a [standard tableau set](../definitions/grh_is_std_tableau_set.md). By condition 1 of that definition over the commutative ring $`A`$, the family $`(\Delta_T)_{T\in\mathcal T_\tau}`$ is $`A`$-linearly independent in $`A_\tau`$. Therefore $`c_{(T,j')}=0`$ for all $`T\in\mathcal T_\tau`$ and $`j'\in I_{u',\mu'}`$.

Applying this result to $`(A,\Psi,u,\mu)=(R,\Phi,n,\kappa)`$, the family $`(B_{n,j})_{j\in I_n}`$ is linearly independent over $`R`$.

**Step 2 (multiplication by $`D`$ is injective).** Write $`P_n=R[y^{(n)}_{(\tau,a),\ell}\mid \tau\in\Phi,\,a\in n_\tau,\,\ell\in\mathbb N]`$. For each $`\tau\in\Phi`$, let $`\mathrm{num}_\tau\colon n_\tau\xrightarrow{\sim}\{0,\dots,|n_\tau|-1\}`$ be the [fixed numbering of rows](../definitions/grh_row_pos.md) at $`\tau`$, with inverse $`b_\tau=\mathrm{num}_\tau^{-1}`$, so that $`\Delta_\tau=\det\bigl(y^{(n)}_{(\tau,b_\tau(r)),\,\ell}\bigr)_{0\le r,\ell<|n_\tau|}`$. Let $`\theta\colon P_n\to P_n`$ be the $`R`$-algebra endomorphism sending each variable $`y^{(n)}_{(\tau,a),\ell}`$ to $`\delta_{\mathrm{num}_\tau(a),\,\ell}-y^{(n)}_{(\tau,a),\ell}`$, where $`\delta_{\mathrm{num}_\tau(a),\,\ell}\in R`$ equals $`1`$ if $`\mathrm{num}_\tau(a)=\ell`$ and $`0`$ otherwise. Since $`\theta`$ fixes $`R`$, we have

```math
\theta\bigl(\theta(y^{(n)}_{(\tau,a),\ell})\bigr)=\delta_{\mathrm{num}_\tau(a),\,\ell}-\bigl(\delta_{\mathrm{num}_\tau(a),\,\ell}-y^{(n)}_{(\tau,a),\ell}\bigr)=y^{(n)}_{(\tau,a),\ell}
```

for every variable, so $`\theta\circ\theta=\mathrm{id}_{P_n}`$; in particular, $`\theta`$ is injective.

Let $`\widehat{P}_n=R\llbracket y^{(n)}_{(\tau,a),\ell}\mid \tau\in\Phi,\,a\in n_\tau,\,\ell\in\mathbb N\rrbracket`$ be the formal power series ring over $`R`$ in the same variables, and let $`\iota\colon P_n\hookrightarrow\widehat{P}_n`$ be the canonical inclusion, which is an injective $`R`$-algebra homomorphism. Then $`\varphi=\iota\circ\theta\colon P_n\to\widehat{P}_n`$ is an injective $`R`$-algebra homomorphism. Let $`\mathrm{ct}\colon\widehat{P}_n\to R`$ be the constant-coefficient ring homomorphism. For every $`\tau\in\Phi`$ and $`0\le r,\ell<|n_\tau|`$, since $`\mathrm{num}_\tau(b_\tau(r))=r`$, we have $`\mathrm{ct}\bigl(\varphi(y^{(n)}_{(\tau,b_\tau(r)),\,\ell})\bigr)=\delta_{r,\ell}`$. Because $`\mathrm{ct}\circ\varphi`$ is a ring homomorphism, it preserves determinants, powers, and products, so $`\mathrm{ct}\bigl(\varphi(\Delta_\tau)\bigr)=\det(I_{|n_\tau|})=1`$ (with the empty determinant equal to $`1`$ when $`|n_\tau|=0`$), and hence

```math
\mathrm{ct}\bigl(\varphi(D)\bigr)=\prod_{\tau\in\Phi}\mathrm{ct}\bigl(\varphi(\Delta_\tau)\bigr)^{d_\tau}=1.
```

Any formal power series $`F\in\widehat{P}_n`$ with constant term $`f_0=1`$ is a non-zero-divisor in $`\widehat{P}_n`$: if $`G\in\widehat{P}_n`$ is nonzero and $`GF=0`$, choose a multi-index $`\alpha`$ (a finitely supported function from the variable set to $`\mathbb N`$) of minimal total degree $`|\alpha|=\sum_v\alpha(v)`$ for which the coefficient $`g_\alpha`$ of $`y^\alpha`$ in $`G`$ is nonzero. In the $`\alpha`$-coefficient

```math
0=\sum_{\beta+\gamma=\alpha} g_\beta f_\gamma
```

of $`GF`$, every term with $`\gamma\neq 0`$ satisfies $`|\beta|=|\alpha|-|\gamma|<|\alpha|`$ and hence has $`g_\beta=0`$ by minimality of $`|\alpha|`$. Only the term $`\beta=\alpha`$, $`\gamma=0`$ survives, giving $`0=g_\alpha f_0=g_\alpha`$, a contradiction. Applying this to $`F=\varphi(D)`$, if $`p\in P_n`$ satisfies $`pD=0`$, then $`\varphi(p)\varphi(D)=\varphi(pD)=0`$ in $`\widehat{P}_n`$, whence $`\varphi(p)=0`$ and therefore $`p=0`$ by injectivity of $`\varphi`$. Thus multiplication by $`D`$ is injective on $`P_n`$.

**Step 3 (conclusion).** Suppose $`c\in R^{I_n}`$ satisfies $`L(c)=0`$, i.e., $`\bigl(\sum_{j\in I_n} c(j)B_{n,j}\bigr)D=0`$ in $`P_n`$. By Step 2, $`\sum_{j\in I_n} c(j)B_{n,j}=0`$, and by Step 1 this forces $`c(j)=0`$ for all $`j\in I_n`$, so $`c=0`$. Since $`L`$ is $`R`$-linear, $`L`$ is injective. Consequently, row $`i`$ of $`S_\kappa(z)`$ equals row $`i`$ of $`M`$ for every $`i\in I_{n'}`$, and thus $`S_\kappa(z)=M`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurMatrix.lean#L112-L115)

```lean
lemma PolyRep.schur_eq_of_expansion {z} (h : ∀ i, ∑ j, M i j • (nablaBasis R n κ j * detPow R n
  (schurDetExp n n' κ)) = rowSubst z (nablaBasis R n' κ i)) : schur κ z = M := funext fun i ↦
  (linearIndependent_nablaBasis_mul_detPow _).fintypeLinearCombination_injective
  (.trans (invFun_eq ⟨_, h i⟩) (h i).symm)
```
