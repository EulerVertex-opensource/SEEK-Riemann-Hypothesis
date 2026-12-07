---
type: lemma
title: "The Gram polynomial of a Weyl evaluation vector is the Weyl kernel"
status: draft
source:
  kind: note
depends_on: [grh_sum_coords_nabla_basis, grh_map_nabla_basis, grh_is_std_tableau_set_epsilon]
uses_definitions: [grh_to_poly, grh_weyl_eval, grh_weyl_kernel, grh_weyl_index_fam, grh_weyl_gram, grh_nabla_basis, grh_nabla_combination, grh_nabla_fam, grh_nabla_2, grh_borel_mul, grh_diagram_weight, grh_row_subst, grh_highest_poly, grh_tableau_poly, grh_is_std_tableau_set, grh_std_tableau]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "toPoly_weylEval"
  module: "Lib.GLn.SchurModule.Gram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Gram.lean"
  lines: "91-97"
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, let $`n_\tau`$ be a finite row set for each $`\tau\in\Phi`$, and let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$. Put $`S=\bigsqcup_{\tau\in\Phi}n_\tau`$ and let $`I_{n,\kappa}`$ be the set of [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md). For an array $`y\colon S\times\mathbb N\to R`$, let $`b^{n,\kappa}(y)\in R^{I_{n,\kappa}}`$ be the [Weyl evaluation vector](../definitions/grh_weyl_eval.md), whose coordinate at $`i`$ is the value at $`y`$ of the [blockwise product of tableau minors](../definitions/grh_nabla_basis.md) $`b_i^{R,n,\kappa}`$. Let $`\mathrm{poly}_\kappa\colon R^{I_{n,\kappa}}\to R[X_{s,c}\mid s\in S,\ c\in\mathbb N]`$ be the [map from Weyl coordinates to polynomials via the Gram matrix](../definitions/grh_to_poly.md), $`\mathrm{poly}_\kappa(\xi)=\sum_{i}(G_{n,\kappa}\xi)_i\,b_i^{R,n,\kappa}`$, with $`G_{n,\kappa}`$ the [Weyl Gram matrix](../definitions/grh_weyl_gram.md) mapped into $`R`$. Then, for every array $`y\colon S\times\mathbb N\to R`$,

```math
\mathrm{poly}_\kappa\bigl(b^{n,\kappa}(y)\bigr)=f^+_\kappa(y^{\mathsf T}X),
```

where the right-hand side is the [Weyl kernel](../definitions/grh_weyl_kernel.md) at $`y`$.

## Proof

**Notation.** Write $`D=S\times\mathbb N`$, $`N_\tau=|n_\tau|`$ and $`I=I_{n,\kappa}`$. For a commutative ring $`T`$, let $`P_T=T[X_d\mid d\in D]`$, let $`C\colon T\to P_T`$ be the constant embedding, and let $`X\colon D\to P_T`$ be the array of variables. Let $`b_i^{(T)}=b_i^{T,n,\kappa}\in P_T`$, let $`L_T\colon T^I\to P_T`$, $`L_T(\xi)=\sum_i\xi(i)b_i^{(T)}`$, be the [linear combination map](../definitions/grh_nabla_combination.md), and let $`s_T`$ be its chosen section, as in the definitions of the [Weyl Gram matrix](../definitions/grh_weyl_gram.md) and of $`\mathrm{poly}_\kappa`$. Let $`\ell=\lambda_{N,\kappa}`$ be the [diagram weight](../definitions/grh_diagram_weight.md), $`\ell(\tau,i)=\sum_{i< h< N_\tau}\kappa(\tau,h)`$. For an array $`\beta\colon\Phi\times\mathbb N\times\mathbb N\to T`$ put $`\chi(\beta)=\prod_{(\tau,i)\in\mathrm{supp}\ell}\beta_{\tau,i,i}^{\ell(\tau,i)}`$. For arrays $`y\colon D\to T`$, write $`y\cdot\beta`$ for the [row-coloured Borel product](../definitions/grh_borel_mul.md) with the colouring $`(\tau,a)\mapsto\tau`$: $`(y\cdot\beta)_{(\tau,a),j}=\sum_{i=0}^{j}y_{(\tau,a),i}\beta_{\tau,i,j}`$.

For arrays $`y,u\colon D\to T`$ define, for $`\tau\in\Phi`$ and $`p,q\in\mathbb N`$,

```math
m^\tau(y,u)_{p,q}=\sum_{a\in n_\tau}y_{(\tau,a),p}\,u_{(\tau,a),q},\qquad
k(y,u)=\prod_{\tau\in\Phi}\prod_{0\le h< N_\tau}\det\bigl(m^\tau(y,u)_{p,q}\bigr)_{0\le p,q< h}^{\kappa(\tau,h)}\in T.
```

