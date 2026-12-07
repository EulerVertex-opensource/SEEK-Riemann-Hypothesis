---
type: lemma
title: "Subspace-sum formulas for the Hecke polynomials at conjugate split places"
status: draft
source:
  kind: note
depends_on: [grh_hecke_fun_basic_double_coset_inv, grh_hecke_gl_eq_sum]
uses_definitions: [lib_spherical_hecke_operators_gln, grh_hecke_poly_op, grh_hecke_poly_coeff, grh_basic_coset_rep, grh_hecke_poly_eval, grh_hecke_split, grh_hecke_gl]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "heckePolyOp_eq_sum"
  module: "Lib.Weil.Unramified.HeckeTransfer"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/HeckeTransfer.lean"
  lines: "32-37"
  statement_hash: "a4e839719337"
  proof_hash: "7ded83e67b41"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ be a finite index set, put $`N=|n|`$, and let $`w`$ be a finite place of $`E`$ with conjugate place $`\bar w\ne w`$. Let $`W`$ be a complex vector space and $`\pi`$ a representation on $`W`$ of the finite adelic unitary group $`G_f(E,n)`$ for the identity Hermitian form. For $`u\in\{w,\bar w\}`$, write $`E_u`$, $`\mathcal O_u`$, and $`k_u`$ for the completion, its ring of integers, and its residue field, and put $`q_u=|k_u|`$. Write $`\iota_u`$ for the split-place embedding, the homomorphism from $`\mathrm{GL}_n(E_u)`$ to $`G_f(E,n)`$ with component $`g`$ at $`u`$, identity components away from $`u,\bar u`$, and the component at $`\bar u`$ determined by unitarity.

Let $`T_{u,j}`$ be the [Hecke operator at the split place](../definitions/grh_hecke_split.md) $`u`$, defined for any finite index set $`n`$ via the valuation-defined basic double coset $`D_{u,j}`$ of level $`j`$ in $`\mathrm{GL}_n(E_u)`$ (which for $`N\ge 1`$ and $`0\le j\le N`$ is the [basic double coset](../library/bump_automorphic_forms_representations/definitions/lib_spherical_hecke_operators_gln.md) at $`u`$ of level $`j`$, with $`\mathrm{GL}_n(\mathcal O_u)`$ of volume one, while for $`N=0`$ only $`j=0`$ occurs in the sum below and $`D_{u,0}=\{1\}`$ is the singleton identity). Write $`\mathcal H_{\pi,u}`$ for the [Hecke polynomial as an operator](../definitions/grh_hecke_poly_op.md),

```math
\mathcal H_{\pi,u}(X)=\sum_{j=0}^{N}(-X)^j q_u^{\binom j2}T_{u,j}.
```

For each $`k_w`$-linear subspace $`U\subseteq k_w^n`$, set $`d_U=\dim_{k_w}U`$ and let $`g_U`$ be the [basic coset representative](../definitions/grh_basic_coset_rep.md), the chosen element of the basic double coset at $`w`$ of level $`d_U`$ whose reduction modulo $`w`$ has kernel $`U`$. Put $`c_X(U)=(-X)^{d_U}q_w^{\binom{d_U}{2}}`$, the [Hecke polynomial coefficient](../definitions/grh_hecke_poly_coeff.md) of $`U`$, with $`q_w`$ viewed as a complex number. If $`v\in W`$ is spherical at $`w`$, equivalently if it is fixed by $`\iota_w(\mathrm{GL}_n(\mathcal O_w))`$, then for every $`X\in\mathbb C`$ both identities hold:

```math
\begin{aligned}
\mathcal H_{\pi,w}(X)v &= \sum_{U\subseteq k_w^n} c_X(U)\,\pi\bigl(\iota_w(g_U^{\mathsf T})\bigr)v,\\
\mathcal H_{\pi,\bar w}(X)v &= \sum_{U\subseteq k_w^n} c_X(U)\,\pi\bigl(\iota_w(g_U^{-1})\bigr)v.
\end{aligned}
```

