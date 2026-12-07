---
type: lemma
title: "Schur matrix multiplication is equivalent to a row-substitution identity"
status: draft
source:
  kind: note
depends_on: [grh_sum_schur_smul_nabla_basis, grh_is_std_tableau_set_epsilon]
uses_definitions: [grh_schur_2, grh_row_subst, grh_nabla_combination, grh_det_pow_2, grh_schur_det_exp, grh_weyl_index_fam, grh_std_tableau, grh_is_std_tableau_set, grh_nabla_basis, grh_tableau_poly, grh_row_pos, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.vecMul_schur_eq_iff"
  module: "Lib.GLn.SchurModule.Gram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Gram.lean"
  lines: "111-113"
  statement_hash: "f78b48a7b08e"
  proof_hash: "27c9f30ef53f"
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be finite, and let $`n=(n_\tau)_{\tau\in\Phi}`$ and $`n'=(n'_\tau)_{\tau\in\Phi}`$ be families of finite row sets. Let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$. Assume that for every $`\tau\in\Phi`$, $`|n_\tau|\le |n'_\tau|`$ and $`\kappa(\tau,h)=0`$ for every natural number $`h`$ with $`|n_\tau|< h<|n'_\tau|`$.

For $`m=n`$ or $`m=n'`$, write $`P_m=R[Y_{(\tau,a),q}\mid \tau\in\Phi,\ a\in m_\tau,\ q\in\mathbb N]`$. Let $`I_{m,\kappa}`$ be the finite set of [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md). An element chooses at each $`\tau`$ a filling from the set $`\mathcal T^{\mathrm{std}}(m_\tau,|m_\tau|,\kappa_\tau)`$ of [chosen standard tableaux](../definitions/grh_std_tableau.md), the finite set selected by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](../definitions/grh_is_std_tableau_set.md), with rows in $`m_\tau`$ and $`\kappa(\tau,h)`$ columns of height $`h`$ for each $`0\le h<|m_\tau|`$. For $`i\in I_{m,\kappa}`$, let $`b_i^{R,m,\kappa}\in P_m`$ be the [blockwise product of tableau minors](../definitions/grh_nabla_basis.md): the product, over all blocks and all columns of their fillings, of the minors in the indicated rows in filling order and the first $`h`$ variable columns for a column of height $`h`$. For $`v\colon I_{m,\kappa}\to R`$, let $`\mathbf b^{R,m,\kappa}(v)=\sum_{i\in I_{m,\kappa}}v_i b_i^{R,m,\kappa}`$ be the [linear combination of the indexed products of minors](../definitions/grh_nabla_combination.md).

For any family $`z=(z_\tau)_{\tau\in\Phi}`$ of matrices over $`R`$ with rows indexed by $`n'_\tau`$ and columns by $`n_\tau`$, let $`f\mapsto f(zY)`$ be the [row substitution](../definitions/grh_row_subst.md) $`P_{n'}\to P_n`$, the $`R`$-algebra homomorphism sending $`Y_{(\tau,b),q}`$ to $`\sum_{a\in n_\tau}z_\tau(b,a)Y_{(\tau,a),q}`$. Let $`e^{\mathrm{sch}}`$ be the [Schur determinant exponent](../definitions/grh_schur_det_exp.md): $`e^{\mathrm{sch}}_\tau=\kappa(\tau,|n_\tau|)`$ if $`|n_\tau|<|n'_\tau|`$, and $`e^{\mathrm{sch}}_\tau=0`$ otherwise. Put $`D=\Delta_n^{e^{\mathrm{sch}}}=\prod_{\tau\in\Phi}(\det Y_\tau)^{e^{\mathrm{sch}}_\tau}`$, the [product of powers of block determinants](../definitions/grh_det_pow_2.md), where $`\det Y_\tau`$ is the determinant in all rows of block $`n_\tau`$, in a fixed enumeration of $`n_\tau`$, and the first $`|n_\tau|`$ columns. An empty determinant is $`1`$.

Write $`S_\kappa(z)`$ for the [Schur matrix](../definitions/grh_schur_2.md), the $`I_{n',\kappa}`$-by-$`I_{n,\kappa}`$ matrix whose row at $`i`$ is the image of $`b_i^{R,n',\kappa}(zY)`$ under the map that selects a preimage under $`v\mapsto \mathbf b^{R,n,\kappa}(v)D`$ by item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md). For every $`c\colon I_{n',\kappa}\to R`$ and $`x\colon I_{n,\kappa}\to R`$,

```math
cS_\kappa(z)=x\quad\Longleftrightarrow\quad \bigl(\mathbf b^{R,n',\kappa}(c)\bigr)(zY)=\mathbf b^{R,n,\kappa}(x)D,
```

where $`c`$ is multiplied as a row vector, so that $`(cS_\kappa(z))_j=\sum_{i\in I_{n',\kappa}}c_i S_\kappa(z)_{ij}`$.

## Proof

