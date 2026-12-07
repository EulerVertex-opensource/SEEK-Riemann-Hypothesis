---
type: lemma
title: "Standard theta exchange with a prescribed opposite slice in even rank"
status: draft
source:
  kind: note
depends_on: [grh_exists_rapid_with_real_slice, grh_real_signs_comp_split, grh_hom_signs_sum_target, grh_is_adapted_hom_source, grh_is_rapid_datum_vac_vector, grh_weighted_norm_integral_le, grh_lintegral_weighted_norm_smul_le, grh_weighted_norm_real_heis_op_le, grh_std_exchange_of_periods, grh_theta_large_eq_apply_one_of_even_rank, grh_theta_on_real_data_box_prod_eq_mul, grh_gap_exists_section]
uses_definitions: [grh_space_2, grh_splitting, grh_is_base_adapted, grh_pair_fock, grh_is_rapid_datum, grh_real_slice, grh_std_exchange, grh_space_sum, grh_equal_rank_theta_ratio, grh_real_pair_weil, grh_real_box_prod, grh_real_coord_sum, grh_theta_integral, grh_weil_data, grh_split_tame_char, grh_l_value_prod_int, grh_theta_large, grh_theta_small, grh_std_row_datum, grh_std_col_datum, grh_represented_by, grh_rank_twist, grh_named_vector, grh_theta_on_real_data, grh_pair_theta, grh_integrated]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_stdExchange_top"
  module: "New.Exchange.RealPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/RealPair.lean"
  lines: "59-132"
  statement_hash: "1fc287cdd788"
  proof_hash: "f4887e03a4e9"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,a,b,m`$ be finite index sets. Fix pointed Hermitian spaces $`X,W_1,W,V'`$ indexed by $`m,n,a,b`$, with respective sign vectors $`r,s,t,t'`$ taking values in $`\mathbb Z^\times=\{\pm1\}`$. A pointed space has a Hermitian Gram matrix over $`E`$ and an invertible adelic frame in which that matrix becomes the diagonal sign form at every infinite place and the identity at the finite places.

Let $`D`$ be a base-adapted splitting of $`X`$ over $`W_1`$ with isotropic frames indexed by $`b`$. Let $`D_1`$ be a base-adapted splitting of $`W_1`$ over $`W`$ with isotropic frames indexed by a singleton. Here a splitting consists of two isotropic frames in duality and an orthogonal isometric copy of the smaller space, with the ranks adding accordingly. Base adaptation requires that the combined frame in the pointed adelic coordinates have orthonormal columns at each infinite place and integral entries at every finite place. Write $`D^{\mathrm{op}}`$ for the splitting obtained by interchanging the two isotropic frames. Fix a bijection $`\sigma'\colon b\sqcup(b\sqcup n)\to m`$ and assume $`|n|=2j`$ for some $`j\in\mathbb N`$.

For sign vectors $`p,q`$, write $`\mathcal F_{p,q}`$ for the [Fock space of the pair](../definitions/grh_pair_fock.md), the archimedean Fock space whose matrix-coordinate signs are $`q_i p_k`$ at each infinite place. A vector $`f`$ is rapid when all its weighted moments $`\int (1+\|u\|_\infty)^N|f(u)|\,du`$, $`N\in\mathbb N`$, are finite, with the normalized measure of the Fock model. For every integer-valued function $`\mu`$ on the infinite places of $`E`$ and every pair of rapid data $`v\in\mathcal F_{s,t'}`$ and $`v_1\in\mathcal F_{s,s}`$, there exist rapid data $`x\in\mathcal F_{r,t'\sqcup s}`$ and $`x'\in\mathcal F_{r,t'}`$ such that

```math
S_{D^{\mathrm{op}},V'}(0)(x')=v.
```

The [archimedean slice](../definitions/grh_real_slice.md) $`S_{D^{\mathrm{op}},V'}`$ is the evaluation in the mixed Schrödinger–Fock model for the induced splitting of the Hom space, here at the zero $`b\times b`$ adelic matrix. Put $`V=V'\oplus W_1`$, with the block diagonal form and frame in that order. The data $`x,x'`$ form a [standard exchange](../definitions/grh_std_exchange.md), as follows. There is one $`C\in\mathbb R`$ such that for every [split tame character](../definitions/grh_split_tame_char.md) $`\mathfrak c`$ of weight $`\mu`$ there exists $`c\in\mathbb C`$ with

