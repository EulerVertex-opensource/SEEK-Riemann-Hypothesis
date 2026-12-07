---
type: lemma
title: "Equivariance of harmonic Fock vectors under the real Weil representation"
status: draft
source:
  kind: note
depends_on: [grh_real_pair_weil_fock_letters, grh_weyl_rep_map, grh_real_pair_weil_poly_vector, grh_poly_vector_injective, grh_gap_to_poly_schur, grh_is_std_tableau_set_epsilon, grh_weyl_gram_mul_schur]
uses_definitions: [grh_real_pair_weil, grh_harmonic_poly, grh_conj_weyl_rep, grh_aux_pair_det_exp, grh_mixed_cartan_embedding, grh_letter_poly, grh_aux_pair_2, grh_aux_pair_kappa, grh_weyl_index, grh_weyl_rep, grh_poly_vector, grh_fock_letters, grh_row_subst, grh_schur_2, grh_to_poly, grh_fits_ranks, grh_schur_det_exp, grh_tensor_poly, grh_mixed_cartan, grh_neg_count, grh_is_std_tableau_set, grh_kronecker_pi, grh_nabla_basis, grh_perm_array, grh_weyl_eval, grh_weyl_gram, grh_weyl_kernel]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.realPairWeil_harmonicPoly"
  module: "New.Forms.AuxiliaryPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Forms/AuxiliaryPair.lean"
  lines: "106-115"
  statement_hash: "6e2989c97b39"
  proof_hash: "520b167bc495"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`\Phi`$ be its set of infinite places. Let $`r,n`$ be finite index sets and let $`O`$ be an auxiliary pair for $`E`$ with index sets $`r`$ and $`n`$. Write $`s=\varepsilon_O\colon r\to\{1,-1\}`$ and $`k^+=k^+_O`$, $`k^-=k^-_O`$, both functions $`\Phi\times\mathbb N\to\mathbb N`$. Define the mixed column data $`\lambda`$, the determinant exponent $`e`$, and the integer $`d`$ by

```math
\lambda_\tau(h)=k^+_\tau(h)+k^-_\tau(\max\{|n|-h,0\}),\qquad
e_\tau=-\sum_{1\le h<|n|}k^-_\tau(h),\qquad
d=|\{a\in r:s(a)=-1\}|.
```

For column data $`k`$, let $`I(k)=I^{\mathrm{Weyl}}(n,k)`$ be the finite set of families, indexed by $`\Phi`$, of chosen standard fillings on $`n`$ with column multiplicities $`k_\tau(h)`$ at heights $`0\le h<|n|`$.

Let $`\gamma'\colon\Phi\to\mathbb Z`$ be arbitrary, let $`y\in\prod_{\tau\in\Phi}U(I_n)`$, where $`I_n`$ is the identity matrix on $`n`$, and let $`\xi\in\mathbb C^{I(\lambda)}`$. Write $`\rho(y)`$ for the linear action on these coordinates by the matrix $`\rho^{\mathrm{Weyl}}(\lambda,e)(\overline y)`$, with entrywise conjugation at each place. Write $`P_\eta=P_O^{\mathrm{harm}}(\eta)`$ and $`v_Q`$ for the Fock vector of a polynomial $`Q`$ in the variables $`X_{\tau,i,a}`$ indexed by $`\Phi\times n\times r`$. In this Fock model,

```math
v_Q(z)=Q(\zeta_s(z))\exp\!\left(-\frac12\sum_{\tau,i,a}|z_{\tau,i,a}|^2\right),\qquad
\zeta_s(z)_{\tau,i,a}=\begin{cases}
\overline{z_{\tau,i,a}}&s(a)=1,\\
z_{\tau,i,a}&s(a)=-1.
\end{cases}
```

Let $`\omega_{d,\gamma'}`$ be the archimedean pair Weil representation for the sign vectors $`s`$ and the all-positive vector on $`n`$, with first weight the constant function $`\tau\mapsto d`$ and second weight $`\gamma'`$. Then, with conjugation of coordinate vectors taken pointwise,