**Claim 0 (the kernel as an expression in the entries).** (a) For every ring homomorphism $`\psi\colon T\to T'`$ of commutative rings and arrays $`y,u`$ over $`T`$, $`\psi(k(y,u))=k(\psi\circ y,\psi\circ u)`$. (b) For every array $`y\colon D\to T`$, the [Weyl kernel](../definitions/grh_weyl_kernel.md) is $`f^+_\kappa(y^{\mathsf T}X)=k(C\circ y,X)`$ in $`P_T`$.

*Proof.* (a) $`k(y,u)`$ is built from the entries of $`y`$ and $`u`$ by finite sums, products, powers and determinants; a determinant is an integer polynomial in the entries (Leibniz formula), so all of these commute with ring homomorphisms. (b) By definition, the kernel is the image of the [highest polynomial](../definitions/grh_highest_poly.md) $`f^+_{\kappa,N}=\prod_\tau\prod_{h< N_\tau}\det(X_{((\tau,p),q)})_{p,q< h}^{\kappa(\tau,h)}`$ under the $`T`$-algebra homomorphism $`\rho`$ (the [row substitution](../definitions/grh_row_subst.md)) with $`\rho(X_{((\tau,p),q)})=\sum_{a\in n_\tau}y_{(\tau,a),p}X_{(\tau,a),q}=m^\tau(C\circ y,X)_{p,q}`$ for $`p< N_\tau`$. Only rows $`p< h< N_\tau`$ occur in $`f^+_{\kappa,N}`$, and $`\rho`$ commutes with determinants, powers and products as in (a), so $`\rho(f^+_{\kappa,N})=k(C\circ y,X)`$. $`\square`$

**Claim 1 (Borel law of the kernel expression).** For every commutative ring $`T`$ and arrays $`y,u\colon D\to T`$, $`\beta\colon\Phi\times\mathbb N\times\mathbb N\to T`$,

```math
k(y\cdot\beta,u)=\chi(\beta)\,k(y,u),\qquad k(y,u\cdot\beta)=\chi(\beta)\,k(y,u).
```

*Proof.* Fix $`\tau`$ and $`h< N_\tau`$. Let $`M=(m^\tau(y,u)_{p,q})_{p,q< h}`$ and let $`B`$ be the $`h\times h`$ matrix with $`B_{i,q}=\beta_{\tau,i,q}`$ for $`i\le q`$ and $`B_{i,q}=0`$ for $`i>q`$. Every row $`(\tau,a)`$ has colour $`\tau`$, so

```math
m^\tau(y\cdot\beta,u)_{p,q}=\sum_{a\in n_\tau}\sum_{i=0}^{p}y_{(\tau,a),i}\beta_{\tau,i,p}u_{(\tau,a),q}=\sum_{i=0}^{p}\beta_{\tau,i,p}\,m^\tau(y,u)_{i,q}.
```

For $`p,q< h`$ all indices satisfy $`i\le p< h`$, so the leading $`h\times h`$ block of $`m^\tau(y\cdot\beta,u)`$ is $`B^{\mathsf T}M`$. In the same way $`m^\tau(y,u\cdot\beta)_{p,q}=\sum_{i=0}^{q}m^\tau(y,u)_{p,i}\beta_{\tau,i,q}`$, and the leading block is $`MB`$. Since $`B`$ is upper triangular, $`\det B=\prod_{i< h}\beta_{\tau,i,i}`$, and by multiplicativity of the determinant both leading determinants equal $`\bigl(\prod_{i< h}\beta_{\tau,i,i}\bigr)\det M`$. Taking the product over $`h< N_\tau`$ with exponents $`\kappa(\tau,h)`$ and over $`\tau`$, the extra factor is

```math
\prod_{\tau}\prod_{h< N_\tau}\prod_{i< h}\beta_{\tau,i,i}^{\kappa(\tau,h)}=\prod_\tau\prod_{i\in\mathbb N}\beta_{\tau,i,i}^{\sum_{i< h< N_\tau}\kappa(\tau,h)}=\prod_{(\tau,i)}\beta_{\tau,i,i}^{\ell(\tau,i)}=\chi(\beta),
```

where factors with $`\ell(\tau,i)=0`$ equal $`1`$, so only $`\mathrm{supp}\ell`$ (a finite set) contributes. $`\square`$