```math
C|c|^2=\Pi_{\mathfrak c}(j)\,\frac{|\lambda_{\mathfrak c}|^2}{\Pi_{\mathfrak c}(j)},\qquad
\lambda_{\mathfrak c}=\theta^{\mathrm{lg}}_{\mathfrak c,W_1,W_1}\bigl(v_1,\phi^{\mathrm{col}}_{\chi_{\mathfrak c},1}\bigr)(1),
```

and, for every integral $`b\times m`$ matrix $`Z`$ over $`\prod_{w\in S_{\mathfrak c}}E_w`$, the following equality of functions on the standard adelic unitary group of $`X`$ holds:

```math
\theta^{\mathrm{lg}}_{\mathfrak c,X,V}\bigl(x,\phi^{\mathrm{row}}_{\chi_{\mathfrak c},Z}\bigr)
=c\,\theta^{\mathrm{sm}}_{\mathfrak c,X,V'}\bigl(x',\phi^{\mathrm{col}}_{\chi_{\mathfrak c},Z}\bigr).
```

Here $`S_{\mathfrak c}`$ is the tame support of $`\mathfrak c`$, $`\chi_{\mathfrak c}`$ is its local character on that product of fields, and $`\Pi_{\mathfrak c}(e)`$ is the [integer-indexed](../definitions/grh_l_value_prod_int.md) $`L`$-value product ratio at the integer $`e`$. The spaces in the [theta integrals](../definitions/grh_theta_large.md) $`\theta^{\mathrm{lg}}_{\mathfrak c}`$ and $`\theta^{\mathrm{sm}}_{\mathfrak c}`$ [↗](../definitions/grh_theta_small.md) are written as subscripts. The [standard row datum](../definitions/grh_std_row_datum.md) $`\phi^{\mathrm{row}}_{\chi_{\mathfrak c},Z}`$, for the bijection $`\sigma'`$, at a matrix $`Y`$ uses the inverse character of the determinant of the stack of $`Z`$ and $`Y`$, reindexed by $`\sigma'`$, and is zero unless the stack is integral and has integral-unit determinant. The [standard column datum](../definitions/grh_std_col_datum.md) $`\phi^{\mathrm{col}}_{\chi_{\mathfrak c},Z}`$ at $`Y`$ uses the inverse character of $`\det(ZY)`$ and is zero unless $`Y`$ is integral and $`\det(ZY)`$ is an integral unit. The offset in the standard exchange is $`\mathrm{rk}V-\mathrm{rk}X/2=j`$ because $`\mathrm{rk}X=|n|+2|b|`$. The displayed ratio $`|\lambda_{\mathfrak c}|^2/\Pi_{\mathfrak c}(j)`$ is the [equal-rank theta ratio](../definitions/grh_equal_rank_theta_ratio.md) $`\mathcal R_{W_1,\mathfrak c}(v_1)`$. Division by zero in this ratio gives zero.

## Proof

Let $`I`$ be the set of infinite places. Write $`J_0=\mathrm{diag}(t')`$, $`J=\mathrm{diag}(t'\sqcup s)`$, and let $`P=\binom{1}{0}`$ be the inclusion matrix of the first block. Thus $`P^*JP=J_0`$. On the complex matrix space with rows indexed by $`b\sqcup n`$ and columns indexed by $`b`$, put $`G(A)=A^*JA`$. The matrix $`J_0`$ is a Hermitian involution, so it is invertible. Matrix inversion is smooth near $`J_0`$ by the adjugate formula. By the global smooth extension of a real-analytic germ choose a globally smooth matrix-valued map $`\eta`$ that agrees with inversion on a neighborhood of $`J_0`$.

We next construct a globally smooth map $`k\colon\mathrm{Mat}_{(b\sqcup n)\times b}(\mathbb C)\to U(J)`$ such that, for every $`A`$ in a neighborhood of $`P`$, there is a square complex matrix $`d`$ with $`k(A)Pd=A`$. Write $`J_1=\mathrm{diag}(s)`$, so $`J=\mathrm{diag}(J_0,J_1)`$ with both $`J_0`$ and $`J_1`$ Hermitian involutions. For any $`C\in\mathrm{Mat}_{n\times b}(\mathbb C)`$, the block matrix

```math
X(C)=\begin{pmatrix}0 & -J_0C^*J_1\\ C & 0\end{pmatrix}
```

