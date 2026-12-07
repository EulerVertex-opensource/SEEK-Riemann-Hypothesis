---
type: lemma
title: "The constant term for an arrow pair intertwines the triple Weil actions"
status: draft
source:
  kind: note
depends_on: [grh_zero_term_omega_of_incl_matrix, grh_gap_hom_target_zero_term_pair_weil, grh_rat_coord_matrix_incl_x, grh_zero_term_apply, grh_apply_vec_at_point_add, grh_is_theta_functional_raw_theta, grh_gap_quot_mean_eq, grh_eq_zero_of_data_inner_self]
uses_definitions: [grh_arrow_pair_splitting, grh_triple_weil, grh_grade_of, grh_flip_sum, grh_hom_zero_part, grh_rat_coord_matrix, grh_remove_planes, grh_std_space_2, grh_pair_weil, grh_rank_twist, grh_rat_map, grh_hyp_sum, grh_space_sum, grh_grade_zero_part_splitting, grh_grade_zero_part_hom, grh_to_adele_2, grh_weil_data, grh_space_2, grh_grading_2, grh_arrow_pair_2, grh_splitting_zero_term, grh_flip_space, grh_aut_char, grh_hom_target, grh_g_neg, grh_upsilon_u1, grh_pair_char, grh_splitting_comp]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ArrowPair.zeroTerm_splitting_tripleWeil"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "179-207"
  statement_hash: "8c132b38f883"
  proof_hash: "47564017c281"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota,\iota',\iota'',X,X',X'',X_0,q`$ be finite index sets. Choose sign functions $`\varepsilon,\varepsilon',\varepsilon''`$ on $`\iota,\iota',\iota''`$, respectively, with values in $`\{1,-1\}`$, and let $`s,s',s''\in\mathbb N`$. Let $`V,V',V''`$ be [Hermitian spaces with adelic frames](../definitions/grh_space_2.md) on these respective index sets and with these signs. For a common $`N\in E`$, take [gradings](../definitions/grh_grading_2.md) $`Y`$ of $`V`$ by $`(X,s)`$, $`Y'`$ of $`V'`$ by $`(X',s')`$, and $`Y''`$ of $`V''`$ by $`(X_0,s'')`$, all with parameter $`N`$. Fix an [arrow pair](../definitions/grh_arrow_pair_2.md) $`\mathsf A`$ for $`(Y,Y',Y'')`$ with model data $`(X'',q)`$.

Write $`I_F`$ for the [standard definite space](../definitions/grh_std_space_2.md) on a finite set $`F`$ and $`G_F=U(I_F)(\mathbb A_E)`$. Write $`i_Y`$, $`i_{Y'}`$, and $`i_{Y''}`$ for the embeddings of the definite factor, the homomorphisms that act on the indicated definite summands and fix the string vectors. The homomorphism $`e_{\mathsf A}`$ of the arrow pair goes from $`G_{X_0}`$ to $`G_{X''}`$. Let $`Z`$ be the [constant-term map](../definitions/grh_splitting_zero_term.md) of the [splitting attached to the arrow pair](../definitions/grh_arrow_pair_splitting.md) $`\Sigma_{\mathsf A}`$ from the Weil model $`\mathcal S(\mathrm{Hom}(V',V^-\oplus V''))`$ to $`\mathcal S(\mathrm{Hom}(I_{X'},I_X^-\oplus I_{X''}))`$, where the [opposite spaces](../definitions/grh_flip_space.md) $`V^-`$ and $`I_X^-`$ carry their opposite frames. Write $`\omega^{(3)}_{a,b;\,S,T,R}`$ for the [triple Weil operator](../definitions/grh_triple_weil.md) $`\omega^{(3)}_{a,b}`$ for a triple of spaces $`(S,T,R)`$.

For every $`a,b\in\widehat{[U(1)]}`$, that is, [continuous circle-valued characters of the norm-one ideles trivial on rational points](../definitions/grh_aut_char.md), for every $`g\in G_X`$, $`g'\in G_{X'}`$, $`k\in G_{X_0}`$, and for every $`f\in\mathcal S(\mathrm{Hom}(V',V^-\oplus V''))`$, one has

```math
Z\!\left(\omega^{(3)}_{a,b;\,V,V',V''}\bigl(i_Y(g),i_{Y'}(g'),i_{Y''}(k)\bigr)f\right)
=\omega^{(3)}_{a,b;\,I_X,I_{X'},I_{X''}}\bigl(g,g',e_{\mathsf A}(k)\bigr)\,Z(f).
```

## Proof

Put $`A=V^-\oplus V''`$, $`W=I_X^-\oplus I_{X''}`$, and $`B=\mathbb H_q\oplus W`$, where $`\mathbb H_q`$ is the hyperbolic space of $`|q|`$ planes with its prescribed adelic frame. Write

```math
U=\mathrm{Hom}(V',A),\qquad U_0=\mathrm{Hom}(I_{X'},B),\qquad U_1=\mathrm{Hom}(I_{X'},W).
```

Let $`w=\mathrm{gr}_Y\sqcup\mathrm{gr}_{Y''}`$ on $`\iota\sqcup\iota''`$ and $`v=\mathrm{gr}_{Y'}`$ on $`\iota'`$, where $`\mathrm{gr}`$ is the [grade of a basis index](../definitions/grh_grade_of.md). By the string requirement on $`\mathsf A`$, there is a natural number $`j`$ with $`s=2j+1`$ and $`s'=2j`$. The third length is $`s''=\max(2j-1,0)`$. On a string of length $`t`$ the weights are $`t-1-2i`$ for $`0\le i< t`$, and the definite summand has weight zero. Thus every $`w`$-weight is even, including when the third string is empty. The $`v`$-weights on the middle string are odd, with exactly $`j`$ negative weights, and the zero-weight indices are precisely the $`X'`$-summand. Set $`m=\#\{i\in\iota\sqcup\iota'':w(i)>0\}`$ and $`h=|q|`$. On $`U`$ the weight of a coordinate $`(i,l)`$ is $`d(i,l)=w(i)-v(l)`$.

The weight-zero part $`Z_{\mathsf A}`$ of the arrow pair identifies the weight-zero subspace of $`A`$ with $`B`$. Since $`w(i)=v(l)`$ requires $`v(l)=0`$, the weight-zero subspace of $`U`$ is identified with $`U_0`$ by the [weight-zero Hom space](../definitions/grh_hom_zero_part.md) $`\mathrm{Hom}(Y',Z_{\mathsf A})`$. If $`J`$ denotes the rational matrix $`A_Z`$ of $`Z_{\mathsf A}`$ and $`P`$ the coordinate inclusion of $`X'`$ into the basis of $`V'`$ given by $`Y'`$, this identification uses the embedding $`J\otimes P`$, by the definition of the [weight-zero part of a Hom space](../definitions/grh_grade_zero_part_hom.md). Denote by $`Z_1`$ the constant term for the splitting $`\Sigma_Z`$ of $`\mathrm{Hom}(Y',Z_{\mathsf A})`$. Its isotropic frame is the coordinate inclusion of the indices where $`d>0`$, by the definition of the [splitting over the weight-zero part](../definitions/grh_grade_zero_part_splitting.md). Denote by $`Z_2`$ the constant term for the [induced splitting on Hom](../definitions/grh_hom_target.md) $`\mathrm{Hom}(I_{X'},s^{\mathrm{taut}}_{q,W})`$ of the [tautological splitting](../definitions/grh_remove_planes.md) $`s^{\mathrm{taut}}_{q,W}`$. Write $`i_1,i_2`$ for the residual inclusions and $`k_1,k_2`$ for the isotropic frames of these two splittings in standard adelic coordinates. In the [composite splitting](../definitions/grh_splitting_comp.md) $`\Sigma_{\mathsf A}`$ the corresponding matrices are $`i_1i_2`$ and $`[k_1\mid i_1k_2]`$, since the intermediate adelic frame cancels with its inverse. Let $`P_1=\{(i,l):d(i,l)>0\}`$ and $`P_2=q\times X'`$ be the two isotropic index sets, and give each quotient $`Q_j=\mathbb A_E^{P_j}/E^{P_j}`$ its Haar probability measure. For a model vector $`\xi`$, write $`\widetilde \xi(z)=\theta^{\rm raw}(\varrho(z)\xi)`$ for theta evaluation in its space. At any residual adelic vector $`y`$, the [pointwise zero-term formula](grh_zero_term_apply.md) for the composite averages the function
```math
(b_1,b_2)\longmapsto \widetilde f(i_1i_2y+k_1b_1+i_1k_2b_2)
```
over the quotient indexed by $`P_1\sqcup P_2`$. A rational shift of either $`b_j`$ adds a rational vector of $`U`$ in the composite isotropic frame. Its Heisenberg phase is one because this frame is totally isotropic and orthogonal to $`i_1i_2y`$. Thus [quasi-periodicity under rational translations](grh_apply_vec_at_point_add.md) makes the displayed function invariant under both shifts. It descends continuously to the compact product $`Q_1\times Q_2`$, so it is integrable. Concatenating coordinates identifies this product with the composite quotient and carries product Haar probability to Haar probability. By Fubini we may average first over $`b_1`$ and then over $`b_2`$. Applying the pointwise formula to the first splitting at $`i_2y+k_2b_2`$ gives the inner average, and applying it to the second gives $`\widetilde{Z_2(Z_1 f)}(y)=\widetilde{Zf}(y)`$.

To pass from evaluations to vectors, put $`f_\Delta=Zf-Z_2(Z_1f)`$ in the residual model. Its theta evaluation vanishes for every $`y`$. The [raw theta functional](grh_is_theta_functional_raw_theta.md) on $`U_1`$ is rationally invariant and normalized, so the [quotient-mean identity](grh_gap_quot_mean_eq.md) with both functionals equal to it has vacuum factor one. Thus the mean of $`|\widetilde{f_\Delta}|^2`$ equals $`\langle f_\Delta,f_\Delta\rangle_{U_1}`$, which is zero. The [vanishing self-pairing criterion](grh_eq_zero_of_data_inner_self.md) gives $`f_\Delta=0`$ by the model's reproducing identity. This proves $`Z=Z_2\circ Z_1`$.

Set $`p=i_Y(g)`$, $`p'=i_{Y'}(g')`$, and $`p''=i_{Y''}(k)`$. Set $`x=\mathrm{diag}(p^-,p'')`$, $`r=\mathrm{diag}(g^-,e_{\mathsf A}(k))`$, and $`r_B=\mathrm{diag}(1_{\mathbb H_q},r)`$, where $`\mathrm{diag}`$ is the block diagonal homomorphism of adelic unitary groups and the superscript on a group element denotes the [sign-reversal identification](../definitions/grh_g_neg.md) $`g\mapsto g^-`$. Let $`\Omega`$, $`\Omega_0`$, and $`\Omega_1`$ be the untwisted Weil operators on $`U,U_0,U_1`$ for the Hom actions of $`(p',x)`$, $`(g',r_B)`$, and $`(g',r)`$, respectively. These actions send a matrix $`F`$ to $`bFa^{-1}`$ for a source action $`a`$ and target action $`b`$, as in the action on the Hom space $`\rho_{\mathrm{Hom}}`$.

Write $`M_A`$ for the matrix of $`x`$ in the rational basis of $`A`$, and $`L`$ for the transpose of the matrix of $`(p')^{-1}`$ in the rational basis of $`V'`$. Here rational bases are used for coordinates, and the matrices of the actions have adelic entries. By the rational-coordinate formula for the Hom action, the [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md) of the action on $`U`$ is $`M=M_A\otimes L`$. By the [rational-coordinate matrix of the definite-factor embedding](grh_rat_coord_matrix_incl_x.md) and the rational-coordinate formulas for opposite spaces and direct sums, $`M_A`$ is the identity on all coordinates of nonzero $`w`$-weight and has no entries coupling these coordinates to other coordinates. The same description holds for $`L`$ on all coordinates of nonzero $`v`$-weight. In fact each of these matrices is a direct sum of its action on the definite summands and the identity on the string coordinates. Consequently $`M_A`$ preserves $`w`$ and $`L`$ preserves $`v`$.

To apply the [Weil equivariance of the zero term along the positive-weight coordinate frame](grh_zero_term_omega_of_incl_matrix.md), define $`C=C_A C_L`$ on the coordinate set $`(\iota\sqcup\iota'')\times\iota'`$. In the block with fixed $`l`$, $`C_A`$ acts by $`M_A`$ if $`v(l)<0`$ and by the identity otherwise. In the block with fixed $`i`$, $`C_L`$ acts by $`L`$ if $`w(i)>0`$ and by the identity otherwise. Both preserve $`d`$. On a column $`(i,l)`$ of positive $`d`$ they have product equal to $`M`$ on that column. Indeed, if $`w(i)\le 0`$ then $`v(l)<0`$ and $`L`$ fixes the $`l`$th basis vector, so omitting $`L`$ has no effect. If $`v(l)\ge 0`$ then $`w(i)>0`$ and $`M_A`$ fixes the $`i`$th basis vector, so omitting $`M_A`$ has no effect. In the remaining case both factors are active. In applying the second factor of the product, the value of $`v`$ is preserved by $`L`$, so the test for $`C_A`$ is unchanged throughout. This proves that $`M-C`$ has degree at least $`0`$ for the weights $`(0,d)`$, which asks for vanishing in all columns of positive $`d`$.

On a column with $`d\le 0`$, if $`C_A`$ is active then $`w(i)\le v(l)<0`$ and $`M_A`$ fixes the target basis vector. If $`C_L`$ is active then $`v(l)\ge w(i)>0`$ and $`L`$ fixes the source basis vector. Thus $`C`$ is the identity there. On a column with $`d>0`$, $`C-I`$ is supported in rows of the same positive weight. These two facts show that $`C-I`$ has degree at least $`1`$ for the weights $`(d,\min(0,d))`$. In entrywise terms, a row of weight less than $`\min(0,d(i,l))+1`$ has zero entry in the column $`(i,l)`$ of $`C-I`$.

Put $`\delta=\det g`$, $`\delta'=\det g'`$, and $`\kappa=\det k`$. The block determinant formula gives $`\det C=(\det M_A)^j(\det L)^m`$. The determinant is invariant under simultaneous reindexing and transposition. By the determinant in rational coordinates and the determinant of the definite-factor embedding, together with the block sum and sign-change formulas, $`\det M_A=\delta\kappa`$ and $`\det L=(\delta')^{-1}`$. Hence $`\det C`$ is the adelic value of the norm-one idele

```math
u=(\delta\kappa)^j(\delta')^{-m}.
```

In the following formulas write $`\upsilon_{U(1)}`$ for the [restriction of the fixed splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md).

For the last degree condition in the cited equivariance result, the action matrices intertwine the embedding $`J\otimes P`$ exactly. To see this, let $`R_B`$ be the rational-coordinate matrix of $`r_B`$. The adelic frame of $`B`$ is block diagonal for $`\mathbb H_q\oplus I_X^-\oplus I_{X''}`$. The action is the identity on $`\mathbb H_q`$, and the definite frames on the other two blocks are scalar matrices, so the frame commutes with $`r_B`$ and $`R_B`$ is the adelic matrix of $`r_B`$. By the intertwining requirement on $`\mathsf A`$ and the rational-coordinate formulas for the opposite space and the direct sum, $`M_AJ_{\mathbb A}=J_{\mathbb A}R_B`$, where the subscript means entrywise embedding into the adeles. The block form of $`L`$ gives $`LP_{\mathbb A}=P_{\mathbb A}L_0`$, where $`L_0`$ is the transpose of the adelic matrix of $`g'^{-1}`$. Thus

```math
(M_A\otimes L)(J_{\mathbb A}\otimes P_{\mathbb A})
=(J_{\mathbb A}\otimes P_{\mathbb A})(R_B\otimes L_0).
```

The rightmost matrix is the rational-coordinate action on $`U_0`$, by the rational-coordinate formula for the Hom action and the standard frame of $`I_{X'}`$. The difference in the last degree condition is therefore zero. All the hypotheses of the cited equivariance result now hold, and it gives

```math
Z_1\Omega f=\upsilon_{U(1)}(u)^{-1}\,\Omega_0 Z_1f.
```

For the second splitting, let $`S=s^{\mathrm{taut}}_{q,W}`$, the tautological splitting of $`B`$ over $`W`$. Its adelic isotropic frame is contained in the hyperbolic block, so $`r_B`$ fixes it pointwise. Its residual embedding in standard adelic coordinates is $`I_{\mathbb A}=\binom{0}{1_W}`$, since passage to standard coordinates multiplies by the inverse frame of $`B`$ on the left and the frame of $`W`$ on the right. Thus $`r_B\,I_{\mathbb A}=I_{\mathbb A}\,r`$ for the adelic matrices of $`r_B`$ and $`r`$. The residual coordinate projection $`\tilde\iota^{\vee}`$ of $`S`$ is a left inverse to $`I_{\mathbb A}`$ by the coordinate identities of a splitting. These facts verify the frame-action hypothesis with the identity matrix on $`q`$ and the required residual matrix equality. Apply [the equivariance of the constant term of an induced Hom splitting under the pair Weil representation](grh_gap_hom_target_zero_term_pair_weil.md) with $`T=I_{X'}`$, both character parameters trivial, target elements $`r_B,r`$, frame action the identity, and source element $`g'`$. The frame determinant and its adelic absolute value are both $`1`$. The input representation in this result twists the second character by $`\upsilon_{U(1)}^h`$. By the definition of the [pair character](../definitions/grh_pair_char.md) $`\chi_{a,b}`$, its scalar at $`(g',r_B)`$ is $`\upsilon_{U(1)}(\delta')^{-h}`$, and the output pair operator has trivial scalar. It follows that $`Z_2\Omega_0=\upsilon_{U(1)}(\delta')^h\Omega_1 Z_2`$. By complex linearity of the constant-term maps,

```math
Z\Omega f=\upsilon_{U(1)}(u)^{-1}\upsilon_{U(1)}(\delta')^h\,\Omega_1 Z f.
```

It remains to compare the triple Weil scalars. For a triple of ranks $`(n_1,n_2,n_3)`$ and determinants $`(\delta,\delta',\kappa)`$, the definitions of $`\omega^{(3)}_{a,b}`$, of the [rank twist](../definitions/grh_rank_twist.md), and of $`\chi_{a,b}`$ give the scalar

```math
a(\delta')a(\delta)^{-1}b(\kappa)b(\delta')^{-1}
\;\upsilon_{U(1)}(\delta)^{n_2-\lfloor n_2/2\rfloor}
\;\upsilon_{U(1)}(\kappa)^{\lfloor n_2/2\rfloor}
\;\upsilon_{U(1)}(\delta')^{\lfloor n_1/2\rfloor-\lfloor n_3/2\rfloor-n_1}.
```

The determinants in this formula are the same for the large and small triples by the determinant of the definite-factor embedding and the requirement $`\det e_{\mathsf A}(k)=\det k`$ on $`\mathsf A`$. The middle rank increases from $`|X'|`$ to $`|\iota'|=|X'|+2j`$ by the grading bijection $`e_{Y'}`$, so each exponent at $`\delta`$ and $`\kappa`$ increases by $`j`$. For the outer ranks, the cardinality identity of the splitting over the weight-zero part $`Z_{\mathsf A}`$ gives

```math
|\iota|+|\iota''|=|X|+|X''|+2h+2m.
```

The left side is even by the parity requirement on $`\mathsf A`$, so the right side also shows that $`|X|+|X''|`$ is even. When $`n_1+n_3`$ is even, $`n_1`$ and $`n_3`$ have the same parity, and $`\lfloor n_1/2\rfloor-\lfloor n_3/2\rfloor-n_1=-(n_1+n_3)/2`$. The exponent at $`\delta'`$ therefore changes by $`-(m+h)`$ from the small triple to the large triple. Thus the scalar of the large triple equals that of the small triple multiplied by $`\upsilon_{U(1)}(u)\upsilon_{U(1)}(\delta')^{-h}`$. This cancels the scalar in the untwisted constant-term identity and yields the stated equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L179-L207)