**Claim 2 (linear independence of the basis products).** For every commutative ring $`T`$, the family $`(b_i^{(T)})_{i\in I}`$ is linearly independent over $`T`$.

*Proof.* We prove this for all data $`(\Phi,n,\kappa)`$ by induction on $`|\Phi|`$. If $`\Phi=\varnothing`$, then $`I`$ has one element (the empty family) and its basis product is the empty product $`1`$; $`c\cdot1=0`$ forces $`c=0`$. Suppose $`|\Phi|\ge1`$, fix $`\tau_0\in\Phi`$ and put $`\Phi'=\Phi\setminus\{\tau_0\}`$. Let $`I'`$ and $`b'_{i'}`$ be the index set and the basis products for the restricted data $`(n_\sigma,\kappa_\sigma)_{\sigma\in\Phi'}`$; the factor sets $`\mathcal T^{\mathrm{std}}(n_\sigma,N_\sigma,\kappa_\sigma)`$ do not change, so $`I\cong I'\times\mathcal T^{\mathrm{std}}(n_{\tau_0},N_{\tau_0},\kappa_{\tau_0})`$, $`i\mapsto(i|_{\Phi'},i_{\tau_0})`$. The polynomial ring $`P_T`$ is $`T'[X_{((\tau_0,a),q)}\mid a\in n_{\tau_0},q\in\mathbb N]`$ with $`T'=T[X_{((\sigma,a),q)}\mid\sigma\in\Phi']`$, and $`b'_{i'}\in T'`$. By the definition of the [blockwise product](../definitions/grh_nabla_basis.md), $`b_i^{(T)}=b'_{i|_{\Phi'}}\cdot\Delta_{i_{\tau_0}}`$, where $`\Delta_U`$ is the [tableau polynomial](../definitions/grh_tableau_poly.md) of the filling $`U`$ in the variables $`X_{((\tau_0,a),q)}`$; after renaming $`X_{((\tau_0,a),q)}\mapsto Y_{a,q}`$ it is the minor product $`\Delta_U`$ over $`T'`$ of the definition of a [standard tableau set](../definitions/grh_is_std_tableau_set.md) for $`(n_{\tau_0},N_{\tau_0},\kappa_{\tau_0})`$. Suppose $`\sum_ic_ib_i^{(T)}=0`$. Then

```math
\sum_{U}\Bigl(\sum_{i'\in I'}c_{(i',U)}\,b'_{i'}\Bigr)\Delta_U=0\quad\text{in }T'[X_{((\tau_0,a),q)}],
```

the outer sum over the chosen standard tableaux $`U`$ at $`\tau_0`$. By [the chosen set is a standard tableau set](grh_is_std_tableau_set_epsilon.md), condition 1 applied to the commutative ring $`T'`$ makes the $`\Delta_U`$ linearly independent over $`T'`$, so $`\sum_{i'}c_{(i',U)}b'_{i'}=0`$ in $`T'`$ for every $`U`$. The induction hypothesis for $`\Phi'`$ (over $`T`$) gives $`c_{(i',U)}=0`$ for all $`i',U`$. $`\square`$

**Step 1 (universal expansion).** Let $`A=\mathbb Z[Y_d\mid d\in D]`$ and $`K=f^+_\kappa(Y^{\mathsf T}X)=k(C\circ Y,X)\in P_A`$ (Claim 0(b)), the kernel at the universal array $`Y`$. We show $`K\in\nabla_{A,n,\kappa}`$, the [module of Borel semi-invariants](../definitions/grh_nabla_fam.md) in the variables $`X`$. By the definition of $`\nabla_c(\ell)`$ [↗](../definitions/grh_nabla_2.md) with colouring $`(\tau,a)\mapsto\tau`$ and weight $`\ell`$, we must show $`\sigma(K)=\chi(\beta)K`$ in $`A[\beta][X]`$, where $`\beta_{\tau,i,j}`$ are indeterminates and $`\sigma\colon P_A\to A[\beta][X]`$ is the $`A`$-algebra homomorphism with $`\sigma(X)=X\cdot\beta`$. By Claim 0(a) applied to $`\sigma`$ (which fixes the constants), $`\sigma(K)=k(C\circ Y,X\cdot\beta)`$, and by Claim 1 this is $`\chi(\beta)k(C\circ Y,X)=\chi(\beta)K`$. Hence, by [the coordinate expansion of Borel semi-invariants](grh_sum_coords_nabla_basis.md) over $`A`$, with $`a_i=s_A(K)(i)\in A`$,

```math
K=\sum_{i\in I}a_i\,b_i^{(A)}.\qquad\text{(1)}
```