Both sums range over all $`k_w`$-linear subspaces.

## Proof

Fix a spherical vector $`v`$ at $`w`$ and $`X\in\mathbb C`$. Set $`\rho=\pi\circ\iota_w`$ and $`K=\mathrm{GL}_n(\mathcal O_w)`$. By the characterization of spherical vectors at a split place as local integral fixed vectors, $`v`$ belongs to the trivial-character level space for $`\rho`$ and $`K`$, so $`\rho(k)v=v`$ for every $`k\in K`$.

For each $`0\le j\le N`$, the definition of the Hecke operator at a split place identifies $`T_{w,j}`$ with the [local Hecke operator](../definitions/grh_hecke_gl.md) $`\rho(T_j)`$. Applying [the expression of the local Hecke operator as a sum over residue-field subspaces](grh_hecke_gl_eq_sum.md) with the fixed-vector hypothesis gives

```math
T_{w,j}v=\sum_{\substack{U\subseteq k_w^n\\ d_U=j}}\rho(g_U^{\mathsf T})v.
```

For the conjugate place, let $`D_j`$ and $`D_{\bar w,j}`$ be the basic double cosets of level $`j`$ at $`w`$ and $`\bar w`$, respectively, and put $`K_{\bar w}=\mathrm{GL}_n(\mathcal O_{\bar w})`$. Let $`c\colon E_w\xrightarrow{\sim}E_{\bar w}`$ be the local CM conjugation isomorphism, and define the group isomorphism $`\alpha\colon\mathrm{GL}_n(E_w)\xrightarrow{\sim}\mathrm{GL}_n(E_{\bar w})`$ by $`\alpha(g)=c((g^{-1})^{\mathsf T})`$, with $`c`$ applied entrywise. For $`g\in\mathrm{GL}_n(E_w)`$, unitarity in $`G_f(E,n)`$ gives $`\iota_w(g)`$ component $`g`$ at $`w`$, component $`c((g^{-1})^{\mathsf T})=\alpha(g)`$ at $`\bar w`$, and identity components at all other finite places; conversely, $`\iota_{\bar w}(\alpha(g))`$ has component $`\alpha(g)`$ at $`\bar w`$, component $`c^{-1}((\alpha(g)^{-1})^{\mathsf T})=g`$ at $`w`$, and identity components elsewhere, so $`\iota_{\bar w}\circ\alpha=\iota_w`$. Because $`c`$ preserves valuations and maps $`\mathcal O_w`$ onto $`\mathcal O_{\bar w}`$, a matrix $`g\in\mathrm{GL}_n(E_w)`$ lies in $`K`$ if and only if $`\alpha(g)`$ and $`\alpha(g)^{-1}=c(g^{\mathsf T})`$ have entries in $`\mathcal O_{\bar w}`$, so $`\alpha(K)=K_{\bar w}`$. Similarly, by the valuation characterization in the definition of the [Hecke operator at the split place](../definitions/grh_hecke_split.md), a matrix $`h\in\mathrm{GL}_n(E_{\bar w})`$ belongs to $`D_{\bar w,j}`$ if and only if all entries of $`h`$ have valuation at most $`1`$, all entries of $`h^{-1}`$ have valuation at most $`\exp(1)`$, and $`v_{\bar w}(\det h)=\exp(-j)`$; setting $`h=\alpha(g)`$ and using that $`c`$ preserves valuations while transposition preserves entrywise bounds and determinant gives $`\alpha(g)\in D_{\bar w,j}`$ if and only if $`g^{-1}\in D_j`$, so $`\mathbf 1_{D_{\bar w,j}}(\alpha(g))=\mathbf 1_{D_j}(g^{-1})`$.