satisfies $`X(C)^*J+JX(C)=0`$, so $`\exp(X(C))\in U(J)`$. Writing $`\exp(X(C))P=\binom{U(C)}{V(C)}`$ with $`U(C)\in\mathrm{Mat}_{b\times b}(\mathbb C)`$ and $`V(C)\in\mathrm{Mat}_{n\times b}(\mathbb C)`$, we have $`U(0)=I_b`$ and $`V(0)=0`$, so $`U(C)`$ is invertible near $`C=0`$ and $`\Phi(C)=V(C)U(C)^{-1}`$ is smooth near $`0`$ with $`\Phi(0)=0`$ and Fréchet derivative $`D\Phi(0)=\mathrm{Id}`$ (since $`\exp(X(C))=I+X(C)+O(\|C\|^2)`$). By the inverse function theorem on $`\mathrm{Mat}_{n\times b}(\mathbb C)`$, there is an open neighborhood $`W_0`$ of $`0`$ on which $`\Phi`$ has a smooth inverse $`\Psi\colon W_0\to\mathrm{Mat}_{n\times b}(\mathbb C)`$ with $`\Psi(0)=0`$ and $`U(\Psi(Z))`$ invertible for all $`Z\in W_0`$. On the open neighborhood $`U_0`$ of $`P=\binom{I_b}{0}`$ consisting of block matrices $`A=\binom{A_1}{A_2}`$ with $`A_1`$ invertible and $`A_2A_1^{-1}\in W_0`$, set $`C_0(A)=\Psi(A_2A_1^{-1})`$. Then for $`A\in U_0`$, the unitary matrix $`\exp(X(C_0(A)))\in U(J)`$ satisfies $`\exp(X(C_0(A)))Pd=A`$ with $`d=U(C_0(A))^{-1}A_1`$. Choose a smooth cutoff $`\beta\colon\mathrm{Mat}_{(b\sqcup n)\times b}(\mathbb C)\to[0,1]`$ equal to $`1`$ on an open ball $`B_1\ni P`$ and supported inside $`U_0`$, extend $`C(A)=\beta(A)C_0(A)`$ by $`0`$ outside $`U_0`$, and define $`k(A)=\exp(X(C(A)))`$ globally. Then $`k`$ is smooth on all of $`\mathrm{Mat}_{(b\sqcup n)\times b}(\mathbb C)`$, takes values in $`U(J)`$ everywhere, and satisfies $`k(A)Pd=A`$ for some $`d`$ on $`B_1`$. Shrink $`B_1`$ around $`P`$ so that on $`B_1`$ the matrix $`G(A)`$ is invertible and $`\eta(G(A))=G(A)^{-1}`$. On the space of families of these rectangular matrices indexed by $`I`$, choose a smooth nonnegative cutoff $`\sigma`$ with compact support, equal to one at the constant family $`P`$, whose closed support stays in $`B_1`$ at each place. Such a cutoff exists by the smooth bump function construction on a finite-dimensional real vector space.

Define a map on individual matrices and two maps on families by

```math
z(A)=A\,\eta(G(A))\,A^*JP,\qquad Z(T)_w=z(T_w),\qquad R(Y,T)_w=k(Y_w)^{-1}T_w.
```

If $`\sigma(Z(T))\ne0`$, write $`Z(T)_w=T_w L_w`$ with $`L_w=\eta(G(T_w))T_w^*JP`$. The identity $`G(T_w L_w)=L_w^*G(T_w)L_w`$ and the invertibility of $`G(Z(T)_w)`$ imply that $`L_w`$ is invertible, by taking determinants. The Witt property gives $`Z(T)_w=k(Z(T)_w)P d_w`$ for some $`d_w`$. Set $`c_w=d_w L_w^{-1}`$. Then

```math
T_w=k(Z(T)_w)P c_w,\qquad G(T_w)=c_w^*J_0c_w.\qquad\text{(1)}
```

The Gram identity follows from $`k(Z(T)_w)\in U(J)`$ and $`P^*JP=J_0`$.

For each $`w\in I`$ put $`M_w=\max(\mu(w),0)`$, viewed as a natural number. For a family $`B`$ of complex $`b\times b`$ matrices, define

```math
f_0(B)=\sigma((PB_w)_w)\left|\prod_{w\in I}(\det B_w)^{j+M_w}\right|^2.
```

