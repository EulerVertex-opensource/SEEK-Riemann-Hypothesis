---
type: lemma
title: "Admissibility of finite evaluation for a pair of consecutive lifts"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_admissible_eval_std, grh_zero_term_fin_fin_heis_op_vac_elem, grh_fin_coord_hom_at_point, grh_gram_x_fin, grh_form_adjoint_apply, grh_fin_heis_op_fin_heis_op, grh_mul_vec_mem_weighted_translations]
uses_definitions: [grh_arrow_pair_2, grh_self_or_conj, grh_norm_neg_one, grh_is_neighbour_vector, grh_is_admissible_eval, grh_arrow_pair_fin_eval, grh_remove_planes, grh_flip_sum, grh_std_space_2, grh_flip_idele, grh_space_sum, grh_flip_space, grh_graded_lattice_basis, grh_arrow_pair_splitting, grh_i_adelic, grh_k_adelic, grh_rat_map, grh_splitting_comp, grh_hom_target, grh_space_hom, grh_grade_zero_part_splitting, grh_hom_zero_part, grh_grade_zero_part_hom, grh_to_adele_2, grh_stacked_t_fin, grh_graded_gram, grh_stacked_t, grh_string_map, grh_string_reversal, grh_space_2, grh_weil_data, grh_spans_lattice, grh_is_split_level, grh_is_split_squarefree, grh_weighted_translations, grh_translate_sum, grh_integral_away, grh_residue_over_n, grh_arrow_tensor, grh_zero_term_fin, grh_trace_one_adele, grh_af, grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isAdmissibleEval_finEval"
  module: "New.Seesaw.AdmissibleEvaluation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/AdmissibleEvaluation.lean"
  lines: "167-215"
  statement_hash: "32e95bf48ed1"
  proof_hash: "4fdbcfe631ee"
---

## Statement

Let $`E`$ be a CM number field with a CM type. Write $`R=\mathbb A_{E,f}`$ for its finite adele ring, $`O=\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place, and $`v_w`$ for the multiplicative valuation at $`w`$. Write $`z(w)`$ for the component of $`z`$ at $`w`$, $`\bar z`$ for conjugation, and $`M^*`$ for conjugate transpose. Let $`\iota,\iota',\iota'',X,X',X'',\mu,Q`$ be finite index sets and put $`A=X\sqcup\{*\}`$, $`A'=X'\sqcup\{*\}`$, $`A''=X''\sqcup\{*\}`$, $`A_0=A\sqcup A''`$, and $`I=\iota\sqcup\iota''`$. Take sign functions on $`\iota,\iota',\iota''`$ with values in $`\mathbb Z^\times`$ and [Hermitian spaces with an adelic point](../definitions/grh_space_2.md) $`V,V',V''`$ of the corresponding signs. Thus each has an $`E`$-valued Gram matrix and an invertible adelic frame in which the Gram matrix is the sign diagonal at the infinite places and the identity at the finite places. Write $`x_{U,f}`$ for the finite frame of a space $`U`$.

Equip $`E`$ with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$, with finite idele $`\alpha`$ and associated [chosen unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$ $`\varepsilon\in O^\times`$. Let $`N`$ be a prime natural number and let $`m,m',m''\in\mathbb N`$. Take gradings $`Y,Y',Y''`$ of $`V,V',V''`$ at the image of $`N`$ in $`E`$, with respective nonstring index sets $`A,A',\mu`$ and string lengths $`m,m',m''`$. Let $`a,\pi\in R^\times`$ and let $`u\in R`$ satisfy $`u\bar u=1`$. Take $`\kappa:A_0\to R`$ and assume that $`Y'`$ [spans the graded lattice](../definitions/grh_spans_lattice.md) of $`(a,\pi,u)`$. Explicitly, $`x_{V',f}=Lk_0`$ for some $`k_0\in\mathrm{GL}_{\iota'}(O)`$, where $`L`$ is the following matrix in the coordinates of $`Y'`$. In the decomposition $`A'\sqcup\{0,\ldots,m'-1\}`$, its upper-right block is zero. For even $`m'`$ its upper-left block is the identity, its lower-left block is zero, and its string diagonal at $`r\in\{0,\ldots,m'-1\}`$ is $`ua^{-1}`$ if $`2r< m'`$ and $`u\bar a`$ otherwise. For odd $`m'`$ its upper-left block is diagonal with entries $`1`$ on $`X'`$ and $`\bar\pi^{-1}`$ on the singleton, its string diagonal is constantly $`u`$, and its lower-left block has just the possible entry $`u(\bar\pi\pi)^{-1}`$ in the middle string row and singleton column.

Let $`P`$ be a finite set of finite places, $`\beta\in O`$, and $`\delta\in R`$. On each disjoint union used below write $`d=\beta\sqcup\bar\beta`$ for the [function equal](../definitions/grh_self_or_conj.md) to $`\beta`$ on the left summand and $`\bar\beta`$ on the right summand. Assume the following conditions in order.

- For every finite place $`w`$ whose prime ideal contains $`N`$, $`\delta(w)=1`$ and $`v_w(\beta(w))=1`$.
- $`(P,N)`$ is a [split level](../definitions/grh_is_split_level.md). Each $`w\in P`$ has absolute norm $`N`$, has $`v_w(N)=\exp(-1)`$ in the multiplicative value group, and satisfies $`\bar w\notin P`$. For every $`w`$, its prime ideal contains $`N`$ if and only if $`w\in P`$ or $`\bar w\in P`$.
- $`\pi`$ is [split squarefree](../definitions/grh_is_split_squarefree.md) for $`P`$ and $`N`$. In $`R`$ one has $`N=\pi\bar\pi`$. At every $`w`$, $`v_w(\pi(w))`$ is $`\exp(-1)`$ if $`w\in P`$ and $`1`$ otherwise, and $`w\in P`$ implies $`\bar w\notin P`$.
- $`\delta\bar\delta=1`$.
- For every $`b\in A_0`$, both $`\bar\beta\kappa(b)`$ and $`d(b)\kappa(b)`$ belong to $`O`$.
- For every $`b\in A_0`$, $`\kappa(b)=1`$ or $`\kappa(b)=\delta`$.
- $`\bar\alpha\alpha^{-1}a\bar a^{-1}=\delta`$.

Let $`\mathsf A`$ be an [arrow pair](../definitions/grh_arrow_pair_2.md) for $`(Y,Y',Y'')`$ with model data $`(A'',Q)`$. Write $`Z`$ for its grade-zero inclusion matrix, with rows indexed by $`I`$ and columns indexed by $`(Q\sqcup Q)\sqcup A_0`$; for $`b\in A_0`$ write $`Z_{i,b}`$ for the entry in the column of $`b`$ in the last summand. Let $`Z_f`$ be its image under the diagonal embedding $`E\to R`$. Assume that for every $`i\in I`$ and $`b\in A_0`$, either $`Z_{i,b}=0`$ or

```math
\forall w,\qquad v_w(d(i)(w))=v_w\bigl((d(b)\kappa(b))(w)\bigr).
```

Assume also that for all $`s,t\in R`$ with $`s(a\bar a^{-1})=\bar\varepsilon\delta`$ and $`ts=1`$, the following holds. For every $`x:A_0\to R`$ and $`c\in R`$ such that $`x`$ is a [neighbour vector](../definitions/grh_is_neighbour_vector.md) for $`(\pi,\delta,c)`$, and for every $`v:I\to R`$ such that

```math
v=Z_f\begin{pmatrix}0_Q\\ (suc)_{Q}\\ \lambda_s\kappa x\end{pmatrix},\qquad
\lambda_s(b)=\begin{cases}s&b\in A,\\1&b\in A'',\end{cases}
```

all coordinates of the concatenation of $`x_{V,f}^{-1}(t\,v|_\iota)`$ and $`x_{V'',f}^{-1}(v|_{\iota''})`$ belong to $`O`$. Products of functions on $`A_0`$ are pointwise. Here being a neighbour vector means $`\delta c=c`$, every $`x_b`$ away from the two singleton indices $`e\in A`$ and $`e''\in A''`$ belongs to $`O`$, every $`\bar\pi x_b`$ belongs to $`O`$, and $`c-\pi^{-1}x_e`$ and $`\bar\varepsilon c-\pi^{-1}x_{e''}`$ both belong to $`O`$.

Then the [finite evaluation](../definitions/grh_arrow_pair_fin_eval.md) $`\mathrm{ev}_{\mathsf A}`$ is an [admissible evaluation](../definitions/grh_is_admissible_eval.md) at $`(N,P,\beta)`$ with the default weights $`d(i)`$ on $`I`$. More explicitly, write $`\mathcal V=\mathrm{Hom}(V',V^-\oplus V'')`$, with index set $`I\times\iota'`$, where $`V^-\oplus V''`$ is the [orthogonal sum with the opposite of the first space](../definitions/grh_flip_sum.md), and write $`\varrho_{f,\mathcal U}(y)`$ and $`\varphi^\circ_{\mathcal U}`$ for the finite Heisenberg operator and vacuum of a space $`\mathcal U`$. For weights $`g`$ on an index set $`J`$, let $`\mathcal T_n(g)`$ be the group of [weighted translations](../definitions/grh_weighted_translations.md),

```math
\mathcal T_n(g)=\{y:J\to R\mid \forall j\in J\ \forall w,\ N_w(n)\Rightarrow v_w((g_j y_j)(w))\le 1\},
```

where $`N_w(n)`$ means that the image of $`n`$ in $`\mathcal O_E`$ lies outside the prime ideal of $`w`$. Constant weights are understood on the indicated index set. Put $`U_1=\mathrm{Hom}(I_A,I_{A'})`$ and $`U_2=\mathrm{Hom}(I_{A'},I_{A''})`$, with the [standard spaces](../definitions/grh_std_space_2.md) over $`E`$. There is a single $`C\in\mathbb C`$ such that for every $`n\in\mathbb N`$ and every proposition $`p`$, if $`N`$ and $`n`$ are coprime, then for every $`y\in \mathcal T_n((d(i))_{(i,j)\in I\times\iota'})`$ the value $`\mathrm{ev}_{\mathsf A}(\varrho_{f,\mathcal V}(y)\varphi^\circ_{\mathcal V})`$ is a finite linear combination of the vectors

```math
C\,\tau_N\bigl(\varrho_{f,U_1}(t_1)\varphi^\circ_{U_1}\otimes \varrho_{f,U_2}(t_2)\varphi^\circ_{U_2}\bigr).
```

Here $`\tau_N`$ is the [finite Heisenberg translation sum](../definitions/grh_translate_sum.md) for $`(X,A',P,N,X'')`$. The coefficient function $`r`$ is finitely supported on pairs $`(t_1,t_2)`$ of finite adelic translation vectors, with support in $`\mathcal T_n(\bar\beta)\times \mathcal T_n(\bar\beta)`$ on $`A'\times A`$ and $`A''\times A'`$. For every pair $`t`$, $`D_\beta r(t)`$ belongs to the [subring](../definitions/grh_integral_away.md) $`\mathbb C^{\mathrm{int},n}`$ of complex numbers integral away from $`n`$, where $`D_\beta`$ is the cardinality of the set of functions $`A_0\times A'\to O/(\beta)`$, taken to be zero if this set is infinite. If $`p`$ holds, then $`\sum_t|\sigma(r(t))|\le 1`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$. The operator $`\tau_N`$ sums the tensor products of the finite Heisenberg translations whose last column on the first factor is the negative of the [residue adele](../definitions/grh_residue_over_n.md) of $`z`$ and whose last row on the second factor is the negative of its conjugate, with all other entries zero. The sum runs over $`z:A'\to P\to\mathbb Z/N\mathbb Z`$. At each $`w\in P`$, the residue adele takes the least nonnegative representative divided by $`N`$ in $`E_w`$, with component zero outside $`P`$.

## Proof

Put $`W=V^-\oplus V''`$, $`W_0=I_A^-\oplus I_{A''}`$, and $`\mathcal V_0=\mathrm{Hom}(I_{A'},W_0)`$. Write $`F=x_{W,f}`$, $`F_0=x_{W_0,f}`$, and $`F'=x_{V',f}`$. Let $`J`$ be the coordinate inclusion matrix of $`A'`$ into $`\iota'`$ via the grading bijection $`e_{Y'}`$. Let $`S=s^{\mathrm{taut}}_{Q,W_0}`$, the [tautological splitting](../definitions/grh_remove_planes.md) of the hyperbolic sum over $`W_0`$. Its embedding matrix $`i_S`$ inserts into the final $`A_0`$ block and its isotropic frame $`k_S`$ inserts into the second $`Q`$ block.

Apply [the existence of an admissible evaluation for the standard spaces](grh_exists_is_admissible_eval_std.md) with middle index set $`A'`$ and the given $`\kappa,\delta`$ and split-level hypotheses. It gives $`k`$ in the finite unitary group of $`\mathcal V_0`$, a matrix $`\gamma`$ on $`A_0\times A_0`$, and a function $`b:A_0\to R`$. The underlying matrix of $`k`$ is $`(\mathrm{diag}(\kappa)\gamma)\otimes 1_{A'}`$, where $`\otimes`$ between matrices denotes the Kronecker product. At any place $`w`$ with $`w,\bar w\notin P`$, $`\gamma(w)=1`$ and $`b_j(w)=0`$ for all $`j`$. For every $`j\in A_0`$, the column $`\gamma_{\cdot j}`$ is a neighbour vector for $`(\pi,\delta,b_j)`$. Let $`\Lambda`$ be the chosen left inverse of the [arrow tensor map](../definitions/grh_arrow_tensor.md) $`\star_\otimes`$ for the three standard spaces. The same theorem gives admissibility of the map $`z\mapsto\Lambda\omega_{\mathcal V_0}(1,k)z`$, with weight $`d(j)\kappa(j)`$ in row $`j`$. Fix its constant $`C`$. Its coefficient conditions and family of translation vectors are exactly those in the statement with this $`C`$.

Let $`s`$ be the finite component of $`\overline{\mathfrak f_{\varepsilon,1}}`$, the conjugate of the [flip idele](../definitions/grh_flip_idele.md). By the definition of the flip idele, $`s=\bar\varepsilon\bar\alpha\alpha^{-1}`$, so $`s(a\bar a^{-1})=\bar\varepsilon\delta`$. We may take $`t=s^{-1}`$. The definitions of the [opposite space](../definitions/grh_flip_space.md) and the [orthogonal sum](../definitions/grh_space_sum.md) give

```math
F^{-1}=\mathrm{diag}(s^{-1}x_{V,f}^{-1},x_{V'',f}^{-1}),\qquad F_0=\mathrm{diag}(s1_A,1_{A''}).
```

Form the $`Q`$-by-$`A_0`$ matrix $`C_0`$ with entries $`(C_0)_{hj}=su b_j`$. Define $`M`$ on the three row blocks $`Q,Q,A_0`$ by giving its column $`j`$ the blocks $`0`$, $`(C_0)_{\cdot j}`$, and $`\lambda_s\kappa\gamma_{\cdot j}`$. With subscript $`f`$ on rational matrices denoting entrywise extension to $`R`$, this is the identity

```math
M=i_{S,f} F_0\mathrm{diag}(\kappa)\gamma+k_{S,f} C_0.
```

Indeed, the first term inserts the scaled column into the final block and the second inserts $`(C_0)_{\cdot j}`$ into the second block. Put $`M_1=F^{-1}Z_fM`$, $`L_1=J^{\mathsf T}F'`$, and $`B=M_1\otimes L_1^{\mathsf T}`$. Each column of $`M_1`$ is integral by the matrix hypothesis with $`t=s^{-1}`$ and the neighbour vector $`b_j,\gamma_{\cdot j}`$. The string condition in the definition of an arrow pair gives odd $`m`$ and $`m'=m-1`$, so $`m'`$ is even, including the possibility $`m'=0`$. In the even case the nonstring rows of the graded lattice basis are the corresponding coordinate rows, so $`J^{\mathsf T}L=J^{\mathsf T}`$. Consequently $`L_1=J^{\mathsf T}k_0`$ is integral by the entrywise characterization of the integral general linear group. Each entry of $`B`$ is a product of entries of these two integral matrices and hence lies in $`O`$.

Write $`\Sigma_{\mathsf A}`$ for the [splitting attached to the arrow pair](../definitions/grh_arrow_pair_splitting.md), and $`\tilde\iota`$ and $`\tilde k`$ for its [embedding](../definitions/grh_i_adelic.md) and [isotropic frame](../definitions/grh_k_adelic.md) in adelic frame coordinates. In this splitting the isotropic indices are the disjoint union of the positive-degree indices of the Hom space and $`Q\times A'`$. Put $`C_{\mathrm{iso}}`$ equal to zero on the positive-degree block and to $`C_0\otimes 1_{A'}`$ on $`Q\times A'`$. The first embedding in the [composition](../definitions/grh_splitting_comp.md) defining $`\Sigma_{\mathsf A}`$ is $`Z\otimes J`$ by the definition of the [weight-zero part of the Hom space](../definitions/grh_grade_zero_part_hom.md). By the definition of the [induced splitting on Hom](../definitions/grh_hom_target.md), the next embedding and isotropic frame are $`i_S\otimes 1_{A'}`$ and $`k_S\otimes 1_{A'}`$, since the source in that Hom space is standard with identity Gram matrix. The composition uses $`Zi_S\otimes J`$ for the embedding and $`Zk_S\otimes J`$ for the last block of the isotropic frame. The first block is multiplied by zero in $`C_{\mathrm{iso}}`$. The finite frame of $`\mathcal V`$ is $`F\otimes F'^{-\mathsf T}`$ and that of $`\mathcal V_0`$ is $`F_0\otimes 1_{A'}`$. Thus conversion to frame coordinates gives

```math
\begin{aligned}
\tilde\iota_f k
&=(F^{-1} Z_f i_{S,f} F_0\mathrm{diag}(\kappa)\gamma)\otimes (F'^{\mathsf T}J),\\
\tilde k_f C_{\mathrm{iso}}
&=(F^{-1} Z_f k_{S,f} C_0)\otimes (F'^{\mathsf T}J).
\end{aligned}
```

Their sum is $`B`$. [The finite zero term of a Heisenberg translate of the vacuum](grh_zero_term_fin_fin_heis_op_vac_elem.md) now gives a single $`C_3\in\mathbb C`$ and, for each finite adelic vector $`z`$ of $`\mathcal V`$, a scalar $`\zeta(z)`$ equal either to zero or to a root of unity, with

```math
Z^{\mathrm{fin}}_{\Sigma_{\mathsf A}}(\varrho_{f,\mathcal V}(z)\varphi^\circ_{\mathcal V})
=\zeta(z)C_3\,\omega_{\mathcal V_0}(1,k)\varrho_{f,\mathcal V_0}(B^*z)\varphi^\circ_{\mathcal V_0},
```

where $`Z^{\mathrm{fin}}_{\Sigma_{\mathsf A}}`$ is the [finite zero-term map](../definitions/grh_zero_term_fin.md) of $`\Sigma_{\mathsf A}`$.

Let $`T_f`$ be the finite component of the [stacked string map](../definitions/grh_stacked_t.md) $`\mathbf T_{Y,Y',Y''}`$ and let $`\tau=\mathbf t_{Y,Y',Y''}`$ be its [rescaled finite coordinates](../definitions/grh_stacked_t_fin.md). The Gram matrix $`J_{V',f}`$ fixes $`J`$ on the right, since the nonstring block of the [graded Gram matrix](../definitions/grh_graded_gram.md) is the identity and the cross-blocks vanish. From [the identity form of the finite adelic Gram matrix](grh_gram_x_fin.md) we have $`(F')^*J_{V',f}F'=1`$, so $`L_1^*=(F')^*J=(F')^{-1}J`$. Also $`T_fJ=0`$. The lower block of $`\mathbf T_{Y,Y',Y''}`$ is the [string map](../definitions/grh_string_map.md) $`\mathsf T_{Y',Y''}`$, which kills the nonstring summand. For the upper block, $`\mathsf T_{Y,Y'}`$ has zero nonstring rows in its target $`V'`$. Its conjugate transpose therefore kills $`J`$, and inserting $`J_{V',f}`$ on the right in the form adjoint leaves that vanishing unchanged because $`J_{V',f}J=J`$. By [the finite adelic coordinates of a matrix in the chosen frames](grh_fin_coord_hom_at_point.md), $`\tau`$ is the vectorization of $`\alpha^{-1}F^{-1}T_f F'`$. The Kronecker vectorization identity expresses $`B^*\tau`$ as the vectorization of

```math
M_1^*(\alpha^{-1}F^{-1}T_fF')L_1^*
=\alpha^{-1}M_1^*F^{-1}T_fJ=0.
```

We next verify the hypothesis of [the preservation of weighted translation groups by conjugate transposes](grh_mul_vec_mem_weighted_translations.md) for $`B`$, with source weights $`d(i)`$ on $`(i,i')\in I\times\iota'`$ and target weights $`d(j)\kappa(j)`$ on $`(j,j')\in A_0\times A'`$. Fix such indices and a place $`w`$ where the two weight valuations differ. This place lies outside $`P\cup\bar P`$. In fact, if $`w\in P\cup\bar P`$, then both $`w`$ and $`\bar w`$ lie above $`N`$ by the split-level condition. Both $`\beta`$ and $`\bar\beta`$ have valuation $`1`$ at $`w`$. For $`\bar\beta`$ this follows by passing from the component of $`\beta`$ at $`\bar w`$ to its conjugate at $`w`$, since conjugation preserves the local valuations. Also $`\delta(w)=1`$, so $`\kappa(j)(w)=1`$ for either allowed value of $`\kappa(j)`$. Both weight valuations would then equal $`1`$.

At $`\bar w`$ the standard theorem gives $`\gamma(\bar w)=1`$ and $`b_j(\bar w)=0`$. The column of $`M(\bar w)`$ indexed by $`j`$ is therefore supported in the final block at $`j`$ and has value $`(\lambda_s(j)\kappa(j))(\bar w)`$ there. The entry $`(M_1)_{ij}(\bar w)`$ is consequently this scalar times the sum over $`\ell\in I`$ of $`(F^{-1})_{i\ell}(\bar w)(Z_f)_{\ell,j}(\bar w)`$. This expansion uses that evaluation at $`\bar w`$ is a ring homomorphism. If $`\ell`$ belongs to the opposite summand of $`I`$ from $`i`$, the entry of $`F^{-1}`$ is zero by the displayed block formula. If $`\ell`$ belongs to the same summand, then $`d(\ell)=d(i)`$. The valuation mismatch at $`w`$ forces $`Z_{\ell,j}=0`$ by the weight hypothesis. Thus the sum vanishes and $`B_{(i,i'),(j,j')}(\bar w)=0`$. The weighted-translation lemma gives $`B^*y\in \mathcal T_n((d(j)\kappa(j))_{(j,j')})`$ for every permitted $`y`$.

Take any $`n,p,y`$ as in the conclusion. By [the composition law for finite Heisenberg operators](grh_fin_heis_op_fin_heis_op.md), the two successive translations by $`y`$ and then $`\tau`$ are the single translation by $`z=\tau+y`$, multiplied by

```math
\xi(y)=\psi_0\left(\overline{\tau_{\mathcal W}}\sum_{a\in I\times\iota'}\overline{y_a}\tau_a\right).
```

This scalar has finite multiplicative order by the definition of $`\psi_0`$ as a rescaling of $`\psi_f`$ and by the finite order of the values of $`\psi_f`$. Here $`\tau_{\mathcal W}`$ is the [trace-one element as a finite adele](../definitions/grh_trace_one_adele.md). Since $`B^*\tau=0`$, the argument in the zero-term formula is $`B^*z=B^*y`$. Using the definition of $`\mathrm{ev}_{\mathsf A}`$ and linearity of $`\Lambda`$, the evaluation is therefore $`\xi(y)\zeta(z)C_3`$ times

```math
\Lambda\omega_{\mathcal V_0}(1,k)\varrho_{f,\mathcal V_0}(B^*y)\varphi^\circ_{\mathcal V_0}.
```

The standard admissibility theorem applies to this last expression because $`B^*y`$ has the required weights. Applying the linear map $`C_3\mathrm{id}`$, which carries admissible combinations to admissible combinations, replaces the constant $`C`$ in the family by $`C_3C`$. Multiplying first by $`\zeta(z)`$ and then by $`\xi(y)`$, each of which is zero or of finite order, preserves all coefficient conditions. The resulting admissible combination has the required value. The constant $`C_3C`$ was fixed before $`n,p,y`$ were chosen, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/AdmissibleEvaluation.lean#L167-L215)

```lean
/-- In the setting of `exists_isAdmissibleEval_std`, with Y' of lattice `Grading.SpansLattice` a π u
and δ = (ᾱ/α)(a/ā): if the embedding of X⁻ ⊕ X'' respects the weights (hA) and maps scaled
`IsNeighbourVector` vectors into the lattices of V, V'' (hM), then `ArrowPair.finEval` satisfies
`IsAdmissibleEval` for β and κ = 1. -/
lemma isAdmissibleEval_finEval (D : ArrowPair _ q Y Y' Y'') (hA : ∀ i b, D.zeroPart.incl i
  (.inr b) = 0 ∨ ∀ w, v (selfOrConj β i w) = v ((selfOrConj β b * κ b) w)) (hM : ∀ s t,
  s * (divStar a).1 = star normNegOne.1.1 * δ ∧ t * s = 1 → ∀ x c, IsNeighbourVector π δ c x → ∀ v,
  v = D.zeroPart.incl.map (↑) *ᵥ ((0 ⊕ᵥ fun _ ↦ s * u * c) ⊕ᵥ ((fun _ ↦ s) ⊕ᵥ 1) * κ * x) → ∀ i,
  Sum.elim (V.xFin⁻¹.1 *ᵥ t • v ∘ .inl) (V''.xFin⁻¹.1 *ᵥ v ∘ .inr) i ∈ Ô E) :
  IsAdmissibleEval N P β D.finEval := by
  choose k γ b hk hγ hf C H using
    exists_isAdmissibleEval_std (X' := X' ⊕ Unit) κ δ hN hP hq h1 hG hκ
  let f := algebraMap E (𝔸f E)
  let S := removePlanes q (flipSum (stdSpace E (X ⊕ Unit)) (stdSpace E (X'' ⊕ Unit)))
  let s := (star (flipIdele normNegOne 1)).map (snd _ (𝔸f E)).1; let J :=
    inclMatrix (𝔸f E) (Y'.indexEquiv ∘ .inl)
  have xV : (flipSum V V'').xFin⁻¹.1 = fromBlocks (s⁻¹.1 • V.xFin⁻¹.1) 0 0 V''.xFin⁻¹.1 := by
    simp [s, xFin, sum, flipSpace, ← map_inv, ← smul_eq_mul_diagonal, entrywise]
  let c := of fun (_ : q) l ↦ s.1 * u * b l
  let M := (of fun j ↦ (0 : q → _) ⊕ᵥ (c · j) ⊕ᵥ ((fun _ ↦ s.1) ⊕ᵥ 1) * κ * (γ · j))ᵀ
  have hK : M = S.i.map f * ((flipSum (stdSpace ..) (stdSpace ..)).xFin.1 * (diagonal κ * γ)) +
    S.k.map f * c := by
    simp [entrywise, M, S, removePlanes, s, xFin, sum, flipSpace, ← mul_assoc, diagonal_apply]
  let B := ((flipSum V V'').xFin⁻¹.1 * (D.zeroPart.incl.map f * M)) ⊗ₖ (Jᵀ * V'.xFin.1)ᵀ
  have hB i j : B i j ∈ Ô E := hL'.elim fun k ⟨h, e⟩ ↦ by
    refine mul_mem (?_ : (_ *ᵥ _) _ ∈ _) (by cases j.2 <;> simp [e, gradedLatticeBasis, J,
      entrywise, inclMatrix, reindex_equiv Y'.indexEquiv, show ¬Odd m' by grind [D.string_spec],
      mem_intGL.1 h]); simp [xV, fromBlocks_mulVec, ↓← mulVec_smul, -coe_units_inv]; apply hM _ _
      ⟨by simp [s, val_flipIdele, ← hδ, mul_assoc], s.inv_mul⟩ _ _ (hf _) _ rfl
  choose C₃ ζ hζ R using zeroTermFin_finHeisOp_vacElem D.splitting k (fromRows 0 (c ⊗ₖ 1)) (by
    simp [Splitting.iAdelic, Splitting.kAdelic, Space.ratMap, ArrowPair.splitting, Splitting.comp,
      Splitting.homTarget, hom, GradeZeroPart.splitting, ArrowPair.homZeroPart, GradeZeroPart.hom,
      ← coe_snd, ← coe_comp, *, B, S, J, inclMatrix, xFin, f, toAdele, ← map_inv, add_kronecker,
      ← submatrix_map, Matrix.mul_assoc, Matrix.mul_add, map_kronecker, ↓transpose_mul]) hB
  have τ : Bᴴ *ᵥ stackedTFin Y Y' Y'' = 0 := by
    delta stackedTFin; erw [conjTranspose_kronecker, finCoord_homAtPoint,
      kronecker_mulVec_eq_matToVec _ _ᴴ]
    simp [↓vecToMat_matToVec, Matrix.mul_assoc, show (Jᵀ * V'.xFin.1)ᴴ =
      V'.xFin⁻¹.1 * J by simp [inv_eq_left_inv V'.gram_xFin, J, entrywise, Y'.gram_eq, gradedGram,
      inclMatrix, reindex_equiv Y'.indexEquiv], show (stackedT Y Y' Y'').map (·.2) * J = 0 by
      simp [J, mul_inclMatrix, entrywise, stackedT, Y.formAdjoint_apply Y', stringMap,
        stringReversal, reindex_equiv Y.indexEquiv, reindex_equiv Y''.indexEquiv]]
  refine ⟨C₃ * C, fun n r hS y hy ↦ ?_⟩
  simp [ArrowPair.finEval, finHeisOp_finHeisOp, R, -omega_finHeisOp, τ, mul_smul]
  refine .smul_of_eq_zero_or_isOfFinOrder (.smul_of_eq_zero_or_isOfFinOrder
    ((H n r hS _ (mulVec_mem_weightedTranslations hB hy fun i j u h ↦ ?_)).map (C₃ • .id))
    (hζ _)) (.inr (isOfFinOrder_ψf (E := E) _))
  refine mul_eq_zero_of_left ((map_sum (evalAt _) ..).trans (sum_eq_zero fun l _ ↦ (hA l j.1).elim
    (fun e ↦ mul_eq_zero_of_right _ ((map_sum (evalAt _) ..).trans (sum_eq_zero ?_))) fun e ↦ ?_)) _
  · simp [M, c, e, -evalAt_apply, -mul_eq_zero, hγ (star u) fun a ↦ h (by
      simp [or_comm, ← hP.natCast_mem_iff] at a
      cases hκ j.1 <;> simp [selfOrConj, apply_ite, ite_apply, *])]
  obtain ⟨_ | _, _⟩ := i <;> cases l <;> first | cases h (e u) | simp [xV]
```