```math
\omega_{d,\gamma'}(1,y)v_{P_{\overline\xi}}
=v_{P_{\overline{\rho(y)\xi}}}.
```

## Proof

Write $`m=|n|`$ and $`I_k=I(k)`$. For column data $`k`$, write $`b_{k,i}`$ for the chosen blockwise products of tableau minors ([Blockwise product of tableau minors](../definitions/grh_nabla_basis.md)), $`b_k(Y)`$ for their column vector of evaluations at an array $`Y`$ ([Evaluation of Weyl basis minor products](../definitions/grh_weyl_eval.md)), and $`C_k(u)=\sum_i u_i b_{k,i}`$ for the associated linear combination. By the [standard tableau spanning result](grh_is_std_tableau_set_epsilon.md) and the definition of [Standard tableau sets](../definitions/grh_is_std_tableau_set.md), at each place the chosen standard products span all filling products of the specified multiplicities and are linearly independent over any commutative coefficient ring. The products over places span by expanding separately in each block and multiplying. For independence, regard the variables of all other blocks as coefficients and apply the one-block independence successively. All products use only the first $`m`$ columns.

Over an infinite field, the vectors $`b_k(Y)`$ for invertible square blocks $`Y_\tau`$ span the coordinate space. Indeed, a linear form annihilating these vectors gives a polynomial vanishing on every invertible family. Multiplying that polynomial by $`\prod_\tau\det Y_\tau`$ makes it vanish on the whole space of matrices. The product is therefore the zero polynomial, so independence of the $`b_{k,i}`$ makes the linear form zero.

For a square family $`z`$, let $`R_z f(Y)=f(zY)`$ and write $`S_k(z)`$ for the [Schur matrix](../definitions/grh_schur_2.md). Its Schur determinant exponent is zero because both row families are $`n`$. Row multilinearity expands $`R_z b_{k,i}`$ into filling products with the same counts, since each term uses rows from the same block and retains the first columns and the height of each minor. The section defining row $`i`$ of $`S_k(z)`$ thus gives the coefficients of this expansion in the chosen basis. In particular,

```math
b_k(zY)=S_k(z)b_k(Y),\qquad
R_z C_k(u)=C_k\bigl(S_k(z)^{\mathsf T}u\bigr).
```

We construct a matrix satisfying the axioms of the [Integral mixed Cartan embedding of Weyl lattices](../definitions/grh_mixed_cartan_embedding.md). Use the fixed enumeration in the evaluation axiom to write each block as an $`m\times m`$ matrix with indices $`0,\dots,m-1`$. Let $`J`$ be the reversal permutation matrix in this order. For an invertible family $`Y`$, set

```math
F(Y)_\tau=Y_\tau^{-\mathsf T}J,\qquad D(Y)=\prod_\tau\det(Y_\tau)^{e_\tau}.
```

For row and column subsets $`A,C`$ of size $`h`$, the inverse-transpose minor of an invertible block $`H`$ satisfies

```math
\det\bigl((H^{-\mathsf T})_{A,C}\bigr)
=(-1)^{\sum A+\sum C}\frac{\det(H_{A^c,C^c})}{\det H},
```

where submatrices use increasing order. Form the matrix whose first $`h`$ columns are the coordinate vectors at $`A`$ and whose remaining columns are the columns of $`H`$ at $`C^c`$, both in increasing order. Expand its determinant in the first $`h`$ columns. Left multiply the matrix by $`H^{-1}`$ and expand the new determinant in its last $`m-h`$ columns, which are now the coordinate vectors at $`C^c`$. The two expansions, with determinant ratio $`(\det H)^{-1}`$, give the identity.

The first $`h`$ columns of $`F(Y)_\tau`$ are the last $`h`$ columns of $`Y_\tau^{-\mathsf T}`$ in reverse order. The complementary columns in $`Y_\tau`$ are its first $`m-h`$ columns. Thus a height-$`h`$ minor of $`F(Y)_\tau`$ for $`1\le h<m`$ is, up to a fixed sign, the height-$`(m-h)`$ minor of $`Y_\tau`$ on the complementary rows divided by $`\det Y_\tau`$. Reordering distinct filling rows contributes only a sign, and repeated rows give zero. Height-zero factors are $`1`$ throughout.