This function is smooth and nonnegative. Its support lies in the compact image of $`\mathrm{supp}\sigma`$ under the map $`Y\mapsto(P^*Y_w)_w`$, since $`P^*P=1`$. It has value one at the identity family. Identify matrix families with their vectors of coordinates in the mixed models. Applying [the existence of a rapid Fock vector with prescribed real slices and a normalized opposite slice](grh_exists_rapid_with_real_slice.md) to $`f_0`$ and $`v`$ gives a scalar $`\kappa`$ and a rapid vector $`\Lambda`$ such that

```math
S_{D^{\mathrm{op}},V'}(0)(\Lambda)=v,
\qquad \Lambda[B]_D^{V'}=\kappa f_0(B)v.\qquad\text{(2)}
```

The bracket denotes the mixed-model slice at the indicated complex matrix family. Thus, on an adelic argument, the archimedean slice uses the family of its infinite components. In (2) the real Weil operator at the identity acts as the identity.

Let $`\xi=v\boxtimes_\infty v_1`$ be the [external product of Fock vectors](../definitions/grh_real_box_prod.md) for the target decomposition $`V=V'\oplus W_1`$. The signs on the two blocks are exactly the restrictions of the Hom signs, by [Hom signs under a disjoint-union decomposition of the target](grh_hom_signs_sum_target.md) and [coordinate signs under a disjoint-union splitting](grh_real_signs_comp_split.md). To see that $`\xi`$ is rapid, express the external product as the two successive Heisenberg integrals of translates of the Gaussian vacuum $`e`$. Each coordinate inclusion preserves the sup norm. For any $`N`$, a translation by a vector $`u`$ increases the $`N`$th weighted moment by at most the factor $`(1+\|u\|_\infty)^N`$, by the [weighted norm bound for Heisenberg translations](grh_weighted_norm_real_heis_op_le.md). Applying the [weighted moment bound for a Fock-space Bochner integral](grh_weighted_norm_integral_le.md) and the [weighted-norm bound for a scaled Fock-space-valued function](grh_lintegral_weighted_norm_smul_le.md) to the two integrals gives

```math
\mathrm{mom}_N(\xi)\le \mathrm{mom}_N(e)\mathrm{mom}_N(v_1)\mathrm{mom}_N(v)<\infty.
```

The last inequality uses the rapidity hypotheses and the fact that [all weighted norms of the Fock vacuum are finite](grh_is_rapid_datum_vac_vector.md).

Write $`\omega^\infty_{j-M,0}`$ for the [determinant-twisted real Weil representation](../definitions/grh_real_pair_weil.md) on $`(W_1,V)`$ with weights $`w\mapsto j-M_w`$ and zero, and let $`R(Y,T)_w^{\rm top}=P^*R(Y,T)_w`$. Define the Fock-valued function

```math
\tau(Y,T)=\kappa\,\sigma(Y)\sigma(R(Y,T))\left(\prod_{w\in I}\det\bigl((R(Y,T)_w^{\rm top})^*\bigr)^{2M_w}\right)\omega^\infty_{j-M,0}(1,k\circ Y)\xi.
```

For $`Y=Z(T)`$, this has the form required by [the existence of sections with prescribed slices in the mixed model](grh_gap_exists_section.md). Indeed, the real pair Weil action at $`(1,k\circ Z(T))`$ is the untwisted real Weil action for left multiplication on the Hom coordinates, times the scalar $`\prod_w\det k(Z(T)_w)^{j-M_w}`$. This scalar is smooth even for negative exponents, since the determinants are nonzero. The underlying matrix action is smooth in $`T`$, as are the remaining scalar factors. In particular, $`k(A)^{-1}=Jk(A)^*J`$. Wherever the scalar is nonzero, both $`Z(T)`$ and $`R(Z(T),T)`$ belong to $`\mathrm{supp}\sigma`$. Therefore its support is contained in the compact image of $`\mathrm{supp}\sigma\times\mathrm{supp}\sigma`$ under $`(Y,Q)\mapsto(k(Y_w)Q_w)_w`$. The section theorem for the mixed model induced by $`D`$ and $`V`$ now gives a rapid $`\Phi\in\mathcal F_{r,t'\sqcup s}`$ with

```math
\Phi[T]_D^V=\tau(Z(T),T).\qquad\text{(3)}
```

We verify the hypotheses of the [standard theta exchange from a period identity for real slices](grh_std_exchange_of_periods.md) with $`\Phi,\Lambda`$, the scalar function $`\mathfrak c\mapsto\lambda_{\mathfrak c}`$, and