Since $`\alpha`$ is a group isomorphism with $`\alpha(K)=K_{\bar w}`$, it induces a bijection $`\bar\alpha\colon\mathrm{GL}_n(E_w)/K\xrightarrow{\sim}\mathrm{GL}_n(E_{\bar w})/K_{\bar w}`$, $`gK\mapsto\alpha(g)K_{\bar w}`$. For each coset $`q\in\mathrm{GL}_n(E_w)/K`$ with chosen representative $`\tilde q`$, the chosen representative $`\widetilde{\bar\alpha(q)}`$ of $`\bar\alpha(q)`$ equals $`\alpha(\tilde q k)=\alpha(\tilde q)\alpha(k)`$ for some $`k\in K`$. Right $`K_{\bar w}`$-invariance of $`D_{\bar w,j}`$ yields $`\mathbf 1_{D_{\bar w,j}}(\widetilde{\bar\alpha(q)})=\mathbf 1_{D_{\bar w,j}}(\alpha(\tilde q))=\mathbf 1_{D_j}(\tilde q^{-1})`$, while $`\iota_{\bar w}\circ\alpha=\iota_w`$ and $`\rho(k)v=v`$ yield $`\pi(\iota_{\bar w}(\widetilde{\bar\alpha(q)}))v=\rho(\tilde q)\rho(k)v=\rho(\tilde q)v`$. Reindexing the defining finitary coset sum of $`T_{\bar w,j}v`$ along $`\bar\alpha`$ therefore identifies $`T_{\bar w,j}v`$ with the Hecke operator $`\sum_{q\in\mathrm{GL}_n(E_w)/K}f(\tilde q)\,\rho(\tilde q)`$ of $`f(x)=\mathbf 1_{D_j}(x^{-1})`$, evaluated at $`v`$. Applying [the inverse basic Hecke operator as a sum over residue-field subspaces](grh_hecke_fun_basic_double_coset_inv.md) with the same fixed-vector hypothesis therefore gives

```math
T_{\bar w,j}v=\sum_{\substack{U\subseteq k_w^n\\ d_U=j}}\rho(g_U^{-1})v.
```

By the cardinality of the residue field, the norm used in the [evaluation of the Hecke polynomial](../definitions/grh_hecke_poly_eval.md) at either place is the cardinality of its residue field. By the invariance of the norm under conjugation, the norms of $`w`$ and $`\bar w`$ agree. Thus in each polynomial, after evaluating at $`v`$, the scalar multiplying the $`j`$th inner sum is $`(-X)^j q_w^{\binom j2}`$. Evaluation at $`v`$ commutes with the finite sum and scalar multiplication of endomorphisms.

The family of subspaces is finite, and the definition of $`g_U`$ places it in $`D_{d_U}`$. Hence the bound of the basic double coset level by the matrix size gives $`d_U\le N`$ for every $`U`$. Since $`d_U`$ is a natural number, the dimension classes for $`j=0,\ldots,N`$ partition the full family of subspaces. Distribute each scalar over its dimension-class sum and regroup the finite sum by $`U`$. Each subspace occurs once with scalar $`(-X)^{d_U}q_w^{\binom{d_U}{2}}=c_X(U)`$. Expanding $`\rho=\pi\circ\iota_w`$ now gives the two asserted identities.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/HeckeTransfer.lean#L32-L37)

```lean
lemma heckePolyOp_eq_sum {v} (hv : v ∈ sphericalAt π w) X : heckePolyOp π hw X v = ∑ U,
  heckePolyCoeff X U • π (atSplit hw (transposeGL (basicCosetRep U))) v ∧
  heckePolyOp π hw.star X v = ∑ U, heckePolyCoeff X U • π (atSplit hw (basicCosetRep U)⁻¹)
  v := by simp [heckePolyOp, heckePolyEval, ↓← mem_sphericalAt_iff, heckeSplit_star, *,
  heckeFun_basicDoubleCoset_inv, heckeSplit.eq_1 _ hw, heckeGL_eq_sum, sum_filter, smul_sum,
  sum_comm, heckePolyCoeff, card_ResField, le_card_of_mem_basicDoubleCoset (basicCosetRep_spec _).1]
```