For $`1\le j<m`$, the mixed count is $`\lambda_\tau(j)=k^+_\tau(j)+k^-_\tau(m-j)`$. The determinant denominators of all the negative factors have product $`D(Y)`$. It follows that each coordinate of $`D(Y)^{-1}\bigl(b_{k^+}(Y)\otimes b_{k^-}(F(Y))\bigr)`$ is a signed filling product of data $`\lambda`$, or zero. Any height-zero factors required by $`\lambda`$ can be inserted without changing the polynomial. Expand these products over $`\mathbb Z`$ in the chosen $`\lambda`$ basis to obtain an integer matrix $`M_0`$ with rows indexed by $`I_{k^+}\times I_{k^-}`$ and columns indexed by $`I_\lambda`$. For every field of characteristic zero and every invertible $`Y`$,

```math
D(Y)M_0 b_\lambda(Y)=b_{k^+}(Y)\otimes b_{k^-}(F(Y)).
```

Here and below, integer matrices in identities over fields are interpreted entrywise in the field.

To obtain an integer left inverse, split each chosen $`\lambda`$ filling product by taking its first $`k^+_\tau(j)`$ factors of each positive height $`j`$ for the positive product and the rest for the complementary product. In a nonzero basis polynomial each positive-height determinant has distinct rows. For each complementary factor of height $`j`$, take the factor on the complementary rows of $`F(Y)_\tau`$ of height $`m-j`$ and use the inverse-minor formula in reverse. The original basis polynomial is thus a signed product of a $`k^+`$ filling at $`Y`$ and a $`k^-`$ filling at $`F(Y)`$ divided by $`D(Y)`$. Expand the two fillings separately over $`\mathbb Z`$ to express this polynomial as an integer combination of the entries of $`M_0b_\lambda(Y)`$. Doing this for each basis polynomial gives an integer matrix $`L`$ with $`LM_0b_\lambda(Y)=b_\lambda(Y)`$ on invertible families. The spanning property over $`\mathbb Q`$ gives $`LM_0=\mathrm{Id}`$ over $`\mathbb Z`$.

For block arrays $`Y,Z`$, let $`K_k(Y,Z)`$ be the [Weyl kernel polynomial](../definitions/grh_weyl_kernel.md), the product over $`\tau`$ and $`h<m`$ of the leading $`h\times h`$ determinants of $`Y_\tau^{\mathsf T}Z_\tau`$ raised to $`k_\tau(h)`$. Expanding each leading determinant by multilinearity and grouping terms by the chosen distinct row set gives the sum over row sets of the products of the corresponding minors of $`Y_\tau`$ and $`Z_\tau`$. Thus $`K_k`$ is an integral sum of filling products in both arguments. Applying the chosen sections defining the Gram matrix $`G_k`$ ([`weylGram`](../definitions/grh_weyl_gram.md)) first in $`Z`$ and then in $`Y`$ gives

```math
K_k(Y,Z)=b_k(Z)^{\mathsf T}G_k b_k(Y).
```

For invertible $`Y,Z`$ we have $`F(Y)_\tau^{\mathsf T}F(Z)_\tau=J(Z_\tau^{\mathsf T}Y_\tau)^{-1}J`$. Its leading height-$`h`$ determinant for $`h>0`$ is the leading height-$`(m-h)`$ determinant of $`Y_\tau^{\mathsf T}Z_\tau`$ divided by $`\det(Y_\tau)\det(Z_\tau)`$. This follows from the inverse-minor formula for the trailing principal minor, since the reversal signs cancel. Using the mixed counts and the height-zero convention gives

```math
K_{k^+}(Y,Z)K_{k^-}(F(Y),F(Z))=D(Y)D(Z)K_\lambda(Y,Z).
```