```math
\rho(h)=\sigma(Z((h_w^{-1}P)_w)),\qquad h\in U(J)^I.
```

This function is nonnegative and continuous. Since $`z(P)=P`$, it takes the value one at the identity and is nonzero in a neighborhood of the identity. If the slice of $`\Phi`$ at an adelic matrix is nonzero, (3) implies that $`\sigma(Z(T))\ne0`$ for its infinite matrix family $`T`$. Then (1) expresses its Gram matrix at each infinite place as $`c_w^*J_0c_w`$. By the archimedean evaluation of the adelic Gram matrix, these are the infinite components of its adelic Gram matrix for the standard form. This is the alternative of the period criterion in which the Gram matrix is [represented by a diagonal sign matrix at every infinite place](../definitions/grh_represented_by.md).

Fix a split tame character $`\mathfrak c`$ of weight $`\mu`$ and fix $`h\in U(J)^I`$. The weight of such a character is positive at every infinite place, so $`M_w=\mu(w)`$ for this verification. Set $`T^0_w=h_w^{-1}P`$ and $`Y=Z(T^0)`$. If $`\sigma(Y)\ne0`$, (1) gives $`T^0_w=k(Y_w)P u_w`$, with $`u_w^*J_0u_w=J_0`$ since $`G(T^0_w)=J_0`$. Thus $`u_w\in U(J_0)`$, since a matrix preserving a Hermitian involution belongs to its unitary group. The unitary matrix $`h_w k(Y_w)\mathrm{diag}(u_w,1)`$ fixes the first block pointwise. By the block-column criteria for the block-diagonal embeddings of unitary groups it equals $`\mathrm{diag}(1,q_w)`$ for a unitary $`q_w`$ on the second block. If $`\sigma(Y)=0`$, take $`u_w=q_w=1`$. In either case choose the pair of adelic elements with infinite parts $`u`$ and $`q^{-1}`$ and finite parts both equal to one. This pair is chosen before any of the remaining arguments of the period identity. Its block sum changes $`h`$ to the family $`H_w=\mathrm{diag}(u_w,q_w^{-1})h_w`$. When $`\sigma(Y)\ne0`$, the block factorization gives $`H_w k(Y_w)=1`$.

Let $`B\in\mathrm{GL}_b(\mathbb A_E)`$, write $`B_w`$ for its infinite components, and put $`d_w=\det B_w`$. The infinite matrix family in the large slice of the period identity is

```math
T_w=H_w^{-1}P B_w=T^0_w u_w^{-1}B_w.
```

We claim $`\tau(Z(T),T)=\tau(Y,T)`$. If $`\sigma(R(Y',T))=0`$ for every family $`Y'`$, both expressions vanish. Otherwise some $`R(Y',T)`$ belongs to the support of $`\sigma`$. Its Gram matrices are $`G(T_w)`$ because $`k(Y'_w)`$ is unitary. Consequently $`\eta(G(T_w))=G(T_w)^{-1}`$ for every $`w`$. With $`A_w=u_w^{-1}B_w`$ we have $`T_w=T_w^0 A_w`$, $`A_w`$ invertible, and $`G(T_w)=A_w^*J_0A_w`$. Substituting the inverse of this last product in $`z`$ gives

```math
z(T_w)=T^0_w A_w(A_w^*J_0A_w)^{-1}A_w^*(T^0_w)^*JP
       =T^0_w J_0^{-1}(T^0_w)^*JP=z(T^0_w).
```

The last equality uses $`G(T_w^0)=J_0`$. This proves the claim in all cases.

When $`\sigma(Y)\ne0`$, we have $`R(Y,T)_w=PB_w`$. Acting on (3) by the real Weil operator $`\omega^\infty_{j-\mu,0}(1,H)`$ cancels the operator in $`\tau(Y,T)`$ by multiplicativity, since $`H_w k(Y_w)=1`$. The resulting vector is

```math
\rho(h)\kappa\,\sigma((PB_w)_w)\left(\prod_{w\in I}\overline{d_w}^{\,2M_w}\right)(v\boxtimes_\infty v_1).\qquad\text{(4)}
```

When $`\sigma(Y)=0`$, the claim about $`\tau`$ shows that the transformed slice is zero, so (4) holds in that case as well.