The [chosen standard tableaux lemma](grh_is_std_tableau_set_epsilon.md) applies in both families of blocks. For each finite row set $`m`$ drawn from either family at $`\tau`$, the one-block minor-product basis for the finite column data $`N=|m|`$ and $`k=\kappa_\tau`$ supplies a witness for the choice. Each column minor transforms under upper triangular column operations by the product of the first $`h`$ diagonal entries for its height $`h`$, so every filling's minor product has the required diagonal weight. The basis is independent over every commutative ring and spans this space, hence spans all the filling products. Its character identity gives the alternant condition for every numbering of the rows and every complex assignment to them. When $`N=0`$ the singleton consisting of the empty filling serves as the witness, since its minor product and its character are both $`1`$ and the empty alternants equal $`1`$. By item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md), the chosen sets therefore satisfy both conditions for a standard tableau set.

First, by the [Schur matrix expansion of a basis polynomial after row substitution](grh_sum_schur_smul_nabla_basis.md) (applicable since $`R`$ is a commutative ring, $`\Phi`$ and all $`n_\tau,n'_\tau`$ are finite, and the stated rank hypothesis holds), for every $`i\in I_{n',\kappa}`$ we have

```math
b_i^{R,n',\kappa}(zY)=\sum_{j\in I_{n,\kappa}}S_\kappa(z)_{ij}\,b_j^{R,n,\kappa}D\quad\text{in }P_n.
```

Since the [row substitution](../definitions/grh_row_subst.md) $`f\mapsto f(zY)`$ is an $`R`$-algebra homomorphism $`P_{n'}\to P_n`$, it is $`R`$-linear. Applying it to $`\mathbf b^{R,n',\kappa}(c)=\sum_{i\in I_{n',\kappa}}c_i\,b_i^{R,n',\kappa}`$, inserting the expansion above, and exchanging the finite sums gives

```math
\bigl(\mathbf b^{R,n',\kappa}(c)\bigr)(zY)
=\sum_{i\in I_{n',\kappa}}c_i\sum_{j\in I_{n,\kappa}}S_\kappa(z)_{ij}\,b_j^{R,n,\kappa}D
=\sum_{j\in I_{n,\kappa}}\left(\sum_{i\in I_{n',\kappa}}c_i S_\kappa(z)_{ij}\right)b_j^{R,n,\kappa}D
=\mathbf b^{R,n,\kappa}\bigl(cS_\kappa(z)\bigr)D.
```

Hence the right-hand identity in the statement reads $`\mathbf b^{R,n,\kappa}\bigl(cS_\kappa(z)\bigr)D=\mathbf b^{R,n,\kappa}(x)D`$.

Next, we show that $`\mathbf b^{R,n,\kappa}`$ is injective by proving that the family $`(b_i^{R,n,\kappa})_{i\in I_{n,\kappa}}`$ is $`R`$-linearly independent for every finite set $`\Phi`$, every commutative ring $`R`$, every family $`(n_\tau)_{\tau\in\Phi}`$ of finite sets, and every $`\kappa`$. Proceed by induction on $`|\Phi|`$. If $`\Phi=\varnothing`$, then $`I_{n,\kappa}`$ consists of the unique empty family, whose basis product is the empty product $`1\in P_n=R`$, and $`v\cdot 1=0`$ forces the single coefficient to be zero. If $`|\Phi|\ge 1`$, fix $`\tau_0\in\Phi`$ and set $`\Phi'=\Phi\setminus\{\tau_0\}`$. Restricting to $`\Phi'`$ gives a bijection $`I_{n,\kappa}\cong I_{\tilde n,\tilde\kappa}\times\mathcal T^{\mathrm{std}}(n_{\tau_0},|n_{\tau_0}|,\kappa_{\tau_0})`$, $`i\mapsto(i|_{\Phi'},i_{\tau_0})`$, where $`\tilde n=n|_{\Phi'}`$ and $`\tilde\kappa=\kappa|_{\Phi'}`$. Writing $`R'=R[Y_{(\sigma,a),q}\mid\sigma\in\Phi',\ a\in n_\sigma,\ q\in\mathbb N]`$, we identify $`P_n`$ with $`R'[Y_{(\tau_0,a),q}\mid a\in n_{\tau_0},\ q\in\mathbb N]`$, with $`b_{i'}^{R,\tilde n,\tilde\kappa}\in R'`$. By definition of the [blockwise product of tableau minors](../definitions/grh_nabla_basis.md), $`b_i^{R,n,\kappa}=b_{i'}^{R,\tilde n,\tilde\kappa}\Delta_U^{(\tau_0)}`$ when $`i\mapsto(i',U)`$, where $`\Delta_U^{(\tau_0)}`$ is the [tableau polynomial](../definitions/grh_tableau_poly.md) of $`U`$ in the variables $`Y_{(\tau_0,a),q}`$ (identified with the single-block variables $`X_{a,q}`$ via $`X_{a,q}\mapsto Y_{(\tau_0,a),q}`$). If $`\sum_{i\in I_{n,\kappa}}v_i\,b_i^{R,n,\kappa}=0`$, grouping by $`U`$ gives