**Step 2 (the coordinates are semi-invariant in $`Y`$).** Let $`T'=\mathbb Z[\beta][Y]`$, let $`\psi_1\colon A\to T'`$ be the ring homomorphism $`f\mapsto f(Y\cdot\beta)`$ and $`\psi_2\colon A\to T'`$ the coefficient extension. Apply the induced coefficient maps $`(\psi_k)_*\colon P_A\to P_{T'}`$ to (1). By [the coefficient map on basis products](grh_map_nabla_basis.md), $`(\psi_k)_*b_i^{(A)}=b_i^{(T')}`$. By Claim 0(a), $`(\psi_1)_*K=k(C\circ(Y\cdot\beta),X)=k((C\circ Y)\cdot(C\circ\beta),X)`$ and $`(\psi_2)_*K=k(C\circ Y,X)`$, so Claim 1 over $`P_{T'}`$ gives $`(\psi_1)_*K=C(\chi(\beta))\,(\psi_2)_*K`$. Subtracting the two expansions,

```math
\sum_{i\in I}\bigl(\psi_1(a_i)-\chi(\beta)\psi_2(a_i)\bigr)\,b_i^{(T')}=0\quad\text{in }P_{T'}.
```

By Claim 2 over $`T'`$, $`a_i(Y\cdot\beta)=\chi(\beta)\,a_i(Y)`$ in $`\mathbb Z[\beta][Y]`$ for every $`i`$. This is exactly the condition $`a_i\in\nabla_{\mathbb Z,n,\kappa}`$ (colouring $`(\tau,a)\mapsto\tau`$, weight $`\ell`$, variables $`Y`$).

**Step 3 (the Gram matrix appears).** By [the coordinate expansion](grh_sum_coords_nabla_basis.md) over $`\mathbb Z`$, $`a_i=\sum_{j\in I}s_{\mathbb Z}(a_i)(j)\,b_j^{(\mathbb Z)}(Y)`$ in $`A`$. By definition of the [Weyl Gram matrix](../definitions/grh_weyl_gram.md), $`(G_{n,\kappa})_{ij}=s_{\mathbb Z}(s_A(K)(i))(j)=s_{\mathbb Z}(a_i)(j)`$. Substituting into (1),

```math
K=\sum_{i\in I}\Bigl(\sum_{j\in I}(G_{n,\kappa})_{ij}\,b_j^{(\mathbb Z)}(Y)\Bigr)b_i^{(A)}\quad\text{in }P_A.\qquad\text{(2)}
```

**Step 4 (specialization at $`y`$).** Let $`\varepsilon\colon A\to R`$ be the ring homomorphism with $`\varepsilon(Y_d)=y_d`$, and apply $`\varepsilon_*\colon P_A\to P_R`$ to (2). On the left, Claim 0 gives $`\varepsilon_*K=k(C\circ y,X)=f^+_\kappa(y^{\mathsf T}X)`$. On the right, $`\varepsilon_*b_i^{(A)}=b_i^{(R)}`$ by [the coefficient map lemma](grh_map_nabla_basis.md), and each integer $`(G_{n,\kappa})_{ij}`$ goes to its image in $`R`$. Finally, $`\varepsilon`$ and $`\mathrm{ev}_y\circ\iota_*`$ (with $`\iota\colon\mathbb Z\to R`$) are ring homomorphisms $`\mathbb Z[Y]\to R`$ agreeing on every $`Y_d`$, so they coincide; with $`\iota_*b_j^{(\mathbb Z)}=b_j^{(R)}`$ (again the coefficient map lemma) this gives $`\varepsilon(b_j^{(\mathbb Z)}(Y))=\mathrm{ev}_y(b_j^{(R)})=b^{n,\kappa}(y)_j`$, the coordinate of the [Weyl evaluation vector](../definitions/grh_weyl_eval.md). Therefore

```math
f^+_\kappa(y^{\mathsf T}X)=\sum_{i\in I}\Bigl(\sum_{j\in I}(G_{n,\kappa})_{ij}\,b^{n,\kappa}(y)_j\Bigr)b_i^{(R)}=\mathrm{poly}_\kappa\bigl(b^{n,\kappa}(y)\bigr)
```

by the definition of $`\mathrm{poly}_\kappa`$ [↗](../definitions/grh_to_poly.md). $`\blacksquare`$

## Formalization

```lean
/-- The polynomial attached by the Gram matrix to the evaluation vector ev_y is the kernel x ↦
f(yᵀx), f the highest weight product of leading minors. -/
@[simp] lemma toPoly_weylEval : toPoly n κ (weylEval n κ y) = weylKernel n κ
  y
```