View $`d=(d_w)_w`$ as an idele with finite part one. Write $`\nu`$ for the automorphic character of $`\mathfrak c`$ and $`\Delta(d)=\nu^{\rm BC}(d)(\sqrt{|d|_{\mathbb A_E}})^{|n|}`$. By the archimedean values of the base change of a character of given weight and the idele module when every finite-place valuation equals one,

```math
\Delta(d)=\prod_{w\in I}(d_w/|d_w|)^{2M_w}|d_w|^{2j}.
```

Every $`d_w`$ is nonzero. Place by place, dividing $`|d_w|^{2(j+M_w)}`$ by $`(d_w/|d_w|)^{2M_w}|d_w|^{2j}`$ gives $`\overline{d_w}^{\,2M_w}`$. Therefore (2) identifies (4) with

```math
\frac{\rho(h)}{\Delta(d)}\bigl(S_{D,V'}(B)(\Lambda)\boxtimes_\infty v_1\bigr).\qquad\text{(5)}
```

To check the period equality, put $`\gamma=\nu^{-1}\upsilon_{U(1)}^{\lfloor|n|/2\rfloor}`$, the [rank twist](../definitions/grh_rank_twist.md) of $`\nu^{-1}`$ by $`n`$, and let $`F_1=\varphi_\Psi`$ be the [named vector](../definitions/grh_named_vector.md) for $`(W_1,W_1)`$ with finite datum $`\Psi=\phi^{\mathrm{col}}_{\chi_{\mathfrak c},1}`$ read at $`S_{\mathfrak c}`$. In the large-side period of the period criterion, take the remaining arguments arbitrarily: an automorphic character $`\beta`$, a datum $`f\in\mathcal S(\mathrm{Hom}(W_1,V'))`$, an adelic $`b\times n`$ translation matrix $`A`$, and unitary points $`g`$ for $`W_1`$ and $`y`$ for $`V'`$. The large-side functional is the [theta functional on real data](../definitions/grh_theta_on_real_data.md) $`\theta^{\gamma,\gamma\beta}_{W_1,V}\bigl(f\boxtimes F_1,\binom A0,(g,y\oplus l)\bigr)`$, integrated over $`l`$ with $`W_1`$'s quotient measure. It acts on the transformed slice (5). By linearity and the [factorization of the theta term at the block matrix with zero lower block](grh_theta_on_real_data_box_prod_eq_mul.md), its integrand is the product of $`\rho(h)/\Delta(d)`$, the functional $`\theta^{\gamma,\beta}_{W_1,V'}(f,A,(g,y))`$ evaluated on $`S_{D,V'}(B)(\Lambda)`$, and the kernel

```math
\theta^{W_1,W_1}_{\gamma,\gamma}\bigl(I(v_1)F_1\bigr)(g,l).
```

Here $`\theta^{W_1,W_1}_{\gamma,\gamma}`$ is the [pair theta kernel](../definitions/grh_pair_theta.md) and $`I(v_1)`$ is the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md) of $`v_1`$. Only the kernel depends on $`l`$. Pulling out the constant factors leaves exactly $`\theta^{\mathrm{lg}}_{\mathfrak c,W_1,W_1}\bigl(v_1,\phi^{\mathrm{col}}_{\chi_{\mathfrak c},1}\bigr)(g)`$. Scalar multiplication commutes with the integral, including for a zero scalar and for a nonintegrable integrand, whose integral is zero. By the [constancy of the equal-rank theta integral in even rank](grh_theta_large_eq_apply_one_of_even_rank.md), applied with $`D_1`$, evenness of $`|n|`$, and rapidity of $`v_1`$, that last integral equals $`\lambda_{\mathfrak c}`$. This gives the required period identity with coefficient $`\rho(h)\lambda_{\mathfrak c}/\Delta(d)`$.

The period criterion now shows that $`(\Phi,\Lambda)`$ is a standard exchange with factor $`\mathfrak c\mapsto |\lambda_{\mathfrak c}|^2/\Pi_{\mathfrak c}(j)`$, exactly $`\mathcal R_{W_1,\mathfrak c}(v_1)`$. Equation (2) gives the prescribed opposite slice, so $`x=\Phi`$ and $`x'=\Lambda`$ are the required witnesses.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/RealPair.lean#L59-L132)