```math
\sum_{U\in\mathcal T^{\mathrm{std}}(n_{\tau_0},|n_{\tau_0}|,\kappa_{\tau_0})}\left(\sum_{i'\in I_{\tilde n,\tilde\kappa}}v_{(i',U)}\,b_{i'}^{R,\tilde n,\tilde\kappa}\right)\Delta_U^{(\tau_0)}=0\quad\text{in }R'[Y_{(\tau_0,a),q}].
```

By [the chosen standard tableaux form a standard tableau set](grh_is_std_tableau_set_epsilon.md), the chosen set for the finite row set $`n_{\tau_0}`$ satisfies clause 1 of the definition of a [standard tableau set](../definitions/grh_is_std_tableau_set.md) over every commutative ring, including the polynomial coefficient ring $`R'`$. Consequently the family $`(\Delta_U^{(\tau_0)})_U`$ linearly independent over $`R'`$. Thus $`\sum_{i'\in I_{\tilde n,\tilde\kappa}}v_{(i',U)}\,b_{i'}^{R,\tilde n,\tilde\kappa}=0`$ in $`R'`$ for every $`U`$, and the induction hypothesis for $`\Phi'`$ over $`R`$ gives $`v_{(i',U)}=0`$ for all $`i',U`$. Hence $`\mathbf b^{R,n,\kappa}`$ is injective.

Finally, we show that $`D`$ is a nonzerodivisor in $`P_n`$ (so multiplication by $`D`$ is injective on $`P_n`$). For each $`\tau\in\Phi`$, let $`\mathrm{num}_\tau\colon n_\tau\xrightarrow{\sim}\{0,\ldots,|n_\tau|-1\}`$ be the [fixed numbering of rows](../definitions/grh_row_pos.md) used to define $`D`$, and define $`E((\tau,a),q)=1`$ if $`\mathrm{num}_\tau(a)=q`$ and $`0`$ otherwise. Let $`\theta\colon P_n\to P_n`$ be the $`R`$-algebra endomorphism sending each variable $`Y_{(\tau,a),q}`$ to $`E((\tau,a),q)-Y_{(\tau,a),q}`$. Since $`\theta(\theta(Y_{(\tau,a),q}))=Y_{(\tau,a),q}`$ on every generator, $`\theta`$ is an involution and hence injective. Applying $`\theta`$ and then setting all variables $`Y_{(\tau,a),q}=0`$ sends the matrix $`Y_\tau=\bigl(Y_{(\tau,\mathrm{num}_\tau^{-1}(u)),q}\bigr)_{0\le u,q<|n_\tau|}`$ to the identity matrix of size $`|n_\tau|`$. Since $`R`$-algebra homomorphisms commute with determinants (including empty determinants, which equal $`1`$), the constant term of $`\theta(\det Y_\tau)`$ is $`1`$, and therefore the constant term of $`\theta(D)=\prod_{\tau\in\Phi}\theta(\det Y_\tau)^{e^{\mathrm{sch}}_\tau}`$ is $`1`$. If $`g\in P_n`$ is nonzero and $`g\,\theta(D)=0`$, let $`d`$ be the minimal total degree of a monomial with nonzero coefficient in $`g`$ and let $`g_d\ne 0`$ be the homogeneous component of $`g`$ of degree $`d`$; then the degree-$`d`$ homogeneous component of $`g\,\theta(D)`$ is $`g_d\cdot 1=g_d\ne 0`$. All terms using positive-degree components of $`\theta(D)`$ have degree greater than $`d`$, so this contradicts $`g\,\theta(D)=0`$ over any commutative ring. Thus $`\theta(D)`$ is a nonzerodivisor in $`P_n`$. If $`fD=f'D`$ in $`P_n`$, then $`\theta(f-f')\,\theta(D)=\theta((f-f')D)=0`$, so $`\theta(f-f')=0`$ and hence $`f=f'`$ by injectivity of $`\theta`$.

If $`cS_\kappa(z)=x`$, the row expansion gives the stated polynomial identity. Conversely, from that identity and the row expansion we can cancel $`D`$ to get $`\mathbf b^{R,n,\kappa}\bigl(cS_\kappa(z)\bigr)=\mathbf b^{R,n,\kappa}(x)`$. Injectivity of the tableau coefficient map then gives $`cS_\kappa(z)=x`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Gram.lean#L111-L113)

```lean
lemma PolyRep.vecMul_schur_eq_iff {c x} : c ᵥ* schur κ z = x ↔ rowSubst z (nablaCombination κ c) =
  nablaCombination κ x * detPow R n (schurDetExp n n' κ) := (isRegular_detPow.2.comp
  nablaCombination_injective).eq_iff.symm.trans (by simp [h, vecMul_eq_sum, sum_mul]; rfl)
```