```lean
/-- The constant term along `ArrowPair.splitting` intertwines the action of U(X) × U(X') × U(X₀)
through V, V', V'' with the action of (g, g', D.embX k) for X, X', X'', both normalised by the
splitting characters of a and b. -/
lemma ArrowPair.zeroTerm_splitting_tripleWeil a b g g' k f :
    D.splitting.zeroTerm (tripleWeil a b (Y.inclX g, Y'.inclX g', Y''.inclX k) f) =
  tripleWeil a b (g, g', D.embX k) (D.splitting.zeroTerm f) := by
  obtain ⟨j, rfl⟩ := D.string_spec.2.1 ▸ D.string_spec.1.tsub_odd odd_one; let w :=
    Y.gradeOf ⊕ᵥ Y''.gradeOf
  let x := G.sum ((Y.inclX g).neg, Y''.inclX k); have : ∀ i l, w i ≠ 0 ∨ w l ≠ 0 →
          (flipSum V V'').ratCoordMatrix x i l =
    ite (i = l) 1 0 := by simp [w, x, reindex_equiv Y.indexEquiv, reindex_equiv Y''.indexEquiv]
  have Z := zeroTerm_omega_of_inclMatrix D.homZeroPart.splitting rfl (g := .onHom (Y'.inclX g', x))
    (g₀ := .onHom (g', .sum (1, .sum (g.neg, D.embX k)))) (u := (g.det * k.det) ^ j * g'.det⁻¹ ^ #{i
    | 0 < w i}) (C := blockDiagonal (if Y'.gradeOf · < 0 then (flipSum V V'').ratCoordMatrix x else
    1) * (blockDiagonal (if 0 < w · then (V'.ratCoordMatrix (Y'.inclX g'⁻¹))ᵀ else 1)).submatrix
    .swap .swap) ?_ ?_ (by simp [(det_classical _).symm.trans (det_blockDiagonal _), x,
    w, ↓reindex_equiv Y'.indexEquiv, ↓@prod_sum_type X', ↓Fin.prod_univ_add, prod_ite, ite_eq_right,
    ← two_mul, apply_ite Matrix.det, det_ratCoordMatrix, ← Equiv.coe_prodComm, -inv_pow]) ?_
  rcases D.zeroPart.splitting.card_eq, card_congr Y'.indexEquiv, D.2, D.3
  have R r := (removePlanes q (flipSum (stdSpace E X) (stdSpace E X''))).homTarget_zeroTerm_pairWeil
    (stdSpace E X') 1 1 (.sum (1, r)) _ 1 ?_
    (.trans (congrArg _ ?_) ((coord_mul_frame_mul _).2.1 r.mat).2.1)
  simp_all [x, w, pairWeil, inv_smul_eq_iff₀, splitting, zeroTerm_comp, tripleWeil, smul_smul,
    det_embX, rankTwist, Odd, Even]
  congr 1; exact mod_cast congrArg _ (Additive.ofMul.injective (by simp; match_scalars <;> omega))
  iterate 2 simp [kAdelic, iAdelic, Space.ratMap, removePlanes, hypSum, sum,
    blockGL, -coe_units_inv]
  all_goals simp [-Sum.forall, ↓reindex_equiv Y'.indexEquiv, ↓@Sum.forall X', ← map_inv,
    sum_prod_type, HasDegreeGe, blockDiagonal_apply, Matrix.ite_apply, GradeZeroPart.splitting,
    GradeZeroPart.hom, apply_ite toAdele, -sum_sum_type, homZeroPart]
  grind; grind; simp [x, hypSum, ← sum_mul, ← mul_right_comm _ (toAdele _), ← mul_assoc,
    by simpa [-Sum.forall] using D.intertwines g k]
```