```lean
/-- For adapted splittings of X over W₁ (even rank) and of W₁ along a line, and rapid v, v₁,
some x, x' satisfy `StdExchange` for (X, V' ⊕ W₁, V') with factor `equalRankThetaRatio` of v₁,
and x' has slice v at 0 for the opposite splitting. -/
lemma exists_stdExchange_top {t t'} {W : Space E a t} (D₁ :
  W₁.Splitting W Unit) [IsBaseAdapted D₁] (V' : Space E b t') σ' (hn : 2 ∣ Fintype.card n) μ {v v₁ :
  PairFock ..} (hv : IsRapidDatum v) (r₁ : IsRapidDatum v₁) : ∃ x x', realSlice D.symm V' 0 x' = v ∧
  StdExchange X (V'.sum W₁) V' μ σ' x x' (equalRankThetaRatio W₁ · v₁) := by
  obtain ⟨⟨j, hj⟩, d⟩ := id hn, IsHermInvolution.det_ne_zero (signMatrix t')
  let M := Int.toNat ∘ μ
  let J := signMatrix (t' ⊕ᵥ s); let x₀ := @fromRows ℂ b n b 1 0
  have g₁ : x₀ᴴ * J * x₀ = signMatrix t' := by simp [x₀, J, ← signMatrix_sum]
  obtain ⟨⟨γ, _, eg⟩, k, _, N⟩ := exists_contDiff_eventuallyEq (f := (·⁻¹)) (x := signMatrix t')
    (by simp [Matrix.inv_def, funext₂ (adjugate_apply _), det_apply, updateRow_apply,
    prod_ite] at *; fun_prop), exists_contDiff_witt isHermitian (g₁ ▸ d)
  set S := (k · |>.1.1) with ← hk
  obtain ⟨σ, sσ, kσ, _, rσ, _⟩ := exists_contDiff_tsupport_subset (nhds_pi.le (eventually_pi fun _ :
    InfinitePlace E ↦ N.and ((by fun_prop : ContinuousAt (_ * _ * ·) _) (g₁ ▸ eg.and
    (ContinuousAt.eventually_ne (by fun_prop) d)))))
  let cuL {a} [Fintype a] : _ ≃L[ℝ] InfinitePlace E → Matrix a b ℂ :=
    (LinearEquiv.curry .. ≪≫ₗ .piCongrRight fun v ↦ .curry ..).toContinuousLinearEquiv
  let z (x : type_of% x₀) := x * (γ (xᴴ * J * x) * (xᴴ * J * x₀))
  let w (y x : InfinitePlace E → type_of% x₀) v := (k (y v))⁻¹.1.1 * x v
  have P x (h : σ (z ∘ x) ≠ 0) v : ∃ c, S ((z ∘ x) v) * x₀ * c = x v ∧ cᴴ * signMatrix t' * c =
    (x v)ᴴ * J * x v := have ⟨⟨_, e⟩, _⟩ := sσ (subset_closure h) v
    (Matrix.mul_assoc ..).symm.trans (congr($e * _).trans (mul_nonsing_inv_cancel_right _ _ (by
    simp_all [z, gram_mul (x v), -conjTranspose_mul]))) ▸ ⟨_, rfl, by rw [gram_mul _ J,
      U.gram_invariant, g₁]⟩
  have ⟨κ, Λ', r, e', l'⟩ := exists_rapid_with_realSlice D V' ((fun x ↦ σ (x₀ * x ·) * ‖∏ w,
    (x w).det ^ (j + M w)‖ ^ 2) ∘ cuL) (.mul (by fun_prop) (.norm_sq ℂ
    (by simp [det_apply]; fun_prop))) hv ((kσ.image_auto
    (cuL.symm ∘ (x₀ᴴ * · ·))).closure_of_subset fun x h ↦ ⟨_, subset_closure (left_ne_zero_of_mul
    h), by simp [x₀]⟩) (fun _ ↦ mul_nonneg (rσ ⟨_, rfl⟩).1 (sq_nonneg _)) (cuL.symm 1) (by simp [*])
  let τ y x := ((σ y * σ (w y x)) • ((∏ v, (w y x v).toRows₁ᴴ.det ^ (M v * 2)) * κ)) • realPairWeil
    (j - M ·) 0 (1, k ∘ y) (realBoxProd (realSigns_comp_split homSigns_sum_target) v v₁)
  have ⟨Φ, R, l⟩ : ∃ Φ, IsRapidDatum Φ ∧ ∀ x,
    (isAdapted_homSource D (V'.sum W₁)).mixedModel.slice (cuL.symm x) Φ = τ (z ∘ x) x := by
    simp [τ, realPairWeil, ← smul_assoc, -real_smul, zpow_sub₀, division_def, inv_eq_conj,
      reindex_equiv cuL]
    exact exists_section _ (by
      simp [w, ↓U.coe_inv IsHermInvolution.mul_self, congrFun hk, det_apply, -real_smul]
      fun_prop) (((kσ.prod kσ).image_auto (cuL.symm ∘ fun (p, q) v ↦
      S (p v) * q v)).closure_of_subset
      fun x h ↦ ⟨(z ∘ cuL x, _), closure_prod_eq.le (subset_closure (mul_ne_zero_iff.1
      (left_ne_zero_of_smul h))), by simp [S]⟩) (contDiff_pi' fun _ ↦ contDiff_pi' (by
      simp_intro _ [pairHomInf, blockDiagonal_apply, pairHom, congrFun hk]; split_ifs <;> fun_prop))
      fun N ↦ mul_ne_top (mul_ne_top (isRapidDatum_vacVector N) (r₁ N)) (hv N) ∘ eq_top_mono (by
      (repeat refine (weightedNorm_integral_le _).trans (lintegral_weightedNorm_smul_le fun _ ↦
        (weightedNorm_realHeisOp_le ..).trans ?_); rw
        [mul_comm]; gcongr) <;> simp [realCoordSum, enorm, pi_nnnorm_le_iff, nnnorm_le_pi_nnnorm])
  refine ⟨_, _, e', stdExchange_of_periods _ D D₁ _ _ hn (fun h ↦ (rσ ⟨z ∘ (h⁻¹ · |>.1.1 * x₀),
    rfl⟩).1) ((Continuous.tendsto (by fun_prop) 1).eventually_ne (by simp_all [comp_def, z,
    eg.eq_of_nhds])) R r (fun 𝔠 h ↦ ?_) (.inl fun x e w ↦ (P (atRealPlace x) (e <|
    (l (atRealPlace x)).trans <| by simp [τ, ·]) w).imp (by simp [↓← gram_map_real, J]))⟩
  lift μ to type_of% M using (𝔠.weight_pos · |>.le)
  generalize hy : z ∘ _ = y
  choose! c ec hc using hy ▸ P _
  choose! u hu using (exists_U_coe_eq <| hc · · |>.trans (g₁ ▸ U.gram_invariant ..))
  choose! q hq using fun o v ↦ (mem_range_sum (signMatrix_sum ..) (g := h v * k (y v) * U.sum
    (signMatrix_sum ..) (u v, 1)).2 isUnit).2 (by simpa [hu o, x₀, U.sum,
             ← fromCols_fromRows_eq_fromBlocks] using congr((h v).1.1 * $(ec o v)))
  use ((u, 1), q⁻¹, 1); intros
  let x v := (h⁻¹ v).1.1 * x₀ * (u⁻¹ v).1.1 * (‹GL b _›.map (delta% evalInf v)).1
  erw [l (atRealPlace _), l' (cuL.symm (atRealPlace _)), MonoidHom.prod_apply, show atRealPlace _ =
    x by ext; simp [x, x₀, ↓mul_apply, Prod.fst_sum, U.sum, blockGL], show τ _ x = τ y x by
    by_cases! i : ∀ y, σ (w y x) = 0; simp [τ, i]; congr 1
    simp_rw [← hy, comp_def, z,
      (by simpa only [w, U.gram_invariant] using sσ (subset_closure i.choose_spec) ·
      |>.2.1), x, gram_mul (_ * _), U.gram_invariant (J := J), g₁, eg.eq_of_nhds]
    simp [-val_map_apply]]
  by_cases o : σ y = 0; simp [τ, o]
  simp +zetaDelta [𝔠.hasWeight.baseChange_apply_inf, ideleAbs_eq_prod_of_v_eq_one, ← conj_mul',
    ← hu o, rep_apply_apply, ← norm_prod, thetaIntegral,
    ← map_mul, pow_mul, hj, pow_add, ← thetaLarge_eq_apply_one_of_even_rank D₁ 𝔠 hn r₁ ‹_›, congrFun
    ‹_ = _›, prod_pow, comp_def, -norm_pow, thetaOnRealData_boxProd_eq_mul, _root_.zpow_mul,
    div_pow, ↓← ec o, mul_pow, pow_right_comm _ 2, Pi.mul_def, mul_assoc, ← map_inv,
    ← mul_inv_eq_of_eq_mul (hq o _), ← Pi.one_def]
  field [prod_eq_zero_iff]
```