Use the two Gram forms on the left to insert the evaluation formula for $`M_0`$, and cancel $`D(Y)D(Z)`$. The spanning property over $`\mathbb Q`$ in both arguments gives $`M_0^{\mathsf T}(G_{k^+}\otimes G_{k^-})M_0=G_\lambda`$ over $`\mathbb Z`$.

The indicator arrays for the identity and reversal of the fixed enumeration ([permutation array](../definitions/grh_perm_array.md)) have first $`m`$ columns $`I_m`$ and $`J`$, respectively. Evaluating the formula for $`M_0`$ at the identity family gives the evaluation axiom, because $`D(I_m)=1`$ and $`F(I_m)=J`$. For an invertible family $`g`$ over any field of characteristic zero, apply the same formula at $`gY`$. Since $`F(gY)=g^{-\mathsf T}F(Y)`$ and $`D(gY)=D(g)D(Y)`$, the Schur evaluation identity gives

```math
\begin{aligned}
D(g)M_0 S_\lambda(g)b_\lambda(Y)
&=\bigl(S_{k^+}(g)\otimes S_{k^-}(g^{-\mathsf T})\bigr)
 M_0 b_\lambda(Y).
\end{aligned}
```

By spanning, the identity holds on all coordinate vectors, giving the required intertwining axiom. This proves existence for the counts in the statement. The fixed embedding $`M`$ used to define $`P_\eta`$ in [Definition A.412](../definitions/grh_harmonic_poly.md) satisfies these axioms by its defining choice.

For the Weil action, set $`g_{+,\tau}=y_\tau`$ and $`g_{-,\tau}=(y_\tau^{-1})^{\mathsf T}`$. The identity in the first factor commutes with $`\mathrm{diag}(s)`$, and every $`y_\tau`$ commutes with $`I_n`$. In the formula for the [Archimedean Weil action of a block-diagonal unitary pair on polynomial vectors](grh_real_pair_weil_poly_vector.md), the positive principal minor of $`y_\tau`$ has exponent $`d-|\{a:s(a)=-1\}|=0`$. Its negative principal minor is the empty determinant, and both principal minors of the first-factor identity are $`1`$. The scalar is therefore $`1`$. The first-factor identity collapses the sum over the $`r`$-index, so the action formula gives the complex algebra endomorphism $`T_y`$ with

```math
\omega_{d,\gamma'}(1,y)v_Q=v_{T_yQ},\qquad
T_y(X_{\tau,i,a})=\sum_{j\in n}(g_{s(a),\tau})_{ji}X_{\tau,j,a}.
```

Here $`+`$ and $`-`$ index the signs $`1`$ and $`-1`$.

Let $`o=\mathrm{ord}_{O,\mathrm{src}}`$ be the order-label function of [Definition A.409](../definitions/grh_aux_pair_2.md), and let $`L_c=\Lambda^{\mathrm{Fock}}(s,o,c)`$ be the substitution of [Definition A.125](../definitions/grh_fock_letters.md). Using row substitution as in [Definition A.33](../definitions/grh_row_subst.md), we have on generators

```math
\begin{aligned}
T_y L_c(Y_{\tau,i,h})
&=\sum_{j\in n}(g_{c,\tau})_{ji}
 \sum_{\substack{a\in r\\s(a)=c,\ o(a)=h}}X_{\tau,j,a}\\
&=L_c R_{g_c^{\mathsf T}}(Y_{\tau,i,h}).
\end{aligned}
```

The two algebra homomorphisms agree on the generators, so $`T_yL_c=L_c\circ R_{g_c^{\mathsf T}}`$.

Over $`\mathbb C`$, the Weyl polynomial map of [Definition A.34](../definitions/grh_to_poly.md) is $`\mathrm{poly}_k=C_k\circ G_k`$. By the [adjointness of Schur matrices for the Weyl Gram form](grh_weyl_gram_mul_schur.md) and the row substitution identity,

```math
\begin{aligned}
\mathrm{poly}_k(S_k(g)u)
&=C_k(G_k S_k(g)u)\\
&=C_k\bigl(S_k(g^{\mathsf T})^{\mathsf T}G_k u\bigr)\\
&=R_{g^{\mathsf T}}\mathrm{poly}_k(u).
\end{aligned}
```

For $`F_c=L_c\circ\mathrm{poly}_{k^c}`$, this gives $`T_yF_c(u)=F_c(S_{k^c}(g_c)u)`$.

Define the linear map $`B`$ on arrays indexed by $`I_{k^+}\times I_{k^-}`$ by

```math
B(A)=\sum_{p,q} A_{pq}F_+(\delta_p)F_-(\delta_q).
```

The harmonic polynomial formula in [Definition A.412](../definitions/grh_harmonic_poly.md) gives $`P_\eta=B(M\eta)`$. Linearity of $`F_+`$ and $`F_-`$ gives $`B(u\otimes v)=F_+(u)F_-(v)`$. Put $`S_\pm=S_{k^\pm}(g_\pm)`$. Since $`T_y`$ preserves products,

```math
\begin{aligned}
T_y B(u\otimes v)
&=F_+(S_+u)F_-(S_-v)\\
&=B\bigl((S_+\otimes S_-)(u\otimes v)\bigr).
\end{aligned}
```

The identity for the [Kronecker product of a finite family of matrices](../definitions/grh_kronecker_pi.md) follows by factoring the two coordinate sums. Coordinate tensors span the array space, so $`T_yB=B\circ(S_+\otimes S_-)`$.

Write $`W_{\lambda,e}(g)=\rho^{\mathrm{Weyl}}(\lambda,e)(g)`$ for the matrix of the [Determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md). The intertwining axiom for the chosen $`M`$ over $`\mathbb C`$ gives $`MW_{\lambda,e}(y)=(S_+\otimes S_-)M`$. The exponent is $`e`$, and the negative block family is $`g_-`$. By change of coefficients along complex conjugation ([The determinant-twisted Weyl representation commutes with change of coefficients](grh_weyl_rep_map.md)), $`W_{\lambda,e}(\overline y)=\overline{W_{\lambda,e}(y)}`$, so $`\overline{\rho(y)\xi}=W_{\lambda,e}(y)\overline\xi`$. Hence

```math
\begin{aligned}
T_yP_{\overline\xi}
&=B\bigl((S_+\otimes S_-)M\overline\xi\bigr)\\
&=B\bigl(MW_{\lambda,e}(y)\overline\xi\bigr)\\
&=P_{\overline{\rho(y)\xi}}.
\end{aligned}
```

Applying the formula for $`\omega_{d,\gamma'}(1,y)`$ gives the asserted equality of Fock vectors.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Forms/AuxiliaryPair.lean#L106-L115)

```lean
/-- In the real Weil representation of the auxiliary pair with weights r₋ and any γ', a real
point y of U(V) sends the Fock vector of the harmonic polynomial P at conj(ξ) to that of P
at conj(ρ(y)ξ), ρ = `conjWeylRep`. -/
lemma AuxPair.realPairWeil_harmonicPoly {γ'} y ξ : realPairWeil (s := O.signs) (s' := 1) (fun _ ↦
  negCount O.signs) γ' (1, y) (O.harmonicPoly (star ξ))
  = O.harmonicPoly (star (conjWeylRep _ O.detExp y ξ)) := by
  erw [star_mulVec, weylRep_map, ← mulVec_transpose]
  simp [harmonicPoly, conjTranspose_transpose, Function.comp_def,
    MixedCartanEmbedding.intertwines, -mulVec_mulVec]
  open Calc in rw [pi_eq_sum_univ' (_ *ᵥ _)]
  simp [by simpa [realPairWeil_polyVector, polyVector_injective.eq_iff] using
    realPairWeil_fockLetters O.signs O.ord γ' y, mulVec_sum, sum_prod_type, ← vec_single,
    realPairWeil_polyVector, single_eq_single_vecMulVec_single, letterPoly, -mulVec_single]
```
